# Routier HW05 – yerel test

Node.js 22 LTS önerilir. VS Code ile bu klasörü açın. Terminalde `npm install` ve `npm run dev` çalıştırın. Tarayıcıda http://localhost:5173/ açın. Supabase Authentication > URL Configuration > Redirect URLs listesine `http://localhost:5173/` ekleyin; mevcut Site URL ve GitHub adresini silmeyin. Google Cloud callback adresi değişmez.

T1: yeni Google hesabı, profil adı ve sıfır istatistikler. T2: araç ekle, çıkış yap, aynı hesapla giriş yap ve aracın kaldığını kontrol et. T3: sağlayıcı sayfasında iptal et; OAuth hata dönüşünde Türkçe mesaj beklenir. Tarayıcı geri tuşuyla dönmek sağlayıcı hata dönüşü değildir. T4: çıkış, yenileme ve geri tuşu ile korumalı ekranları kontrol et. T5: ikinci hesapla giriş, araçlar ve sürüşlerin ayrı olduğunu kontrol et.

`npm run build` başarılı olursa dist/ yayın çıktısıdır. Testler geçmeden GitHub Pages dosyalarını değiştirmeyin. Bu paket mevcut HTML'deki CSS'i korur ve yeni Vite yapılandırması kullanır. Npm ağ erişimi olmadığı için bu ortamda bağımlılıklar kurulamadı; JSX sözdizimi kontrolü yapıldı, gerçek derleme ve canlı OAuth testleri yapılmadı. Eski ortak konum/ayar anahtarları yeni hesaplara aktarılmaz. Mevcut Supabase projesi kullanılır; testte eklenen kayıtlar gerçek veritabanına yazılır. Client secret eklemeyin.
