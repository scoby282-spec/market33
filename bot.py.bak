"""
Telegram-бот + Mini App (savat) + Click to'lovi + hisobotlar.

Oqim:
  /start -> til tanlash -> menyu -> "Katalog" (Mini App ochiladi)
  Mini App'da savat -> "Buyurtma berish" -> bot hisob-faktura (Click) yuboradi
  Hisobot (Telegram + Gmail): to'lov jarayonida / to'landi / to'lanmadi

Python 3.10+, aiogram 3.x
"""

import asyncio
import html  # noqa: F401  (kerak bo'lsa ishlatish uchun)
import json
import logging
import os
import uuid
from datetime import datetime
from email.message import EmailMessage
from pathlib import Path
from zoneinfo import ZoneInfo

import aiosmtplib
from aiogram import Bot, Dispatcher, F, Router
from aiogram.client.default import DefaultBotProperties
from aiogram.enums import ParseMode
from aiogram.exceptions import TelegramBadRequest
from aiogram.filters import CommandStart
from aiogram.types import (
    CallbackQuery,
    InlineKeyboardButton,
    InlineKeyboardMarkup,
    KeyboardButton,
    LabeledPrice,
    Message,
    PreCheckoutQuery,
    ReplyKeyboardMarkup,
    WebAppInfo,
)
from dotenv import load_dotenv

load_dotenv()

# =============================================================================
#                              SOZLAMALAR BLOKI
#   Hammasi .env faylida o'zgartiriladi (.env.example ga qarang).
# =============================================================================
BOT_TOKEN = os.getenv("BOT_TOKEN", "")                 # @BotFather tokeni
ADMIN_ID = int(os.getenv("ADMIN_ID", "0"))             # sizning Telegram ID'ingiz
CLICK_TOKEN = os.getenv("CLICK_TOKEN", "")             # @BotFather -> Payments -> Click

# Netlify'dagi Mini App manzili (https:// bilan boshlanishi shart)
WEBAPP_URL = os.getenv("WEBAPP_URL", "")
# "Saytga o'tish" tugmasi uchun havola
SITE_URL = os.getenv("SITE_URL", "https://example.com")

# Shuncha daqiqada to'lanmasa, buyurtma "to'lanmadi" deb hisobotga yoziladi
UNPAID_TIMEOUT_MIN = int(os.getenv("UNPAID_TIMEOUT_MIN", "15"))

# Gmail (App Password bilan)
SMTP_HOST = os.getenv("SMTP_HOST", "smtp.gmail.com")
SMTP_PORT = int(os.getenv("SMTP_PORT", "587"))         # 587 = STARTTLS, 465 = SSL
SMTP_USER = os.getenv("SMTP_USER", "")
SMTP_PASSWORD = os.getenv("SMTP_PASSWORD", "")
EMAIL_TO = os.getenv("EMAIL_TO", "")

TIMEZONE = ZoneInfo(os.getenv("TIMEZONE", "Asia/Tashkent"))
DEFAULT_LANG = "uz"
CURRENCY = "UZS"

# Mahsulotlar. ID'lar va narxlar index.html dagi PRODUCTS bilan BIR XIL bo'lishi shart.
# Narx faqat shu yerdan olinadi (Mini App'dan kelgan narxga ishonilmaydi).
PRODUCTS = {
    "casio": {
        "price": 180_000,  # TAHRIRLANG: Casio F-91W narxi (so'm)
        "name": {"uz": "Casio F-91W", "ru": "Casio F-91W", "en": "Casio F-91W"},
        "colors": {
            "black": {"uz": "Qora", "ru": "Чёрный", "en": "Black"},
            "blue": {"uz": "Ko'k", "ru": "Синий", "en": "Blue"},
            "green": {"uz": "Yashil", "ru": "Зелёный", "en": "Green"},
        },
    },
    "tissot": {
        "price": 10_500_000,  # TAHRIRLANG: Tissot PRX narxi (so'm)
        "name": {"uz": "Tissot PRX", "ru": "Tissot PRX", "en": "Tissot PRX"},
        "colors": {
            "white": {"uz": "Oq", "ru": "Белый", "en": "White"},
            "black": {"uz": "Qora", "ru": "Чёрный", "en": "Black"},
            "blue": {"uz": "Ko'k", "ru": "Синий", "en": "Blue"},
        },
    },
}
# =============================================================================

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")
log = logging.getLogger("shop_bot")

