# FaceAuth — Yuz orqali autentifikatsiya tizimi

Zamonaviy Face ID autentifikatsiya web ilovasi, `@face-auth/face-id` paketidan foydalanadi.

## 🚀 Ishga tushirish

### 1. Local ishga tushirish
```bash
# index.html ni to'g'ridan-to'g'ri brauzerda oching
# Yoki local server orqali:
npx serve .
# yoki
python -m http.server 8080
```

### 2. Netlify Drop orqali (eng oson)
1. https://app.netlify.com/drop saytiga kiring
2. `index.html` faylini drag-and-drop qiling
3. Tayyor! Internet link olinadi

### 3. Vercel orqali
```bash
npm i -g vercel
vercel --prod
```

### 4. GitHub Pages orqali
1. GitHub'da yangi repo yarating
2. index.html ni yuklang
3. Settings → Pages → Deploy from branch

## 🔧 Konfiguratsiya

`index.html` ichida (script qismida):
```js
const DOMAIN       = '4demo.face-auth.me';        // Test domain
const CLIENT_TOKEN = '6f08e5f7-c72c-44fe-9361-e3234164754b'; // Test token
```

**Production uchun:** https://face-auth.me saytida hisob yarating va o'z domain/token'ingizni kiriting.

## 📦 Paket

- `@face-auth/face-id@0.1.5` — esm.sh CDN orqali yuklanadi
- Qo'shimcha npm install talab qilinmaydi

## ✨ Funksiyalar

- 📷 Real-time kamera oynasi
- 🔐 Yuz ro'yxatdan o'tkazish (Register)
- ✅ Yuz orqali kirish (Login)
- 🎨 Zamonaviy dark glassmorphism dizayn
- 🌊 Animated scan ring va face mesh overlay
- 📊 Dashboard — kirish statistikasi
