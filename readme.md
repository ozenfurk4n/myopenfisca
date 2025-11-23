# TR Kural Motoru – Genişletilebilirlik Fizibilite Notu

- **Amaç:** Yatırım teşvik, vergi ve SGK kurallarını hesaplayan motorun; ihracat, Ar-Ge, turizm ve diğer mevzuatlara ek iş çıkarmadan genişleyip genişleyemeyeceğini değerlendirmek.

## 1) Entity yapısı: modüler olursa genişler
- Entity’ler birbirinden bağımsız modüller olmalı. Örn. çekirdekte `Investment`, `Facility`, `Company`; ihracat desteği eklerken sadece `ExportCompany`, `OverseasOffice`, `MarketResearchProject` eklenir.
- Çekirdeğe dokunmadan yeni klasör eklenir: `entities/export_entities.py`.

## 2) Eligibility / Amount: mevzuattan ayrışırsa sorunsuz
- Eligibility ve amount modelleri çekirdekten bağımsız kalmalı. Örn. yatırım teşvikte `is_osb_location`, `investment_contribution_rate`; ihracatta `is_target_market_country`, `max_supportable_expense`.
- Yeni mevzuat yeni kural dosyası olarak gelir: `measures/export/eligibility.py`, `measures/export/amount.py`.

## 3) Parametre motoru: çok boyutlu olursa yeni alan eklenir
- Parametreler yıl, ülke grubu, faaliyet türü gibi çok boyutlu tanımlanmalı. Örn. yatırım teşvik: `investment_contribution_rate[year]`; ihracat: `support_rate[year][country_group][activity_type]`.
- Parametreler YAML ile eklenir; çekirdek kod değişmez.

## 4) Hukuki referans modeli: ortak kalırsa yinelenmez
- Referans sınıfı tüm mevzuat türlerini kapsayacak esneklikte olmalı. Örn. yatırım teşvik: `(decree_no="2012/3305", article="15", paragraph="3", subparagraph="b")`; ihracat: `(communique_no="2014-8", article="12", paragraph="2")`.
- Aynı model karar, tebliğ, usul ve esaslar için kullanılır; yeni mevzuatta sadece yeni referans eklenir.

## 5) Çekirdek motor: sabit kalırsa paketler serbestçe gelir
- `engine/simulation.py`, `engine/legal_system.py`, `periods/legal_period.py` değişmeyen çekirdek olmalı.
- Yeni alan eklemek, yeni klasör eklemekle sınırlı kalır: `measures/sgk/`, `measures/export/`, `measures/arge/`.

## Sonuç
- Entity’ler modüler, eligibility/amount bağımsız, parametreler çok boyutlu, hukuki referans modeli ortak ve çekirdek motor sabit kalırsa; yatırım teşvikten vergi, SGK, ihracat, Ar-Ge ve diğer mevzuatlara mimari olarak sürdürülebilir genişleme mümkündür.
