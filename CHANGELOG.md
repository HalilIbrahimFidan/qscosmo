# 📜 Kamuya Açık Sürüm Notları / Public Changelog — QSCOSMO

Bu belge, **QSCOSMO** Web Platformu ve Mobil Uygulaması (`Android` & `iOS`) için kullanıcıya yansıyan önemli sürüm güncellemelerini özetler.  
*This document summarizes user-facing product milestones across the **QSCOSMO** Web Platform and Mobile App (`Android` & `iOS`).*

---

## 🌐 Web & PWA Platformu (`qscosmo.com`)

### `[2.9.4]` — 2026-12-14
- **TR:** AI içerik üretim motorunda yapısal prompt enjeksiyonu izolasyonu ve tedarik zinciri güvenlik sertleştirmesi tamamlandı.
- **EN:** Hardened AI content generation with structural prompt-injection isolation and software supply-chain safeguards.

### `[2.9.3]` — 2026-12-12
- **TR:** İletişim sayfası, alt bilgi (footer) destek penceresi, mobil istemci ve destek talebi kategorileri 8 standart kategoride (`TR`/`EN`) tek merkezde eşitlendi.
- **EN:** Unified all 8 bilingual (`TR`/`EN`) support and contact categories seamlessly across web, footer modals, and mobile clients.

### `[2.9.2]` — 2026-12-10
- **TR:** **%100 Reklamsız ve Üçüncü Taraf İzlemesiz Akademik Platform** geçişi tamamlandı; tüm reklam ve harici analitik betikleri kaldırıldı, işlemsel e-posta altyapısında zorunlu TLS şifrelemesi ve takip pikselsiz iletim aktifleştirildi.
- **EN:** Completed transition to a **100% Ad-Free & Zero Third-Party Tracking** academic platform; removed all external ad/analytics scripts and enforced TLS with zero tracking pixels for transactional email.

### `[2.9.1]` — 2026-12-10
- **TR:** Tam KVKK (7499 sayılı Kanun) ve GDPR uyumluluk paketi: sıfır cihaz GPS izni, harici GeoIP aktarımsız şehir/ülke merkezi düzeyinde bölgesel harita, tek tıkla tam kişisel veri imhası ve aydınlatma/açık rıza ayrımı devreye alındı.
- **EN:** Full KVKK & GDPR compliance upgrade: removed browser GPS prompts and third-party GeoIP sharing in favor of privacy-safe regional maps, unified one-click full personal data erasure, and separated privacy notices from consent checkboxes.

### `[2.9.0]` — 2026-11-30
- **TR:** Sınav istatistiklerindeki AI pedagojik değerlendirme raporları (KTT / APA 7) çoklu sağlayıcılı otomatik yedekleme (failover) motoruna bağlandı; `TR`/`EN` dil bazlı önbellekleme ve rapor yenileme akışı iyileştirildi.
- **EN:** Upgraded AI pedagogical analytics reports (CTT / APA 7) to the multi-provider failover engine with language-aware caching (`TR`/`EN`) and reliable on-demand regeneration.

### `[2.8.9]` — 2026-11-30
- **TR:** **18 Yaş Altı Öğrenci & Çocuk Güvenliği Paketi (KVKK / TMK / GDPR Madde 8 / COPPA):** 13 yaş altı için veli gözetimli kayıt modu, 13–17 yaş için zorunlu veli onayı, eğitmen raporlarında (Analiz, Sınavı Oku, PDF, CSV) öğrenci numarası/veli görünürlüğü, akran gizliliği koruması, 18 yaş altı genel topluluk kurma kısıtı ve topluluk duyuru görselleri için yakınlaştırmalı Lightbox önizleme eklendi.
- **EN:** **Under-18 Learner & Child Safety Suite (KVKK / GDPR Art. 8 / COPPA):** Added guardian-supervised registration for under-13 learners, mandatory parental consent for ages 13–17, instructor-only student ID/guardian visibility across Analytics/Grading/PDF/CSV reports, peer privacy filtering, under-18 public community creation safeguards, and zoomable Lightbox image previews in community feeds.

### `[2.8.8]` — 2026-11-26
- **TR:** Teknik SEO & Akademik Bilgi Bankası iyileştirmeleri: 9 hakemli ölçme-değerlendirme rehberi (`/guides`), dinamik sayfa bazlı yapısal veri (JSON-LD) ve temiz dizinleme mimarisi devreye alındı.
- **EN:** Technical SEO & Academic Knowledge Base release: 9 methodology guides (`/guides`), per-page structured data (JSON-LD), and clean indexing metadata.