# ----------------------------- TARJIMALAR ------------------------------------
LANGS = {"uz": "🇺🇿 O'zbekcha", "ru": "🇷🇺 Русский", "en": "🇬🇧 English"}

TEXTS = {
    "uz": {
        "menu": "Asosiy menyu. Kerakli bo'limni tanlang:",
        "catalog": "🛍 Katalog",
        "site": "🌐 Saytga o'tish",
        "change_lang": "🌍 Tilni o'zgartirish",
        "back": "⬅️ Asosiy menyu",
        "open_catalog": "Katalogni ochish uchun pastdagi tugmani bosing 👇",
        "webapp_btn": "🛍 Katalogni ochish",
        "not_configured": "⚠️ Bu bo'lim hozircha sozlanmagan. Keyinroq urinib ko'ring.",
        "order_empty": "Savat bo'sh yoki ma'lumot noto'g'ri. Katalogni qayta oching.",
        "order_received": "✅ Buyurtma #{order} qabul qilindi:\n{items}\n\nJami: <b>{total}</b>\nPastdagi hisob-fakturani to'lang 👇 ({minutes} daqiqa ichida).",
        "invoice_error": "⚠️ Hisob-fakturani yaratib bo'lmadi. Keyinroq urinib ko'ring.",
        "expired": "⌛ Buyurtma #{order} uchun to'lov vaqti tugadi va u bekor qilindi. Katalogdan qayta buyurtma bering.",
        "success": (
            "✅ To'lov muvaffaqiyatli!\n\nBuyurtma #{order}:\n{items}\n\nJami: {amount}\n\n"
            "Buyurtmangiz uchun rahmat! Tez orada siz bilan bog'lanamiz."
        ),
    },
    "ru": {
        "menu": "Главное меню. Выберите нужный раздел:",
        "catalog": "🛍 Каталог",
        "site": "🌐 Перейти на сайт",
        "change_lang": "🌍 Сменить язык",
        "back": "⬅️ Главное меню",
        "open_catalog": "Нажмите кнопку ниже, чтобы открыть каталог 👇",
        "webapp_btn": "🛍 Открыть каталог",
        "not_configured": "⚠️ Этот раздел пока не настроен. Попробуйте позже.",
        "order_empty": "Корзина пуста или данные неверны. Откройте каталог снова.",
        "order_received": "✅ Заказ #{order} принят:\n{items}\n\nИтого: <b>{total}</b>\nОплатите счёт ниже 👇 (в течение {minutes} мин).",
        "invoice_error": "⚠️ Не удалось создать счёт. Попробуйте позже.",
        "expired": "⌛ Время оплаты заказа #{order} истекло, заказ отменён. Оформите его заново в каталоге.",
        "success": (
            "✅ Оплата прошла успешно!\n\nЗаказ #{order}:\n{items}\n\nИтого: {amount}\n\n"
            "Спасибо за заказ! Мы скоро свяжемся с вами."
        ),
    },
    "en": {
        "menu": "Main menu. Choose a section:",
        "catalog": "🛍 Catalog",
        "site": "🌐 Go to website",
        "change_lang": "🌍 Change language",
        "back": "⬅️ Main menu",
        "open_catalog": "Tap the button below to open the catalog 👇",
        "webapp_btn": "🛍 Open catalog",
        "not_configured": "⚠️ This section is not configured yet. Please try later.",
        "order_empty": "Your cart is empty or the data is invalid. Please reopen the catalog.",
        "order_received": "✅ Order #{order} received:\n{items}\n\nTotal: <b>{total}</b>\nPlease pay the invoice below 👇 (within {minutes} min).",
        "invoice_error": "⚠️ Could not create the invoice. Please try again later.",
        "expired": "⌛ Payment time for order #{order} has expired and it was cancelled. Please order again from the catalog.",
        "success": (
            "✅ Payment successful!\n\nOrder #{order}:\n{items}\n\nTotal: {amount}\n\n"
            "Thank you for your order! We will contact you soon."
        ),
    },
}

