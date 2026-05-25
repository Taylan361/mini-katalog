# 📱 Mini Katalog Uygulaması

Flutter ile geliştirilmiş; kullanıcıların ürünleri görüntüleyebildiği, detaylarını inceleyebildiği ve sepetine ekleyebildiği basit, şık ve modern bir ürün kataloğu uygulamasıdır.

## ✨ Özellikler

- **Ana Sayfa:** Kullanıcıyı karşılayan şık bir tasarım, ürün listesine hızlı erişim sağlayan yönlendirme alanı.
- **Ürün Listesi:** Tüm ürünleri grid (ızgara) formatında görüntüleme, kategori bazlı filtreleme ve arama özellikleri.
- **Ürün Detayı:** Seçilen ürünün büyük görselini, özelliklerini, açıklamasını ve fiyatını gösteren detay sayfası.
- **Sepet:** Sepete eklenen ürünlerin miktarını listeleme, arttırıp azaltma ve toplam tutarı dinamik olarak hesaplama.
- **Anlık Sepet Rozeti (Badge):** Ürün listesinde gezinirken sepet ikonunun üzerinde o an sepette olan ürün miktarını gösteren sayaç.

## 🛠 Kullanılan Teknolojiler
- **Framework:** Flutter & Dart
- **Flutter Sürümü:** 3.10.7
- **Durum Yönetimi (State Management):** Temel Flutter durum yönetimi
- **Mimari:** Temiz ve modüler klasör yapısı (`models`, `screens`, `widgets`, `data`)

## 📸 Ekran Görüntüleri

<p align="center">
  <img src="screenshots/home.png" width="220" alt="Ana Sayfa"/>
  &nbsp;&nbsp;
  <img src="screenshots/products.png" width="220" alt="Ürün Listesi"/>
  &nbsp;&nbsp;
  <img src="screenshots/detail.png" width="220" alt="Ürün Detayı"/>
  &nbsp;&nbsp;
  <img src="screenshots/cart.png" width="220" alt="Sepet"/>
</p>

## 🚀 Kurulum

Projeyi bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyin:

1. **Projeyi klonlayın:**
```bash
git clone https://github.com/Taylan361/mini-katalog.git
cd mini-katalog
```

2. **Bağımlılıkları yükleyin:**
```bash
flutter pub get
```

3. **Uygulamayı çalıştırın:**
```bash
flutter run
```

## 📁 Klasör Yapısı

```text
lib/
 ┣ data/
 ┃ ┗ products_data.dart        # Sabit (mock) ürün verisi ve Apple CDN görselleri
 ┣ models/
 ┃ ┗ product.dart              # Ürün veri modeli (id, isim, fiyat, resim vb.)
 ┣ screens/
 ┃ ┣ home_screen.dart          # Ana sayfa
 ┃ ┣ product_list_screen.dart  # Ürünleri listeleme ve arama sayfası
 ┃ ┣ product_detail_screen.dart# Seçilen ürünün detaylarının bulunduğu sayfa
 ┃ ┗ cart_screen.dart          # Sepetteki ürünlerin tutarını hesaplayan ekran
 ┣ widgets/
 ┃ ┗ product_card.dart         # Ürünleri grid yapısında gösteren özel kart widget'ı
 ┗ main.dart                   # Uygulama başlangıcı, tema ve route ayarları
```

## 📜 Lisans
Bu proje eğitim amaçlı geliştirilmiş olup açık kaynaklıdır. İstediğiniz gibi kullanabilir ve geliştirebilirsiniz.
