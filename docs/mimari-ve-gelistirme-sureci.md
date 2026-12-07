# AI-CyberGuard: Mimari, Arayüz ve Geliştirme Süreci

## 1. Amaç ve Kapsam
AI-CyberGuard, oltalama (phishing), sahte bağlantılar, kimlik taklidi ve şüpheli e-posta içeriklerinin incelenmesine yardımcı olmak amacıyla geliştirilmiştir. E-posta içeriği ve başlık verileri analiz edilerek şüpheli göstergeler açıklanır ve kullanıcıya önleyici öneriler sunulur. Sistem otomatik e-posta göndermez ve bağlantılara otomatik erişmez.

## 2. Gereksinim ve Teknik Mimari
- **Gereksinim ve Planlama:** PRD ve önceliklendirilmiş Backlog (12 bilet) ile kapsam ve kabul kriterleri tanımlanmıştır.
- **Mimari Yaklaşım:** Kullanıcıdan alınan e-posta verisinin işlenmesi ve analiz bulgularının arayüzde gösterilmesi üzerine kuruludur. Güvenlik, test edilebilirlik, düşük kaynak tüketimi, az bağımlılık ve yerel ortamda (`localhost:3000`) çalışabilme önceliklendirilmiştir.

## 3. Arayüz ve Kullanım Akışı
- Ana ekranda `.eml` / `.msg` dosyası yükleme veya ham e-posta başlığı yapıştırma seçenekleri ile veri akışı bildirimi yer alır.
- Analiz sonucunda genel durum ve kanıt grupları (kimlik doğrulama, başlık/zincir bilgileri ve bağlantı/alan adı bulguları) kullanıcıya sunulur.

## 4. Aşamalı Süreç ve Dokümantasyon
- **Build:** Frontend ve backend bileşenleri geliştirilmiş; `101/101` test (Node v24.22.0) ile ilk doğrulama yapılmıştır.
- **QA & Security:** Hata düzeltmeleri, test genişletmeleri ve güvenlik incelemesi (`F-01`–`F-05`) gerçekleştirilmiştir.
- **Docs:** `README.md`, `docs/API.md`, `docs/ARCHITECTURE.md` ve `.team/10-docs.md` belgeleri tamamlanarak Docs kapısı onaylanmıştır.