TEXTS["uz"].update({
    "pay_btn": "💳 To'lash (Click)", "clear_btn": "🗑 Savatni tozalash",
    "cart": "🛒 Savatingiz (#{order}):\n{items}\n\nJami: <b>{total}</b>",
    "cart_gone": "Savat eskirgan. Katalogni qayta oching.", "cart_cleared": "🗑 Savat tozalandi.",
})
TEXTS["ru"].update({
    "pay_btn": "💳 Оплатить (Click)", "clear_btn": "🗑 Очистить корзину",
    "cart": "🛒 Ваша корзина (#{order}):\n{items}\n\nИтого: <b>{total}</b>",
    "cart_gone": "Корзина устарела. Откройте каталог заново.", "cart_cleared": "🗑 Корзина очищена.",
})
TEXTS["en"].update({
    "pay_btn": "💳 Pay (Click)", "clear_btn": "🗑 Clear cart",
    "cart": "🛒 Your cart (#{order}):\n{items}\n\nTotal: <b>{total}</b>",
    "cart_gone": "This cart has expired. Please reopen the catalog.", "cart_cleared": "🗑 Cart cleared.",
})

# ------------------------- TIL SAQLASH (users.json) --------------------------
USERS_FILE = Path(__file__).with_name("users.json")


def _load_users() -> dict:
    try:
        return json.loads(USERS_FILE.read_text("utf-8"))
    except (FileNotFoundError, json.JSONDecodeError):
        return {}


_users: dict[str, str] = _load_users()


def get_lang(user_id: int) -> str:
    return _users.get(str(user_id), DEFAULT_LANG)


def set_lang(user_id: int, lang: str) -> None:
    _users[str(user_id)] = lang
    USERS_FILE.write_text(json.dumps(_users, ensure_ascii=False), "utf-8")


def t(user_id: int, key: str, **kwargs) -> str:
    text = TEXTS[get_lang(user_id)][key]
    return text.format(**kwargs) if kwargs else text


# ----------------------------- YORDAMCHILAR ----------------------------------
def fmt_price(amount: int) -> str:
    return f"{amount:,}".replace(",", " ") + f" {CURRENCY}"


def pname(key: str, lang: str = "uz") -> str:
    pid, cid = key.split(":")
    p = PRODUCTS[pid]
    return f"{p['name'][lang]} ({p['colors'][cid][lang]})"


def unit_price(key: str) -> int:
    return PRODUCTS[key.split(":")[0]]["price"]


def items_total(items: dict[str, int]) -> int:
    return sum(unit_price(k) * q for k, q in items.items())


def items_lines(items: dict[str, int], lang: str = "uz") -> str:
    return "\n".join(f"  • {pname(k, lang)} × {q} — {fmt_price(unit_price(k) * q)}" for k, q in items.items())


def parse_cart(raw_items) -> dict[str, int]:
    """Mini App savatini tekshiradi: ma'lum mahsulot+rang va 1..99 dona. Kalit: 'casio:black'."""
    items: dict[str, int] = {}
    if not isinstance(raw_items, list):
        return items
    for it in raw_items:
        if not isinstance(it, dict):
            continue
        pid, cid, qty = it.get("id"), it.get("color"), it.get("qty")
        if pid in PRODUCTS and cid in PRODUCTS[pid]["colors"] and isinstance(qty, int) and 1 <= qty <= 99:
            key = f"{pid}:{cid}"
            items[key] = min(99, items.get(key, 0) + qty)
    return items


def make_payload(order_id: str, items: dict[str, int]) -> str:
    return f"{order_id}|" + ",".join(f"{k}:{q}" for k, q in items.items())


def parse_payload(payload: str) -> tuple[str, dict[str, int]]:
    order_id, _, rest = payload.partition("|")
    items: dict[str, int] = {}
    for part in rest.split(","):
        key, _, qty = part.rpartition(":")
        pid, _, cid = key.partition(":")
        if pid in PRODUCTS and cid in PRODUCTS[pid]["colors"] and qty.isdigit():
            items[key] = int(qty)
    return order_id, items


def user_info(u) -> dict:
    return {"id": u.id, "username": u.username, "full_name": u.full_name}


def who(info: dict) -> str:
    """Mijoz haqida: @username (agar bor bo'lsa) yoki ism + ID."""
    name = f"@{info['username']}" if info.get("username") else (info.get("full_name") or "—")
    return f"{name} (ID: {info['id']})"


