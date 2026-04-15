# Advanced Implementation Patterns

These are production patterns that support the UX Design System. Read this when implementing backend integration, background services, or cross-cutting concerns.

---

## aiogram 3.x Syntax Guard

Agents sometimes hallucinate outdated aiogram 2.x syntax. **Never use these patterns:**

| Forbidden (2.x) | Correct (3.x) |
|------------------|----------------|
| `dp.register_message_handler(...)` | `@router.message(...)` decorator |
| `dp.register_callback_query_handler(...)` | `@router.callback_query(...)` decorator |
| `router.message.register(handler, ...)` | `@router.message(...)` decorator |
| `content_types=` parameter | Filters as decorator arguments |
| `bot.send_message(chat_id, text)` | `message.answer(text)` |
| `Dispatcher(bot=bot)` | `Dispatcher(storage=...)`, bot passed to `dp.start_polling(bot)` |
| `executor.start_polling(dp)` | `dp.start_polling(bot)` |

---

## FSM in Group Chats

By default aiogram keys FSM state by `(bot_id, chat_id, user_id)`. In group chats this creates a problem: User A starts a flow, User B taps a button — aiogram looks up state for User B, finds nothing, and the handler returns `UNHANDLED`.

**The agent must decide** how group FSM should behave for each bot:

- **Shared state** — all group members share one FSM state (e.g., a group game where everyone participates in the same flow). Requires a custom `BaseStorage` that normalizes `user_id` to a constant for group chats.
- **Per-user state** — each member has their own flow even in a group (e.g., personal settings accessible from a group). This is the default behavior and works correctly.
- **No FSM in groups** — the bot only uses FSM in private chats. Group interactions are stateless (commands + inline keyboards only).

When designing the bot, explicitly document the group FSM strategy. If the bot supports group chats with shared flows, implement a custom storage wrapper — the default storage will not work correctly.

---

## Bot Initialization & Wiring

The dispatcher is the central hub. All routers, dialogs, and middlewares register here:

```python
storage = RedisStorage.from_url(redis_url, key_builder=DefaultKeyBuilder(with_destiny=True))
dp = Dispatcher(storage=storage, fsm_strategy=FSMStrategy.USER_IN_CHAT)

# Routers — plain handlers for one-shot actions
dp.include_router(commands.router)
dp.include_router(callbacks.router)

# Dialogs — registered via setup_dialogs()
setup_dialogs(dp)

# Middlewares — execution order matters
dp.update.middleware(LanguageMiddleware())       # 1. Set language context
dp.update.middleware(ContextNotFoundMiddleware()) # 2. Catch stale dialog errors
dp.update.middleware(BanCheckMiddleware())        # 3. Block banned users
dp.update.middleware(HandlerLoggingMiddleware())  # 4. Log handler execution
```

**Polling vs Webhook**: controlled by a config flag. Polling for development, webhook for production. The bot code doesn't change — only the startup routine differs.

---

## Middleware Patterns

Middlewares inject context and guard against errors before handlers run.

**Language middleware** — reads user language preference from DB, injects into handler data:
```python
class LanguageMiddleware(BaseMiddleware):
    async def __call__(self, handler, event, data):
        user = data.get("event_from_user")
        if user:
            data["i18n_lang"] = await i18n_service.get_user_language(user.id)
        return await handler(event, data)
```

**Ban check** — silently drops updates from banned users:
```python
class BanCheckMiddleware(BaseMiddleware):
    async def __call__(self, handler, event, data):
        user = data.get("event_from_user")
        if user and await user_repo.is_banned(user.id):
            return None  # Don't call handler
        return await handler(event, data)
```

**Stale dialog recovery** — catches `UnknownIntent` when user taps an old button:
```python
class ContextNotFoundMiddleware(BaseMiddleware):
    async def __call__(self, handler, event, data):
        try:
            return await handler(event, data)
        except UnknownIntent:
            # Reset user to main menu
            await self.bg_manager.start(MainMenu.main_menu, ...)
```