### `[2.8.7]` — 2026-11-24
- **TR:** Üretim sunucu katmanı yüksek performanslı `Caddy v2 + PHP-FPM` mimarisine geçirildi; `Zstd`/`Gzip` sıkıştırması ve kalıcı statik önbellekleme ile sayfa açılış hızı belirgin biçimde artırıldı.
- **EN:** Migrated production serving architecture to high-performance `Caddy v2 + PHP-FPM` with automatic `Zstd`/`Gzip` compression and immutable asset caching.

### `[2.8.5 – 2.8.6]` — 2026-11-24
- **TR:** Baskıya hazır PDF soru kağıdı önizleme ve indirme çıktısına çok sayfalı çapraz filigran (watermark) desteği eklendi; online sınav ekranı üst çubuğu dikkat dağıtıcı kontrollerden arındırıldı.
- **EN:** Added multi-page diagonal watermarks to print-ready PDF exam previews and exports; streamlined the online exam-taking header for distraction-free focus.

### `[2.8.0 – 2.8.4]` — 2026-11-24
- **TR:** **Minimalist Gemini Tarzı AI Stüdyosu (1–5 Adım)**, misafir taslak koruma ve giriş sonrası kaldığı adımdan devam etme, sınav oluştururken isteğe bağlı **Sınav Güvenliği (Gözetim)** tercihi, 60 FPS WebGL Likit Hologram arka planı, tek butonlu `Keşfet` üst menüsü ve PWA tam ekran ergonomisi kullanıma sunuldu.
- **EN:** Launched the **Minimalist 5-Step AI Creation Studio**, guest draft persistence with seamless post-login resume/auto-generation, optional per-exam **Exam Security (Proctoring)** toggle, 60 FPS WebGL Liquid Hologram canvas, streamlined `Explore` navbar, and full standalone PWA ergonomics.

### `[2.7.0 – 2.7.9]` — 2026-10 / 2026-11
- **TR:** Web **CosmoGUARD** şifresiz QR & 6 haneli TOTP giriş aktivasyonu, sıfıra yakın gecikmeli anlık SPA geçişleri, süresi dolan sınavlar için aktif oturum tamamlama toleransı (Grace Period), Web + Mobil ortak gözetim denetim kütüğü ve kanonik alan adı yönlendirmesi tamamlandı.
- **EN:** Activated Web **CosmoGUARD** passwordless QR & 6-digit TOTP login, near-instant SPA transitions, active exam session grace periods, unified Web + Mobile proctoring timelines, and canonical domain routing.

### `[1.0.0 – 2.6.x]` — Çekirdek Platform Temeli / Platform Foundation
- **TR:** Dinamik sınav/anket editörü, 9+ soru tipi, canlı KaTeX matematik & 15+ dil IDE kod blokları, açık uçlu sınav okuma paneli, DomPDF/LaTeX kitapçık ve optik form çıktısı, CosmoQuiz Live gerçek zamanlı yarışma arenası, çoklu LLM yedekleme, topluluk ekosistemi, çoklu dosya önizleme (PDF/Word/PowerPoint/LaTeX) ve Lumina Karanlık/Aydınlık tasarım sistemi geliştirildi.
- **EN:** Built the core quiz/survey studio, 9+ question types, live KaTeX math & 15+ language IDE code blocks, dedicated open-ended grading suite, DomPDF/LaTeX booklets & optical forms, CosmoQuiz Live real-time arena, multi-LLM failover, learning communities with multi-format previews, and the Lumina Dark/Light design system.

---

## 📱 Mobil Uygulama (`Android` & `iOS`)

### `[1.0.8]` — 2026-12-10
- **TR:** Cihaz GPS konum izinleri uygulamadan tamamen kaldırıldı; KVKK aydınlatma beyanı ve %100 reklamsız gizlilik metinleri web platformuyla eşitlendi.
- **EN:** Completely removed device GPS location permissions and aligned privacy notices and 100% ad-free legal documentation with the web platform.

### `[1.0.7]` — 2026-11-30
- **TR:** Mobil kayıt ekranına **Bireysel (13+)** ve **Veli Kaydı (<13)** sekmeli akışı, kademeli yaş kapısı, topluluk duyuruları için tam sığdırmalı görsel & tam ekran Lightbox önizleme eklendi.
- **EN:** Added tabbed **Individual (13+)** and **Guardian Registration (<13)** flows, tiered age gate, and full-fit Lightbox image previews inside mobile community feeds.

### `[1.0.4 – 1.0.6]` — 2026-10 / 2026-11
- **TR:** Kalıcı donanım destekli biyometrik giriş (Face ID / Parmak İzi), Google OAuth tek dokunuşla giriş, CosmoGUARD QR/anlık cihaz onayı ve üretim mağaza paketleme süreci tamamlandı.
- **EN:** Delivered persistent hardware-backed biometric sign-in (Face ID / Fingerprint), one-tap Google OAuth, CosmoGUARD QR/push approval sync, and production store builds.