def now_str() -> str:
    return datetime.now(TIMEZONE).strftime("%d.%m.%Y %H:%M:%S")


# Xotiradagi buyurtmalar holati (bot qayta ishga tushsa tozalanadi)
PENDING: dict[str, dict] = {}
BG_TASKS: set[asyncio.Task] = set()

STATUS_TITLES = {
    "cart": "🛒 SAVATDA — to'lov hali boshlanmagan",
    "cancelled": "🗑 SAVAT TOZALANDI — to'lanmadi",
    "pending": "🛒 YANGI BUYURTMA — ⏳ to'lov jarayonida",
    "paid": "✅ TO'LANDI",
    "unpaid": "❌ TO'LANMADI",
    "error": "⚠️ XATO — hisob-faktura yaratilmadi",
}


def build_report(status: str, order_id: str, info: dict, items: dict[str, int], extra: str = "") -> str:
    lines = [
        STATUS_TITLES[status],
        "─────────────────────",
        f"Buyurtma: #{order_id}",
        f"Mijoz: {who(info)}",
        f"Ism: {info.get('full_name') or '—'}",
        "Savatda:",
        items_lines(items),
        f"Jami: {fmt_price(items_total(items))}",
    ]
    if extra:
        lines.append(extra)
    lines.append(f"Vaqt: {now_str()}")
    return "\n".join(lines)


# ------------------------------ HISOBOTLAR -----------------------------------
async def send_email(subject: str, body: str) -> None:
    if not (SMTP_USER and SMTP_PASSWORD and EMAIL_TO):
        log.warning("SMTP sozlanmagan — xat yuborilmadi.")
        return
    msg = EmailMessage()
    msg["From"] = SMTP_USER
    msg["To"] = EMAIL_TO
    msg["Subject"] = subject
    msg.set_content(body)
    use_ssl = SMTP_PORT == 465
    await aiosmtplib.send(
        msg,
        hostname=SMTP_HOST,
        port=SMTP_PORT,
        username=SMTP_USER,
        password=SMTP_PASSWORD,
        use_tls=use_ssl,
        start_tls=not use_ssl,
    )


async def send_report(bot: Bot, subject: str, report: str) -> None:
    """Bir xil hisobotni Telegram'ga (ADMIN_ID) va Gmail'ga yuboradi."""

    async def to_telegram():
        if ADMIN_ID:
            await bot.send_message(ADMIN_ID, report, parse_mode=None)

    results = await asyncio.gather(to_telegram(), send_email(subject, report), return_exceptions=True)
    for name, res in zip(("Telegram", "E-mail"), results):
        if isinstance(res, Exception):
            log.error("Hisobot yuborilmadi (%s): %s", name, res)


# ----------------------------- KLAVIATURALAR ---------------------------------
def kb_languages() -> InlineKeyboardMarkup:
    rows = [[InlineKeyboardButton(text=title, callback_data=f"lang:{code}")] for code, title in LANGS.items()]
    return InlineKeyboardMarkup(inline_keyboard=rows)


def kb_menu(uid: int) -> InlineKeyboardMarkup:
    return InlineKeyboardMarkup(
        inline_keyboard=[
            [InlineKeyboardButton(text=t(uid, "catalog"), callback_data="menu:catalog")],
            [InlineKeyboardButton(text=t(uid, "site"), url=SITE_URL)],
            [InlineKeyboardButton(text=t(uid, "change_lang"), callback_data="menu:lang")],
        ]
    )


def kb_back(uid: int) -> InlineKeyboardMarkup:
    return InlineKeyboardMarkup(
        inline_keyboard=[[InlineKeyboardButton(text=t(uid, "back"), callback_data="menu:home")]]
    )


def kb_webapp(uid: int) -> ReplyKeyboardMarkup:
    # Muhim: tg.sendData() faqat REPLY-klaviatura tugmasi orqali ochilgan Mini App'da ishlaydi.
    return ReplyKeyboardMarkup(
        keyboard=[[KeyboardButton(text=t(uid, "webapp_btn"), web_app=WebAppInfo(url=WEBAPP_URL))]],
        resize_keyboard=True,
    )


# ----------------------------- HENDLERLAR ------------------------------------
router = Router()
LANG_PROMPT = "Tilni tanlang / Выберите язык / Choose your language:"


