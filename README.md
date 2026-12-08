# GALLA TRANS sayti

## 1. Aloqa ma’lumotlari
`assets/config.js` ichiga telefon, email va Telegram username yozing.

## 2. Telegram bot
1. @BotFather’da `/newbot` bilan bot oching va tokenni oling.
2. Botingizga `/start` yozing.
3. Brauzerda `https://api.telegram.org/bot<TOKEN>/getUpdates` ni oching va `chat.id` raqamini oling.

## 3. Vercel’ga joylash
1. Papkani GitHub repozitoriyga yuklang (`index.html` va `api` eng yuqori qismda tursin).
2. vercel.com → Add New → Project → repozitoriyni tanlang.
3. Environment Variables: `TELEGRAM_BOT_TOKEN` va `TELEGRAM_CHAT_ID`.
4. Deploy. O‘zgaruvchilarni keyin o‘zgartirsangiz, Redeploy qiling.
5. Saytdan sinov buyurtmasi yuborib, Telegramga kelganini tekshiring.

Tokenni hech qachon sayt fayllariga yozmang. Formalar faylni kompyuterda ochganda ishlamaydi, faqat joylangan saytda ishlaydi.
# galla-trans
