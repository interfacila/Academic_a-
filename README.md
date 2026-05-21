# 💘 Heartbeat: Dating & Matchmaking Application

Kullanıcı eşleşme algoritmaları, güvenli veritabanı mimarisi ve dinamik kullanıcı etkileşimleri içeren modern bir arkadaşlık platformu projesi.

## ✨ Özellikler

- **🔐 Gelişmiş Kimlik Doğrulama**: JWT (JSON Web Tokens) tabanlı güvenli oturum açma, kullanıcı kayıt ve profil doğrulama süreçleri.
- **🎯 Akıllı Eşleşme Algoritması**: Kullanıcıların ilgi alanları, konumları ve yaş tercihlerine göre optimize edilmiş filtreleme ve eşleşme (Match) sistemi.
- **💬 Gerçek Zamanlı Etkileşim**: Eşleşen kullanıcılar arasında anlık mesajlaşma altyapısı hazırlığı.
- **👤 Detaylı Profil Yönetimi**: Fotoğraf yükleme, biyografi düzenleme, etiket/ilgi alanı seçimi ve tercihlerin dinamik olarak güncellenmesi.
- **❌ Engelleme & Raporlama**: Kullanıcı deneyimini korumak adına güvenli raporlama (Report/Block) mekanizması.

## 🛠️ Kullanılan Teknolojiler

- **Frontend / Mobil:** Flutter (Dart) _[Veya React / HTML-CSS-JS yazdıysan burayı değiştir]_
- **Backend:** Node.js (Express.js) / Python _[Hangisini kullandıysan onu bırak, diğerini sil]_
- **Veritabanı:** SQL (SQLite / PostgreSQL) / MongoDB
- **Kimlik Doğrulama:** JWT (Auth Token Management)

## 📁 Veritabanı İlişkileri (Database Schema)

Sistem ilişkisel veri modelleri üzerine kurgulanmıştır:

- **users**: Kullanıcı temel bilgileri (Id, ad, e-posta, şifre hash, doğum tarihi, konum).
- **profiles**: Genişletilmiş profil detayları (Biyografi, fotoğraflar, ilgi alanları, cinsiyet tercihleri).
- **matches**: Eşleşme tablosu (User1_Id, User2_Id, Durum: Beklemede/Kabul/Red, Tarih).
- **messages**: Mesaj geçmişi (Gönderen_Id, Alan_Id, Mesaj İçeriği, Zaman Damgası).

## 🚀 Kurulum

### 1. Bağımlılıkları Yükleyin
```bash
# Backend için:
npm install   # (veya Python ise: pip install -r requirements.txt)

# Mobil/Frontend için (Eğer Flutter ise):
flutter pub get
