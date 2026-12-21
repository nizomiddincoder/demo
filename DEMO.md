# Demo — Railway'ga joylash

Bu nusxa mijozlarga ko'rsatish uchun. Ma'lumotlar demo (namunaviy) — haqiqiy mijoz ma'lumoti yo'q.

## 1. Railway'da loyiha

1. Railway → **New Project** → **Deploy from GitHub repo** → `nizomiddincoder/demo` ni tanlang.
2. Loyiha ichida **New** → **Database** → **PostgreSQL** qo'shing.
3. Servis → **Variables** bo'limida quyidagilarni kiriting:

| O'zgaruvchi | Qiymat |
|---|---|
| `DATABASE_URL` | PostgreSQL → **Connect** → **Database URL** (Railway o'zi bog'lasa shart emas) |
| `APP_URL` | Servisning ochiq domeni, masalan `https://demo-xxxx.up.railway.app` |
| `DEMO_DATA` | `true` (bo'sh bazaga bir marta demo ma'lumot to'ldiradi) |
| `ADMIN_USER` | `admin` |
| `ADMIN_PASSWORD` | **Kuchli parol** (default `admin123` ni qo'ymang!) |
| `JWT_SECRET` | Uzun tasodifiy satr (bo'sh qoldirsangiz avtomatik yaratiladi) |
| `AGENT_TOKEN` | Uzun tasodifiy satr (chek printer agenti uchun) |

Keyin **Redeploy** qiling.

## 2. Tekshirish

- `https://<domen>/api/health` → `"db_ready": true` bo'lishi kerak.
- `https://<domen>` → admin panelga `ADMIN_USER` / `ADMIN_PASSWORD` bilan kiring.

## 3. Mijozlarga ko'rsatish

- Demo ma'lumotni qayta yuklash uchun bazani tozalab, `DEMO_DATA=true` bilan qayta deploy qiling.
- Parol va tokenlarni hech qayerga (chat, repo, skrinshot) yozmang.

## Eslatma

- Bu repo **private**. Railway'ga ulanish uchun GitHub'da Railway ilovasiga shu repo uchun ruxsat bering.
- Telegram bot, chek printer va haqiqiy mijoz ma'lumotlari bu demo uchun shart emas.
