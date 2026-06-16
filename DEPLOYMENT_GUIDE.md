# Uzbekiston Ob-havo Platformasi - Netlify Deployment

## Loyihaning Tavsifi
Bu loyiha Uzbekiston xaritasiga asoslangan real vaqtda ob-havo ma'lumotlarini ko'rsatadigan jonli veb-platformasi.

**Yaratuvchi:** Bekzod Umirjonov

## Xususiyatlari
✅ Interaktiv Uzbekiston xaritasi (11 ta viloyat)
✅ Real vaqt rejimida ob-havo ma'lumotlari (API orqali)
✅ Har viloyat uchun reljef va balandlik ma'lumotlari
✅ Avtomatik 10 daqiqada yangilanish
✅ Responsive dizayn (mobil va desktop)
✅ Professional gradient background
✅ Font Awesome ikonkalari

## Deployment Qadam-qadam

### 1. GitHub'ga yuklash
```bash
git init
git add .
git commit -m "Uzbekiston Ob-havo Platformasi"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/uzbekistan-weather.git
git push -u origin main
```

### 2. Netlify'ga bog'lanish
- Netlify.com ga kiring va ro'yxatdan o'ting
- "New site from Git" ni bosing
- GitHub'ni tanlang va repository'ni tanlang
- Build settings:
  - Base directory: `./` (root)
  - Build command: (hech narsa kerak emas, static site)
  - Publish directory: `./` (root)

### 3. Environment Variables (kerak emas - API bepul)
Bu loyiha Open-Meteo API'dan foydalanadi, bu uchun API kalit kerak emas!

### 4. Deployment
Netlify avtomatik ravishda o'zgarishlari github'dan olib deployment qiladi.

## Fayllar
```
├── index.html          # Asosiy HTML fayl
├── netlify.toml       # Netlify konfiguratsiyasi (ixtiyoriy)
└── README.md          # Qo'llanma
```

## Netlify.toml konfiguratsiyasi (index.html bilan bir joyga qo'ying)

```toml
[build]
  command = ""
  publish = "."

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[dev]
  publish = "."
  port = 3000
```

## Lokal testing
```bash
# Python 3 bilan
python -m http.server 8000

# Yoki Node.js bilan
npx http-server
```
So'ng http://localhost:8000 ni oching

## API Ma'lumotlari
- **Weather API:** Open-Meteo (Bepul, API kaliti kerak emas)
- **Update Frequency:** Har 10 daqiqada avtomatik yangilanish
- **Regions:** 11 ta Uzbekiston viloyati

## Viloyatlar ro'yhati
1. Tashkent - 41.26°N, 69.24°E
2. Fergona - 40.30°N, 71.70°E
3. Namangan - 40.90°N, 70.20°E
4. Andijon - 40.70°N, 72.60°E
5. Samarqand - 39.60°N, 66.90°E
6. Buxoro - 39.70°N, 64.40°E
7. Xorazm - 41.60°N, 61.20°E
8. Qashqadarya - 38.80°N, 65.50°E
9. Surxondarya - 37.20°N, 67.70°E
10. Navoi - 40.00°N, 65.00°E
11. Qoraqalpog'iston - 42.40°N, 62.00°E

## Maintenance
- HTML fayl statik, hech qanday database kerak emas
- API chaqiruvlari brauzer tarafidan amalga oshiriladi
- CORS masalasi yo'q, Open-Meteo hammaga ochiq

## Xatoliklarni hal qilish

**"Ma'lumot olishda xato" xatosi:**
- Internet ulanishni tekshiring
- Open-Meteo API'ning ishlashini tekshiring
- Browser konsoli (F12) da xatolarni qidiring

**Xarita ko'rinmayotgan bo'lsa:**
- SVG support tekshiring
- Modern brauzer ishlatgan ekanligini tasdiqlang

## Boshqa tillar uchun sozlash
- `uz-UZ` o'rniga boshqa tilni qo'yish mumkin
- Tekst qatorlarini tarjima qiling
- Tashkent sohasi shaharlarini qo'shing

## Kelajak yangilanishlar
- [ ] Bosimlik ma'lumotlari
- [ ] UV index
- [ ] 7 kunlik bashorat
- [ ] Shaharlar bo'yicha search
- [ ] Dark mode
- [ ] Shareflix funksiyasi
