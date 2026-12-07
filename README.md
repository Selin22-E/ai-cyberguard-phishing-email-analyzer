# AI-CyberGuard — Şüpheli E-posta Analiz Sistemi

**AI-CyberGuard**, şüpheli e-postaların başlıklarını, kimlik doğrulama sinyallerini (`SPF`, `DKIM`, `DMARC` vb.), `Received` zincirini ve bağlantılar/alan adlarını inceleyerek kullanıcıya kanıt atıflı açıklamalar ve karar destek önerileri sunan bir web uygulamasıdır (`http://localhost:3000`).

> **Kapsam ve Güvenlik Notu:** Sistem, otomatik e-posta gönderen veya bağlantılara erişen bir araç değildir; bulgular kesin güvenlik garantisi yerine değerlendirme desteği sunar. Güvenlik incelemesinde saptanan orta (`F-01`–`F-03`) ve düşük (`F-04`–`F-05`) seviyeli bulgular ve açık riskler raporda şeffaf şekilde ele alınmıştır.

---

## İncelenen Referans Depo ve Bağlam

- **Referans Çoklu Ajan İş Akışı Deposu (`sametcelikbicak/opencode-team`):** https://github.com/sametcelikbicak/opencode-team
- **Çalışma Ortamı:** `D:\OpenCode-Odev\AI-CyberGuard` (`localhost:3000`)

---

## Geliştirme, Test ve Güvenlik Özeti

- **Aşamalı Süreç:** PRD, Backlog (12 bilet), UX, Marka, Teknik Mimari, Build, QA, Security ve Docs aşamaları kapı (gate) yaklaşımıyla yürütüldü.
- **Analiz Odakları:** Ham başlık yapıştırma veya `.eml` / `.msg` yükleme, kimlik doğrulama sinyalleri, `Reply-To` / `Return-Path` ve `Received` zinciri, şüpheli bağlantı/alan adı (`typosquat` vb.) kontrolü ve kanıt atıflı açıklama üretimi.
- **Test İlerlemesi:** Build aşamasında `101/101` test; QA aşamasında `106` ve `112` test; güvenlik düzenlemeleri sonrasında `120` başarılı test (`0` hata / atlanan test).
- **Güvenlik İncelemesi (`F-01`–`F-05`):** İstek gövdesi boyutu sınırı, oturum/istek hız sınırlandırması ve `localhost` varsayılan bağlanma düzenlemesi ele alındı; kalan düşük/açık riskler dokümantasyonda korundu.

---

## Depo İçeriği

- `README.md` — Proje özeti, referans bağlantı, test/güvenlik özeti ve doküman haritası.
- `docs/mimari-ve-gelistirme-sureci.md` — Amaç, kapsam, gereksinim/mimari yaklaşımı, arayüz ve Build/QA/Security/Docs aşamaları.
- `docs/test-ve-guvenlik-bulgulari.md` — E-posta ve bağlantı analizi testleri, `101 -> 106 -> 112 -> 120` test süreci ve `F-01`–`F-05` güvenlik bulguları.
- `references/kaynaklar.md` — Referans alınan GitHub deposu ve çalışma notları.
