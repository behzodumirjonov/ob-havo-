# 🌏 Uzbekiston Ob-havo Platformasi

Uzbekiston xaritasiga asoslangan real vaqtda ob-havo ma'lumotlarini ko'rsatadigan jonli veb-platformasi.

**Yaratuvchi:** Bekzod Umirjonov

## 📱 Ekran Natijalari
- **Asosiy xarita:** Interaktiv Uzbekiston xaritasi 11 ta viloyat bilan
- **Ob-havo ma'lumotlari:** Real vaqtda temperatura, namlik, shamol tezligi
- **Reljef ma'lumotlari:** Har viloyat uchun balandlik va reljef turi
- **Avtomatik yangilanish:** Har 10 daqiqada yangilanish

## 🎯 Xususiyatlari

### 1. Interaktiv Xarita
- ✅ 11 ta Uzbekiston viloyatini tanlash mumkin
- ✅ Viloyatni bosganda uning ob-havosu ko'rsatiladi
- ✅ Tugmalar va xarita orqali tanlash

### 2. Real Vaqtda Ob-havo
- ✅ Temperatura (°C)
- ✅ Nisbiy namlik (%)
- ✅ Shamol tezligi (m/s)
- ✅ Ob-havo holati (aniq, bulutli, yomg'ir va h.k.)

### 3. Geografik Ma'lumotlar
- ✅ Balandlik (dengiz sathidan)
- ✅ Reljef turi (tog', vodiyl, tekislik va h.k.)
- ✅ Lokal koordinatalar (lat, lon)

### 4. Professional Dizayn
- ✅ Gradient background (purple-pink)
- ✅ Smooth animations
- ✅ Responsive layout (mobil + desktop)
- ✅ Font Awesome ikonkalari
- ✅ Modern UI/UX

## 🚀 Boshlash

### Online (Netlify)
```
https://your-netlify-app.netlify.app
```

### Lokal
```bash
# Python 3
python -m http.server 8000

# Yoki Node.js
npx http-server

# Keyin brauzerda oching: http://localhost:8000
```

## 🛠️ Texnologiyalar
- **HTML5** - Struktura
- **CSS3** - Styling (gradients, animations, grid)
- **Vanilla JavaScript** - Interaktivlik
- **Open-Meteo API** - Ob-havo ma'lumotlari (Bepul)
- **Font Awesome** - Ikonkalari
- **SVG** - Xarita rasmlari

## 📍 Viloyatlar

| Viloyat | Sha'ri | Balandlik |
|---------|--------|-----------|
| Tashkent | 41.26°N, 69.24°E | 450 m |
| Fergona | 40.30°N, 71.70°E | 450 m |
| Namangan | 40.90°N, 70.20°E | 520 m |
| Andijon | 40.70°N, 72.60°E | 610 m |
| Samarqand | 39.60°N, 66.90°E | 700 m |
| Buxoro | 39.70°N, 64.40°E | 220 m |
| Xorazm | 41.60°N, 61.20°E | 80 m |
| Qashqadarya | 38.80°N, 65.50°E | 350 m |
| Surxondarya | 37.20°N, 67.70°E | 800 m |
| Navoi | 40.00°N, 65.00°E | 300 m |
| Qoraqalpog'iston | 42.40°N, 62.00°E | 50 m |

## 🔄 API Ma'lumotlari
- **Manbai:** Open-Meteo (Bepul, no API key)
- **Yangilanish:** Har 10 daqiqada
- **Timeout:** 30 soniya

## 📦 Fayllar

```
uzbekistan-weather/
├── index.html              # Asosiy HTML (O'zbekcha)
├── netlify.toml           # Netlify konfiguratsiyasi
├── DEPLOYMENT_GUIDE.md    # Deployment ko'llanmasi
└── README.md              # Bu fayl
```

## 🌐 Netlify Deployment

### 1. GitHub'ga yuklash
```bash
git init
git add .
git commit -m "Uzbekiston Ob-havo Platformasi"
git push origin main
```

### 2. Netlify'ga ulanish
1. [netlify.com](https://netlify.com) ga kiring
2. "New site from Git" bosing
3. GitHub'ni tanlang
4. Repository'ni tanlang
5. Deploy!

### 3. Custom Domain
- Netlify settings → Domain management
- Domenni qo'shing
- DNS so'rovlarini sozlang

## ❌ Xatoliklarni hal qilish

**"Ma'lumot olishda xato"**
- ✅ Internet ulanishni tekshiring
- ✅ Browser console'da xatolarni qidiring
- ✅ API status'ni tekshiring

**Xarita ko'rinmayotgan**
- ✅ SVG support'ni tekshiring
- ✅ Modern brauzer ishlatgan ekanligini tasdiqlang

**Sticky buttons**
- ✅ Cache'ni tozalang
- ✅ Sahifani yangi oching

## 📚 Kelajak Yangilanishlar
- [ ] 7 kunlik bashorat
- [ ] Bosimlik va UV index
- [ ] Shaharlar bo'yicha qidiruv
- [ ] Dark mode
- [ ] Multi-language support
- [ ] Share va export funksiyalari
- [ ] Historical data
- [ ] Chart vizualizatsiyasi

## 📄 Litsenziya
Faqat shaxsiy foydalanish uchun

## 👤 Yaratuvchi
**Bekzod Umirjonov**

## 📞 Aloqa
Biron savollar bo'lsa, pull request yoki issue ochish mumkin.

---

**Sayt:** uzbekistan-weather.netlify.app
**Oxirgi yangilanish:** 2024
**Status:** ✅ Faol va ishlaydi