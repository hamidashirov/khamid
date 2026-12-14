KHAMID — hostingga yuklash

Yuklanadigan fayllar (papka tuzilishini o'zgartirmang):
  index.html
  css/style.css
  js/main.js
  assets/khamid-night-city.gif
  assets/khamid-night-city-still.jpg
  assets/og.jpg
  assets/favicon.svg
  robots.txt
  sitemap.xml

Hamma narsa hosting ildizidagi public_html (yoki www / htdocs) papkasiga tushishi kerak.
Faqat statik fayllar: server tomoni (PHP, baza) kerak emas.

khamid.uz domenini ulash:
  1. Domen .uz registratori panelida (masalan, UZINFOCOM / akkreditatsiyalangan registrator)
     "DNS" yoki "Nameserver" bo'limiga kiring.
  2. Hosting (Netlify, Cloudflare Pages, GitHub Pages yoki oddiy hosting) bergan yozuvlarni kiriting:
       - Oddiy hosting: A yozuvi  @  ->  hosting IP manzili;  CNAME  www -> khamid.uz
       - Netlify/Cloudflare/GitHub: ular ko'rsatgan A yoki CNAME yozuvlari
     Yoki domen nameserverlarini hosting bergan nameserverlarga almashtiring.
  3. Hosting panelida "Add domain" orqali khamid.uz va www.khamid.uz ni qo'shing.
  4. DNS yangilanishini 1–24 soat kuting.
  5. SSL (HTTPS) ni yoqing (Let's Encrypt — odatda bitta tugma).
  6. www -> khamid.uz yo'naltirishni (redirect) yoqing.
