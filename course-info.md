# CSE 392 — Seminar · Ders Özeti

| Alan | Değer |
|---|---|
| Ders Kodu | CSE 392 |
| Ders Adı | Seminar |
| Bölüm | Bilgisayar Mühendisliği (Akdeniz Üniversitesi) |
| Sınıf | 3. Sınıf |
| Öğretim Üyesi | Sinan Uğuz |
| Ders Kapsamı | Mühendislik yönetimi, girişimcilik, sürdürülebilirlik, toplumsal etkiler, bilişim hukuku, etik ilkeler ve öğrenci teknik seminerleri |

## Ders Yapısı ve Sınav Dağılımı

CSE 392 iki ana eksende işlenir:

1. **Kuramsal Seminer Konuları (Vize & Final):** Bilgisayar mühendisliğinin mesleki, toplumsal, hukuki ve etik boyutlarını kapsayan 6 temel slayt ünitesi.
2. **Teknik Seminer Sunumu (Proje / Uygulama):** Öğrencilerin seçtikleri güncel bir mühendislik teknolojisini araştırıp çalışan bir demo/benchmark eşliğinde sunması (ör. repodaki `assignments/grpc-presentation/` — Node.js ve Python arasında REST vs. gRPC kıyaslaması).

### Vize Konuları (`resources/slides/midterm/`)

1. **Project Management, Risk Management and Change Management** — Proje yaşam döngüsü (5 aşama), bilgi alanları, risk denklemi ($\text{Threat} \times \text{Vulnerability} \times \text{Consequence}$), 5 adımlı risk süreci, 4 risk stratejisi, ITSM değişim türleri (Standard, Normal, Emergency) ve Incident / Problem / Change ayrımı.
2. **Entrepreneurship and Sustainable Development** — Girişimcilik kavramları, paydaş beklentileri, 4 yönetim fonksiyonu, KOBİ (SME) avantaj/dezavantajları, 4 aşamalı girişimcilik süreci, inovasyon alanları ve kaynakları, sürdürülebilir kalkınma (Brundtland, 4 boyut, 3R, Cradle-to-Cradle), BM 17 SDG ve geleneksel vs. sürdürülebilir mühendislik.
3. **The Effects of Engineering Applications on Health, Environment and Security** — Sağlık teknolojileri (AI, giyilebilir cihazlar, robotik, MHRS, HES), çevre ve Green Computing, BT'nin çevresel tehditleri (üretim, elektrik tüketimi, e-atık), bilgi güvenliği (CIA üçlüsü), biyometrik güvenlik ve KVKK.

### Final Konuları (`resources/slides/final/`)

4. **Issues Reflected to the Engineering Field of the Age** — Sürekli bilgi güncelleme, gizlilik ve katmanlı güvenlik, iletişim eksikliği, standart eksikliği, nitelikli mühendis açığı, bilgisayar suçlarındaki artış, dijital izolasyon / takım çalışması eksikliği ve yapay zekâ etik sorumluluğu.
5. **Legal Issues in Computer Security** — Fikri mülkiyet (Copyright, Patent, Trade Secret, Trademark), tersine mühendislik, bilginin 5 ekonomik/hukuki özelliği, hukuk sistemleri (Criminal, Civil, Tort, Contract), çalışan–işveren hakları (Work for Hire, Licensed Software, Non-compete), yazılım hatalarında hak arama ve bilgisayar suçlarının tanımlanma/kovuşturma/yakalama zorlukları.
6. **Ethical Principles in IT** — Etik vs. ahlak, mesleki etik vs. değerler, NSPE Etik Kodu (6 genel kural, uygulama kuralları, 9 mesleki yükümlülük), BT'de etik ve hukuki sorunlar, Bilgisayar Etiğinin 10 Emri (CEI 1992), yaygın siber suçlar ve Bilişim Hukuku (ekonomik, toplumsal, politik boyutlar).

## Örnek Teknik Seminer (`assignments/grpc-presentation/`)

- **Konu:** Mikroservis mimarisinde REST (JSON / HTTP 1.1) ile gRPC (Protocol Buffers / HTTP 2) veri aktarım performansı karşılaştırması.
- **Bileşenler:** `protos/data.proto`, Node.js REST (`:3000`) & gRPC (`:3001`) sunucusu, Flask Python istemci/proxy servisi (`:5000`), `bencmark/main.py` ölçüm betiği ve `docs/presentation.pdf` sunum dosyası.

## Temel Terimler Sözlüğü

- **CAB (Change Advisory Board):** Yüksek riskli normal değişim taleplerini onaylayan kurul.
- **CIA Triad:** Confidentiality (Gizlilik), Integrity (Bütünlük), Availability (Erişilebilirlik).
- **Cradle-to-Cradle:** Ürünlerin ömrü sonunda çöp olmak yerine ileri dönüşümle (upcycling) yeni ürüne dönüşecek biçimde tasarlanması.
- **KVKK:** Kişisel Verilerin Korunması Kanunu.
- **Natural Capital:** Doğal kaynakların ekonomik bir varlık (sermaye) olarak ele alınması.
- **NSPE:** National Society of Professional Engineers.
- **SDGs:** BM Sürdürülebilir Kalkınma Amaçları (17 amaç, 169 hedef, 2030 takvimi).
- **SME (KOBİ):** Small and Medium Enterprise — küçük ve orta ölçekli işletme.
- **Tort Law:** Yasa veya sözleşme ihlali dışındaki zararları mahkeme emsalleri (precedents) üzerinden düzenleyen hukuk dalı.
- **Work for Hire:** Çalışanın iş kapsamında ürettiği yazılım/eserin telif hakkının doğrudan işverene ait olması düzeni.