**Handler logging** — logs execution and swallows stale callback query errors:
```python
class HandlerLoggingMiddleware(BaseMiddleware):
    async def __call__(self, handler, event, data):
        try:
            return await handler(event, data)
        except TelegramBadRequest as e:
            if isinstance(event, CallbackQuery) and "query is too old" in str(e):
                return None
            raise
```

---

## Repository Pattern

Each domain entity has an interface + implementation. Repositories are singletons.

```python
# app/db/repos/offers.py
class IOfferRepository:
    async def get_offer(self, offer_id: int) -> Offer | None: ...
    async def list_by_seller(self, seller_id: int) -> list[Offer]: ...

class OfferRepository(IOfferRepository):
    async def get_offer(self, offer_id: int) -> Offer | None:
        async with async_db_session() as session:
            result = await session.execute(select(Offer).where(Offer.id == offer_id))
            return result.scalar_one_or_none()
```

```python
# app/core/repo.py — singleton registry
offer_repo = OfferRepository()
user_repo = UserRepository()
txn_repo = TransactionRepository()
```

Dialog getters and handlers import from `app.core.repo`:
```python
from app.core.repo import offer_repo
offer = await offer_repo.get_offer(offer_id)
```

---

## Async Database Session

All DB access goes through a context manager that handles commit/rollback:

```python
@asynccontextmanager
async def async_db_session():
    async with _session_factory() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

---

## Background Notifications

For messages sent outside the normal update flow (price alerts, transaction updates):

```python
class NotificationService:
    async def _loop(self):
        while True:
            pending = await notifications_repo.get_pending()
            for n in pending:
                try:
                    await self._bot.send_message(n.user_id, n.text, reply_markup=n.keyboard)
                    await notifications_repo.mark_sent(n.id)
                except TelegramForbiddenError:
                    await notifications_repo.mark_failed(n.id)
            await asyncio.sleep(30)
```

Notifications use manually constructed `InlineKeyboardMarkup` (not dialog widgets) because they exist outside any dialog context.

---

## Background Dialog Updates (BgManagerFactory)

To update a user's active dialog from a background task:

```python
bg_manager = bg_factory.bg(bot, user_id, chat_id)
await bg_manager.update({"new_data": value})  # Re-render with new data
await bg_manager.start(SomeState.step, data={...})  # Navigate user to new screen
```

---

## Configuration

Multi-source config with priority: CLI `--set` args > env vars > YAML file:

```python
class Settings(BaseSettings):
    BOT_TOKEN: str
    RUN_MODE: str = "polling"
    REDIS_URL: str = "redis://localhost:6379/0"
    DATABASE_URL: str
```

---

## Flood Control

Telegram rate-limits outgoing API calls. Wrap the bot session with a retry middleware:

```python
class FloodTraceMiddleware:
    async def __call__(self, make_request, bot, method, *args, **kwargs):
        try:
            return await make_request(bot, method, *args, **kwargs)
        except TelegramRetryAfter as e:
            await asyncio.sleep(e.retry_after)
            return await make_request(bot, method, *args, **kwargs)

bot.session.middleware(FloodTraceMiddleware())
```

---

## RBAC (Optional)

Role-based access control using Casbin. Guard admin screens:

```python
async def admin_getter(event_from_user, **kwargs):
    if not await can_access_admin(event_from_user.id):
        raise PermissionError("Not authorized")
```

Or inject role in middleware and use `when=` in widgets:
```python
Button(Const("Admin Panel"), id="admin", when="is_admin")
```

---

## Polling Lock (Single Instance)

Prevents duplicate bot instances from polling simultaneously:

```python
acquired = await redis.set("bot:polling_lock", "1", nx=True, ex=30)
if not acquired:
    return  # Another instance is running
asyncio.create_task(_heartbeat(redis, "bot:polling_lock", 30))
```