@router.message(CommandStart())
async def cmd_start(message: Message):
    await message.answer(LANG_PROMPT, reply_markup=kb_languages())


@router.callback_query(F.data.startswith("lang:"))
async def choose_language(call: CallbackQuery):
    lang = call.data.split(":")[1]
    if lang not in LANGS:
        return await call.answer()
    set_lang(call.from_user.id, lang)
    await call.message.edit_text(t(call.from_user.id, "menu"), reply_markup=kb_menu(call.from_user.id))
    await call.answer()


@router.callback_query(F.data == "menu:lang")
async def change_language(call: CallbackQuery):
    await call.message.edit_text(LANG_PROMPT, reply_markup=kb_languages())
    await call.answer()


@router.callback_query(F.data == "menu:home")
async def back_home(call: CallbackQuery):
    uid = call.from_user.id
    await call.message.answer(t(uid, "menu"), reply_markup=kb_menu(uid))
    await call.answer()


@router.callback_query(F.data == "menu:catalog")
async def open_catalog(call: CallbackQuery):
    uid = call.from_user.id
    if not WEBAPP_URL.startswith("https://"):
        await call.message.answer(t(uid, "not_configured"))
    else:
        await call.message.answer(t(uid, "open_catalog"), reply_markup=kb_webapp(uid))
    await call.answer()


@router.message(F.web_app_data)
async def on_web_app_data(message: Message, bot: Bot):
    """Mini App savati keldi -> Telegramdagi savat xabari ("To'lash" tugmasi bilan)."""
    uid = message.from_user.id
    lang = get_lang(uid)
    try:
        raw = json.loads(message.web_app_data.data)
        items = parse_cart(raw.get("items"))
    except (ValueError, AttributeError, TypeError):
        items = {}
    if not items:
        return await message.answer(t(uid, "order_empty"))

    order_id = uuid.uuid4().hex[:8]
    info = user_info(message.from_user)
    PENDING[order_id] = {"status": "cart", "chat_id": uid, "info": info, "items": items}
    kb = InlineKeyboardMarkup(
        inline_keyboard=[
            [InlineKeyboardButton(text=t(uid, "pay_btn"), callback_data=f"pay:{order_id}")],
            [InlineKeyboardButton(text=t(uid, "clear_btn"), callback_data=f"clear:{order_id}")],
        ]
    )
    await message.answer(
        t(uid, "cart", order=order_id, items=items_lines(items, lang), total=fmt_price(items_total(items))),
        reply_markup=kb,
    )
    await send_report(bot, f"Buyurtma #{order_id}: savatda", build_report("cart", order_id, info, items))


@router.callback_query(F.data.startswith("pay:"))
async def pay_cart(call: CallbackQuery, bot: Bot):
    uid = call.from_user.id
    lang = get_lang(uid)
    order_id = call.data.split(":")[1]
    order = PENDING.get(order_id)
    if not order or order["status"] != "cart":
        return await call.answer(t(uid, "cart_gone"), show_alert=True)
    if not CLICK_TOKEN:
        return await call.answer(t(uid, "not_configured"), show_alert=True)
    items, info = order["items"], order["info"]

    try:
        await call.message.edit_reply_markup(reply_markup=None)
    except TelegramBadRequest:
        pass
    await call.message.answer(
        t(uid, "order_received", order=order_id, items=items_lines(items, lang),
          total=fmt_price(items_total(items)), minutes=UNPAID_TIMEOUT_MIN),
    )
    try:
        invoice = await bot.send_invoice(
            chat_id=uid,
            title=f"#{order_id}",
            description=", ".join(f"{pname(p, lang)} × {q}" for p, q in items.items())[:250],
            payload=make_payload(order_id, items),
            provider_token=CLICK_TOKEN,
            currency=CURRENCY,
            prices=[
                LabeledPrice(label=f"{pname(p, lang)} × {q}", amount=unit_price(p) * q * 100)
                for p, q in items.items()
            ],
            need_name=True,
            need_phone_number=True,
        )
    except TelegramBadRequest as e:
        log.error("send_invoice xatosi: %s", e)
        await call.message.answer(t(uid, "invoice_error"))
        await send_report(bot, f"Buyurtma #{order_id}: xato", build_report("error", order_id, info, items, f"Sabab: {e}"))
        return await call.answer()

    order["status"] = "pending"
    order["invoice_msg_id"] = invoice.message_id
    await call.answer()
    await send_report(bot, f"Buyurtma #{order_id}: to'lov jarayonida", build_report("pending", order_id, info, items))

    task = asyncio.create_task(expire_order(bot, order_id))
    BG_TASKS.add(task)
    task.add_done_callback(BG_TASKS.discard)


