# Ovozli Telegram bot

Matnni kerak bo‘lsa tarjima qilib, Edge TTS yordamida ovozga aylantiradigan
Telegram bot. Python 3.10 yoki yangiroq versiya kerak; loyiha ma’lumotlar
bazasidan foydalanmaydi.

## Kerakli vositalar

- Python 3.10+
- [@BotFather](https://t.me/BotFather) orqali olingan Telegram bot tokeni
- Telegram, tarjima va Edge TTS xizmatlariga internet ulanishi

## O‘rnatish va ishga tushirish

Repositoryni klonlab, loyiha katalogiga o‘ting:

```bash
git clone https://github.com/davronumrzoqov/ovozli_bot.git
cd ovozli_bot
```

Virtual muhit yarating va yoqing, so‘ng bog‘liqliklarni o‘rnating:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Windows PowerShell uchun virtual muhitni quyidagicha yoqing:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Mahalliy muhit faylini yarating va `.env` ichidagi `BOT_TOKEN` qiymatini o‘z
Telegram tokeningizga almashtiring:

```bash
cp .env.example .env
```

Windows PowerShell uchun:

```powershell
Copy-Item .env.example .env
notepad .env
```

Botni ishga tushiring:

```bash
python main.py
```

Botdan foydalanayotganda terminaldagi jarayon ishlayotgan bo‘lishi kerak.
Telegramda `/start` yuboring, ovoz tanlang va matn yuboring. To‘xtatish uchun
terminalda `Ctrl+C` bosing.

## GitHub Actions

Workflow bog‘liqliklarni o‘rnatib, Python sintaksisini tekshiradi. Vaqtinchalik
GitHub Actions runnerida uzoq ishlaydigan polling botini ishga tushirmaydi.

## Token xavfsizligi

`.env` faylini yoki bot tokenini hech qachon source kodga/workflow fayliga
commit qilmang. Avval ommaga chiqib ketgan tokenni @BotFather orqali bekor
qilib, yangisini oling; joriy fayldan olib tashlash Git tarixidagi nusxalarni
yo‘q qilmaydi.