@router.callback_query(F.data.startswith("clear:"))
async def clear_cart(call: CallbackQuery, bot: Bot):
    uid = call.from_user.id
    order_id = call.data.split(":")[1]
    order = PENDING.get(order_id)
    if order and order["status"] == "cart":
        PENDING.pop(order_id)
        await send_report(bot, f"Buyurtma #{order_id}: savat tozalandi",
                          build_report("cancelled", order_id, order["info"], order["items"]))
    try:
        await call.message.edit_text(t(uid, "cart_cleared"), reply_markup=None)
    except TelegramBadRequest:
        pass
    await call.answer()


async def expire_order(bot: Bot, order_id: str):
    """Vaqt ichida to'lanmasa — 'to'lanmadi' hisoboti."""
    await asyncio.sleep(UNPAID_TIMEOUT_MIN * 60)
    order = PENDING.get(order_id)
    if not order or order["status"] != "pending":
        return
    order["status"] = "unpaid"

    try:  # eskirgan hisob-fakturani o'chiramiz, to'lab bo'lmasin
        await bot.delete_message(order["chat_id"], order["invoice_msg_id"])
    except TelegramBadRequest:
        pass
    try:
        await bot.send_message(order["chat_id"], t(order["chat_id"], "expired", order=order_id))
    except TelegramBadRequest:
        pass

    await send_report(
        bot,
        f"Buyurtma #{order_id}: to'lanmadi",
        build_report("unpaid", order_id, order["info"], order["items"], f"Sabab: {UNPAID_TIMEOUT_MIN} daqiqada to'lanmadi"),
    )


@router.pre_checkout_query()
async def pre_checkout(query: PreCheckoutQuery):
    order_id, items = parse_payload(query.invoice_payload)
    order = PENDING.get(order_id)
    if not items or (order and order["status"] != "pending"):
        return await query.answer(ok=False, error_message="Buyurtma muddati tugagan. Qayta buyurtma bering.")
    await query.answer(ok=True)


@router.message(F.successful_payment)
async def on_successful_payment(message: Message, bot: Bot):
    sp = message.successful_payment
    uid = message.from_user.id
    lang = get_lang(uid)
    order_id, items = parse_payload(sp.invoice_payload)

    order = PENDING.get(order_id)
    if order:
        order["status"] = "paid"

    amount_text = f"{sp.total_amount / 100:,.0f}".replace(",", " ") + f" {sp.currency}"
    await message.answer(
        t(uid, "success", order=order_id, items=items_lines(items, lang), amount=amount_text),
        reply_markup=kb_back(uid),
    )

    oi = sp.order_info
    extra = "\n".join(
        [
            f"Buyurtmachi ismi: {oi.name if oi and oi.name else '—'}",
            f"Telefon: {oi.phone_number if oi and oi.phone_number else '—'}",
            f"To'lov usuli: Click",
            f"To'langan summa: {amount_text}",
            f"To'lov ID: {sp.provider_payment_charge_id}",
        ]
    )
    await send_report(
        bot,
        f"Buyurtma #{order_id}: to'landi",
        build_report("paid", order_id, user_info(message.from_user), items, extra),
    )


# -------------------------------- ISHGA TUSHIRISH ----------------------------
async def main():
    if not BOT_TOKEN:
        raise SystemExit("BOT_TOKEN ni .env faylida ko'rsating")
    if not ADMIN_ID:
        log.warning("ADMIN_ID yo'q — Telegram hisobotlari yuborilmaydi.")
    if not WEBAPP_URL:
        log.warning("WEBAPP_URL yo'q — Katalog tugmasi ishlamaydi.")

    bot = Bot(token=BOT_TOKEN, default=DefaultBotProperties(parse_mode=ParseMode.HTML))
    dp = Dispatcher()
    dp.include_router(router)

    await bot.delete_webhook(drop_pending_updates=True)
    log.info("Бот запущен.")
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())
