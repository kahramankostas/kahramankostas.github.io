# YBS 301 – Veri Madenciliği · 14. Hafta (Son Ders)
## Sunuma Paralel Hızlı Hazırlık ve Ders Anlatım Notu (Slayt 1–28)

* **Sunum:** `YBS301_Son_Ders_PCA_Topluluk_ve_Kapanis.pptx` (28 slayt)
* **Uygulama Defteri:** `07_pca_ve_topluluk.ipynb`
* **Dayanak Ders Notları:** `Calisma_Notlari/06.md` (PCA) ve `Calisma_Notlari/07.md` (Topluluk Öğrenmesi)
* **Final Bağlantısı:** `final/YBS301 Veri Madenciliği – Final Soru Havuzu (Temel Düzey).md` — Bölüm 7 (Soru 51–55, T9) ve Bölüm 8 (Soru 56–60, T11)

---

## ⏱️ Ders Akış ve Zaman Planı (90 Dakika · 2 × 45 dk)

| Zaman | Blok | Slaytlar | Notebook Bölümü |
| :---: | :--- | :---: | :---: |
| **00–08 dk** | Giriş: Dönem Muhasebesi & Yol Haritası | Slayt 1–3 | Bölüm 0 (Kurulum) |
| **08–35 dk** | **Bölüm 1:** Boyut Laneti & PCA + Mini Quiz | Slayt 4–12 | Bölüm 1–3 |
| **35–45 dk** | Kısa Ara / Canlı Notebook Gösterimi (Scree & 2B PCA) | — | Bölüm 2–3 |
| **45–75 dk** | **Bölüm 2:** Topluluk Öğrenmesi (RF, GB, Voting, Önem) + Mini Quiz | Slayt 13–23 | Bölüm 4–7 |
| **75–90 dk** | **Bölüm 3:** Sahada Model (Drift), Etik/KVKK & Dönem Kapanışı | Slayt 24–28 | Bölüm 8–9 |

> **Dersten önce 2 dakikalık kontrol:**
> 1. `YBS301_Son_Ders_PCA_Topluluk_ve_Kapanis.pptx` dosyasını tam ekranda açıp grafikleri kontrol edin.
> 2. `07_pca_ve_topluluk.ipynb` defterinde **Bölüm 0** hücresini önceden çalıştırıp hazır bekletin (harici veri gerektirmez, internet olmasa da çalışır).
> 3. Tahtada elle gösterilecek 3 kısa hesap için bu notun sonundaki **Tahta Kopya Kâğıdı** bölümüne göz atın.

---

# GİRİŞ (SLAYT 1–3)

### Slayt 1 · Kapak: Eksik Halkaları Tamamlamak
* **Ana mesaj:** Dönemin son dersinde, 13 haftalık yapbozun son 3 parçasını yerine oturtuyoruz.
* **Konuşma ipucu:** *"Geçen hafta birliktelik kurallarını bitirirken 'Bir ağaç yanılır, orman daha az yanılır' diyerek söz vermiştik. Bugün hem o sözü tutuyoruz hem de 9. haftada 1 slaytta selamlaştığımız PCA'yı derinleştirip dönemi KDD'nin 5. aşaması ve etikle kapatıyoruz."*

### Slayt 2 · 13 Haftada Nereye Geldik, Hangi 3 Halka Eksik Kaldı?
* **Ana mesaj:** Bugün anlatılanlar ekstra/opsiyonel konular değil; hem veri madenciliğinin çekirdeği hem de **final sınavının doğrudan 7. ve 8. bölümleri**.
* **Vurgu:** Öğrencilerin dikkatini en başta toplamak için final bağlantısını net söyleyin: *"Final havuzundaki 51–60 arası test soruları ile T9 ve T11 açık uçlu soruları tam olarak bugünkü dersten."*

### Slayt 3 · Bugünün Yol Haritası (5 Durak)
* **Ana mesaj:** İki ana teknik blok (PCA + Topluluk) + bir YBS kapanış bloğu (Drift, KVKK, Büyük Resim).
* **Hızlı geçiş:** Slaytta 30 saniyeden fazla oyalanmayın; defter (`07_pca_ve_topluluk.ipynb`) ve iki çalışma notunun (`06.md`, `07.md`) paralel olduğunu belirtip doğrudan Slayt 4'e geçin.

---

# BÖLÜM 1 · BOYUT İNDİRGEME VE PCA (SLAYT 4–12)

### Slayt 4 · Neden Boyut İndirgeriz? Boyut Laneti (Curse of Dimensionality)
* **Ana mesaj:** "Ne kadar çok sütun, o kadar iyi model" düşüncesi bir **yanılgıdır**.
* **Sınıfa soru:** *"Müşteri tablomuzda 5 sütun yerine 500 sütun olsa modelimiz kesin daha mı iyi olur?"*
* **Anlatım vurgusu:**
  * 4 etkiyi sırayla bağlayın: (1) Uzay seyrelir, (2) Mesafeler anlamsızlaşır — **KNN ve K-Means** çuvallar, (3) Gürültülü sütunlar **overfitting** yaratır, korelasyonlu sütunlar **çoklu doğrusallık** çıkarır, (4) 30 sütunu ekrana çizemezsiniz.
  * **Bavul analojisi:** Tatile giderken 30 eşyayı değil, en çok iş görenleri sıkıştırıp alırsınız.

### Slayt 5 · Özellik Seçimi mi, Özellik Çıkarımı mı?
* **Ana mesaj:** Seçim mevcut sütunları korur (**yorumlanabilir**); çıkarım (PCA) sütunları matematiksel olarak karıştırır (**sıkıştırır**).
* **Kısa hatırlatma (Filter / Wrapper / Embedded):**
  * **Filter:** Hızlı, modelden bağımsız (korelasyon, Ki-Kare).
  * **Wrapper:** RFE — modeli tekrar eğitir, yavaş ama isabetli.
  * **Embedded:** Model eğitilirken seçer (Lasso / ağaç önemleri).
* **Karar cümlesi:** *"Müdür 'hangi değişkenler etkili?' diyorsa **Özellik Seçimi**; çoklu doğrusallık ve 2B görselleştirme gerekiyorsa **PCA**."*

### Slayt 6 · PCA'nın Sezgisi: En İyi Açıdan Fotoğraf Çekmek *(Grafikli)*
* **Ana mesaj:** PCA veriyi silmez; koordinat sistemini verinin **en çok yayıldığı (en yüksek varyanslı)** yöne döndürür.
* **Benzetme (Çay bardağı):** Bardağı tam tepeden çekerseniz sadece bir daire görürsünüz (kulpu ve boyu kaybolur). Tam yandan çekerseniz tek karede en fazla bilgiyi yakalarsınız.
* **Grafik okuma:**
  * Kırmızı ok (**PC1**): Veri bulutunun en uzun ekseni (%94 varyans). Noktaları sadece bu eksene düşürsek bile çoğu bilgi korunur.
  * Mavi ok (**PC2**): PC1'e tam **90° dik**.
* **Kritik sınav noktası:** **Ortogonallik** → `corr(PC1, PC2) = 0`! *(Final Soru 54'ün birebir cevabı!)*

### Slayt 7 · Arka Planda Ne Oluyor? 4 Adımda PCA
* **Ana mesaj:** Lineer cebir detayına boğulmadan 4 adımı sezgiyle bilmek yeterlidir.
* **Anlatım:**
  1. **Standartlaştır** (`StandardScaler` — ortalama 0, std 1).
  2. **Kovaryans / Korelasyon Matrisi** (hangi sütunlar birlikte hareket ediyor?).
  3. **Özvektör & Özdeğer:** Özvektör = *yön* (ağırlıklar), Özdeğer = *o yöndeki varyans miktarı*. Büyükten küçüğe sıralanır.
  4. **İzdüşüm:** İlk `k` eksene yansıt (`n × p` → `n × k`).
* **Alt formül:** `PC₁ = w₁₁·z₁ + w₁₂·z₂ + …` — her bileşen, orijinal değişkenlerin ağırlıklı toplamıdır.

### Slayt 8 · Ölçekleme Neden Şart? *(Grafikli + 💻 Notebook Bölüm 1)*
* **Ana mesaj:** PCA varyansı arar; TL cinsinden harcamanın varyansı (~15 milyon), yaşın (~150) 100.000 katı olduğu için ölçeklemezseniz `PC1` tamamen harcamaya yapışır.
* **Sınıfa soru:** *"Bu sorunu daha önce hangi algoritmalarda görmüştük?"* → **KNN, K-Means, Lojistik Regresyon** (mesafe/katsayı/varyans tabanlılar). *Ağaçlarda ise gerekmez!*
* **💻 Canlı Demo:** `07_pca_ve_topluluk.ipynb` **Bölüm 1**'i çalıştırıp ölçeklemesiz `PC1` ağırlığının `~1.00` çıktığını gösterin.
* **Sınav bağlantısı:** Final Soru 53 & T9c.

### Slayt 9 · Kaç Bileşen Seçilmeli? Scree Grafiği & Kümülatif Varyans *(Grafikli + 💻 Notebook Bölüm 2)*
* **Ana mesaj:** Üç pratik kural vardır: **%80–%95 kümülatif varyans eşiği**, **Scree dirseği**, veya görselleştirme için **`k = 2/3`**.
* **Grafik okuma (Wine · 13 özellik):** PC1 tek başına %36,2; ilk 5 bileşenle %80'i, ilk 10 bileşenle %95'i yakalıyoruz.
* **Kod püf noktası:** `PCA(n_components=0.95)` yazdığınızda `0 < x < 1` ondalık olduğu için scikit-learn %95'i koruyacak bileşen sayısını **otomatik** seçer; `n_components=2` (tam sayı) ise doğrudan 2 bileşen verir.
* **Görselleştirme kuralı:** 2B PCA grafiği çizerken eksenlere mutlaka `PC1 (%44,3)` gibi yüzdeyi yazın! İki eksen sadece %25 açıklıyorsa grafik verinin %75'ini gizliyordur.

### Slayt 10 · Kodda PCA: Sızıntısız Pipeline ve Bileşen Yükleri *(💻 Notebook Bölüm 3)*
* **Ana mesaj:** `StandardScaler` gibi `PCA` da **sadece eğitim verisinde (`X_train`) fit edilir** — bu yüzden her zaman `Pipeline` içine konur.
* **En sık hata vurgusu:** `PCA().fit_transform(X_all)` → sonra `train_test_split` = **VERİ SIZINTISI!**
* **YBS / Sunum kuralı:** Kümeleme + PCA yaparken grafiği `PC1`–`PC2` ile çizin, ama yöneticiye sunacağınız segment özet tablosuna **orijinal yaş ve harcama ortalamalarını** yazın (`PC1 = 1,4` yöneticiye bir şey ifade etmez).
* **💻 Canlı Demo:** Defter **Bölüm 3** — Breast Cancer'da 30 sütun 10 bileşene inerken ROC-AUC neredeyse hiç düşmüyor.

### Slayt 11 · PCA Her Derde Deva mı? Ne Zaman Kullanılmamalı?
* **Ana mesaj:** PCA **denetimsizdir (`y`'ye bakmaz)** ve bilgi atar — dolayısıyla her zaman model skorunu artırmaz!
* **4 sınırı 1'er cümleyle geçin:**
  1. **y'ye bakmaz:** En yüksek varyans bazen gürültüdür, sınıfı ayıran bilgi PC5'te olabilir. *(Final Soru 55!)*
  2. **Doğrusal varsayım:** Sarmal/halka yapılar için **t-SNE / UMAP** (yalnızca görselleştirme için, yeni veriye `transform` edilmez).
  3. **Yorumlanabilirlik kaybı:** Kredi reddi gerekçesinde "PC1 düşük" diyemezsiniz. *(Final T9c dezavantaj sorusu!)*
  4. **Az sütun & aykırı değer:** 5–6 temiz sütunda gereksizdir; aykırı değerler varyansı çeker.

### Slayt 12 · Mini Quiz · PCA (Final Provası)
* **Uygulama:** Öğrencilere **2 dakika** verin, sağdaki çözüm kutusunu önce sözlü tartışıp sonra doğrulayın.
* **Tahta kontrolü (Soru 1 / Final T9):**
  * `0,45` → `0,70` → `0,85` (**%80 geçildi: 3 bileşen**) → `0,93` (**%90 geçildi: 4 bileşen**) → `0,98` → `1,00`.
  * Soru 2: `0` (ortogonal).
  * Soru 3: `Hayır` (denetimsiz).

---

# BÖLÜM 2 · TOPLULUK ÖĞRENMESİ (SLAYT 13–23)

### Slayt 13 · Bölüm 2 Kapak: Bir Ağaç Yanılır, Orman Daha Az Yanılır
* **Geçiş:** *"10 dakikalık aradan sonra dönemin en güçlü model ailesine geçiyoruz. Kaggle yarışmalarında ve sektörde tablo verisinin kralı olan yöntemler: Topluluk Öğrenmesi."*

### Slayt 14 · Kalabalığın Bilgeliği: Neden Tek Model Yetmez? *(Grafikli + 💻 Notebook Bölüm 4)*
* **Ana mesaj:** Birbirinden farklı ve yazı turadan iyi modeller oylama yapınca hatalar birbirini götürür.
* **Hikâye (30 sn):** 1906'da Francis Galton köy panayırında 787 kişinin bir öküzün ağırlığı tahminine baktı; tek tek tahminler saçmaydı ama 787 tahminin ortalaması gerçek ağırlığı neredeyse gramına kadar tutturdu.
* **Grafiği konuşturun:**
  * Turuncu eğri (`p = 0,70`): 1 model %70 → 3 model %78,4 → 11 model %92,2 → 25 model **%98,3**!
  * Gri eğri (`p = 0,45`): Her model yazı turadan kötüyse kalabalık büyüdükçe başarı **düşer**!
* **İki şartı tekrarlayın:** (1) `> %50` başarı, (2) **Çeşitlilik** (aynı hatayı yapan 5 kopya model hiçbir işe yaramaz).

### Slayt 15 · Sapma–Varyans Dengesi (Bias–Variance Tradeoff) *(Grafikli)*
* **Ana mesaj:** Topluluk yöntemlerinin iki ana kolu, bu dengenin iki farklı ucunu çözer: **Bagging varyansı, Boosting sapmayı düşürür.**
* **Hedef tahtasını okuyun:**
  * **Yüksek Varyans = Aşırı Öğrenme** (derin karar ağacı, `max_depth=None` → oklar dağınık). Bunu **Bagging / Random Forest** çözer.
  * **Yüksek Sapma = Eksik Öğrenme** (sığ ağaç, `max_depth=1–3` → oklar hep aynı yanlış yerde). Bunu **Boosting** çözer.
* **Sınav bağlantısı:** Final T11a'nın en kritik puan kalemi!

### Slayt 16 · Üç Temel Strateji: Bagging, Boosting ve Stacking
* **Ana mesaj:** Bagging **paralel**, Boosting **ardışık**, Stacking **iki katmanlı** çalışır.
* **Anlatım kolaylığı (Spor/Ekip analojisi):**
  * **Bagging:** 100 uzman birbirinden habersiz raporu yazar, sonunda oylama yapılır.
  * **Boosting:** 1. uzman çözer, 2. uzman yalnızca 1.'nin yanlış yaptığı soruları düzeltir, 3. uzman kalan hataları düzeltir…
  * **Stacking:** Farklı branşlardan uzmanlar (Lojistik, RF, KNN) görüş verir; bir başhekim (**meta-model**) kime hangi durumda güveneceğini öğrenir.
* **Sınav bağlantısı:** Final Soru 56, 57 ve T11a.

### Slayt 17 · Rastgele Orman (Random Forest): İki Rastgelelik Kaynağı *(💻 Notebook Bölüm 4)*
* **Ana mesaj:** Random Forest = **Bootstrap Örnekleme** + **Düğümde Rastgele Özellik Alt Kümesi (`max_features='sqrt'`)**.
* **Sınıfa soru:** *"Sadece veriden farklı bootstrap örneklemleri alsak yetmez miydi? Neden bir de sütunları rastgele kısıtlıyoruz?"*
  * **Cevap:** Churn'de `sözleşme_türü` gibi çok baskın bir değişken varsa, her ağaç yine en tepede aynı soruyla başlar; ağaçlar ikiz gibi olur ve **çeşitlilik** ölür!
* **OOB (Out-of-Bag) vurgusu:** Yerine koyarak N satır çekince satırların **~%36,8**'i hiç seçilmez → o ağaç için bedava test verisi (`oob_score=True`).
* **Alt şerit:** Ağaç tabanlı olduğu için `StandardScaler` **gerekmez** (ama `OneHotEncoder` gerekir). `n_estimators`'ı artırmak ezberi artırmaz!

### Slayt 18 · Boosting: Hatalardan Ders Alan Ardışık Takım *(Grafikli + 💻 Notebook Bölüm 5)*
* **Ana mesaj:** Gradient Boosting'de her yeni ağaç doğrudan fiyatı değil, bir öncekinin **kalan hatasını (artığını / residual)** tahmin etmeyi öğrenir.
* **Tahta / Grafik üzerinden 1 dakikada takip edin:**
  * Gerçek ev fiyatı = **3.000 bin TL**.
  * `F₀` (ortalama) = **2.200 bin TL** → Artık = **+800**.
  * 1. Ağaç `+700` tahmin ediyor; ama hepsini birden eklemiyoruz! `η = 0,1` (*learning_rate*) ile çarpıp ekliyoruz: `2.200 + 70 = 2.270`.
  * Yeni artık `+730` → 2. Ağaç bunu kapatıyor… Alttaki turuncu çubukların adım adım sıfıra indiğini gösterin.
* **AdaBoost (kısa not):** Yanlış bilinen satırların ağırlığını artırır, çok sığ (`max_depth=1`) ağaçlarla ilerler; ama yanlış etiketli aykırı kayıtlara duyarlıdır.

### Slayt 19 · Boosting'de Kritik Takas ve Modern Kütüphaneler *(Grafikli + 💻 Notebook Bölüm 5)*
* **Ana mesaj:** Random Forest ile Gradient Boosting arasındaki **en büyük pratik fark**: RF'de ağaç sayısı arttıkça ezber artmaz; GB'de ise fazla ağaç gürültüyü ezberleyip test hatasını yükseltir!
* **Grafik vurgusu:** Yeşil dikey çizgi = **Erken Durdurma (`early_stopping=True`)**. Küçük `learning_rate` (`0,05`) + dengeli `n_estimators` + sığ ağaç (`max_depth=2–4`) altın üçlüdür.
* **Sektör haritası (Sağ tablo):**
  * `HistGradientBoostingClassifier`: Ek kurulum yok, `NaN`'ları doğal işler!
  * **XGBoost / LightGBM / CatBoost:** Dönem projelerinde veya iş görüşmelerinde duyacakları 3 standart isim (özellikle CatBoost çok kategorili veride harika).

### Slayt 20 · Voting (Hard vs. Soft) ve Stacking *(💻 Notebook Bölüm 6)*
* **Ana mesaj:** Hard Voting sadece **etiketleri** sayar; Soft Voting **olasılıkların ortalamasını** alır — ve aynı veride **zıt karar** verebilirler!
* **Final T11c örneğini sınıfla birlikte çözün:**
  * Olasılıklar: `0,55` · `0,52` · `0,10` (eşik `0,50`).
  * **Hard Voting:** Evet, Evet, Hayır → **2'ye 1 EVET!** (Model 3'ün çok emin olduğu `0,10` bilgisi çöpe gitti.)
  * **Soft Voting:** `(0,55 + 0,52 + 0,10) / 3 = 0,39 < 0,50` → **HAYIR!**
* **Sonuç:** Modellerin güven derecesini koruduğu için **Soft Voting** genellikle daha iyidir.

### Slayt 21 · Kara Kutuyu Aralamak: `feature_importances_` vs. `permutation_importance` *(💻 Notebook Bölüm 7)*
* **Ana mesaj:** Topluluk modelleri tek ağaç gibi çizilemez; ama **permütasyon önemi** ile kara kutuyu güvenilir biçimde aralayabiliriz.
* **İki tuzak (`feature_importances_`):** (1) Yön (+/-) söylemez, (2) Çok benzersiz değerli (hatta rastgele!) sütunlara yapay yüksek puan verir.
* **💻 Canlı Demo (Sınıfın en sevdiği kısım!):** `07_pca_ve_topluluk.ipynb` **Bölüm 7**'de tamamen rastgele bir `sahte_id_gurultu` sütunu ekleyip `feature_importances_` ile `permutation_importance` farkını ekranda gösterin!
* **Tek cümlelik ileri not:** Tekil müşteri bazlı (+/- yönlü) açıklama için sektörde **SHAP** değerleri kullanılır.

### Slayt 22 · Tek Ağaç vs. Random Forest vs. Gradient Boosting + Kod
* **Ana mesaj:** Ortak scikit-learn API'si sayesinde aynı `Pipeline` içine sadece modeli koyup 5 katlı CV ile yarıştırıyoruz.
* **Önemli YBS uyarısı (kodun son satırı):** Önce mutlaka **Dummy** ve **Lojistik Regresyon** ile kıyaslayın! Karmaşık model her zaman kazanmaz.

### Slayt 23 · Mini Quiz · Topluluk Öğrenmesi (Final Provası)
* **Uygulama:** 2 dakika düşünme + sözlü çözüm.
* **Özellikle Soru 3'ü sınıfta tartıştırın:** *"Lojistik AUC = 0,842, Gradient Boosting AUC = 0,845. Banka kredi risk birimine hangisini önerirsiniz?"* → **Lojistik Regresyon!** `0,003`'lük ihmal edilebilir fark için yasal açıklanabilirlikten ve hızdan vazgeçilmez. *(Bu soru YBS bakış açısını mühürler!)*

---

# BÖLÜM 3 · SAHADA MODEL, ETİK VE DÖNEM KAPANIŞI (SLAYT 24–28)

### Slayt 24 · KDD 5. Aşama: Model Sahaya Çıktıktan Sonra Ne Olur? *(💻 Notebook Bölüm 8)*
* **Ana mesaj:** Model sabit bir yazılım değildir; dünya değiştikçe performansı sessizce erir (**Drift**).
* **İki kavramı Türkiye'den çok somut örnekle ayırın:**
  * **Data Drift (Veri Kayması):** Girdi `X` kayar — ör. yüksek enflasyonla 2024'te 400 TL olan ortalama sepet 2026'da 2.500 TL olur.
  * **Concept Drift (Kavram Kayması):** `X → y` ilişkisi değişir — pandemi veya yeni bir rakip gelince müşteri terk davranışı kökten değişir.
* **💻 Kısa Demo:** Defter **Bölüm 8**'de tek hücrede veriyi kaydırıp model doğruluğunun nasıl düştüğünü gösterin (15 saniye).

### Slayt 25 · YBS Sorumluluğu: Veri Etiği, KVKK ve Algoritmik Yanlılık
* **Ana mesaj:** Teknik ekip *"model %92 doğru"* der; **YBS mezunu** *"yasal mı, adil mi, açıklanabilir mi?"* diye de sorar.
* **3 sütun:**
  1. **KVKK:** Açık rıza, amaçla sınırlılık, anonimleştirme (TC, telefon modelde olmaz!).
  2. **Algoritmik Yanlılık:** Geçmişteki insan önyargısını öğrenen model ayrımcılığı otomatikleştirir; cinsiyeti silseniz bile **vekil değişkenler** (posta kodu, okul) ayrımcılığı taşıyabilir.
  3. **Açıklanabilirlik (XAI):** Kredi/sağlık/işe alım kararlarında "algoritma dedi" mazeret olamaz.

### Slayt 26 · Dönemin Büyük Resmi: 14 Haftada Nereden Nereye?
* **Anlatım:** 1. haftada tahtaya çizdiğiniz KDD sürecini 6 blokta hızlıca selamlayın: DIKW/Tuzaklar → Veri Rafinerisi & Python → Görselleştirme → scikit-learn & Metrikler → Kümeleme & Birliktelik → PCA, Topluluk & Etik. Öğrencilere dönemin bütünlüğünü hissettirin.

### Slayt 27 · Akılda Kalsın: Veri Madencisinin 6 Altın Kuralı
* **Final öncesi 1 dakikalık özet:**
  1. **İş sorusu önce**
  2. **Sızıntı yapma** (`Pipeline`)
  3. **Ölçekle** (mesafe/katsayı/PCA'da şart, ağaçta değil)
  4. **Metriği seç** (dengesizde Accuracy tuzağı; kanser: Recall, pahalı kampanya: Precision, sepet: Lift)
  5. **Basiti yen** (`Dummy` + Lojistik referansı)
  6. **İş diliyle anlat** (Küme 0 / PC1 değil, segment adı ve aksiyon)

### Slayt 28 · Kapanış: Veri Konuşur; Doğru Soruyu Sorana
* **Final hatırlatması:** `Calisma_Notlari/01–07.md` ve `final/Final Soru Havuzu` (60 test + 11 açık uçlu + cevap anahtarı) repoda hazır. Başarılar dileyip dersi kapatın.

---

# 📋 TAHTA KOPYA KÂĞIDI (ELLE ÇÖZÜLECEK 3 HIZLI HESAP)

### 1. PCA Kümülatif Varyans (Slayt 12 / Final T9)
Verilen oranlar: `0,45 · 0,25 · 0,15 · 0,08 · 0,05 · 0,02`
* PC1: `0,45` (%45)
* PC1–2: `0,45 + 0,25 = 0,70` (%70)
* PC1–3: `0,70 + 0,15 = 0,85` → **En az %80 için 3 bileşen**
* PC1–4: `0,85 + 0,08 = 0,93` → **En az %90 için 4 bileşen**
* PC1–5: `0,98` · PC1–6: `1,00`

### 2. Gradient Boosting İlk 2 Adım (Slayt 18)
* Gerçek fiyat = `3.000`, `F₀ = 2.200`, `η = 0,1`
* İlk artık: `3.000 − 2.200 = +800`
* 1. Ağaç tahmini `h₁ = +700` → `F₁ = 2.200 + 0,1 × 700 = 2.270` → Yeni artık `+730`
* 2. Ağaç bu `+730`'u tahmin eder, yine `0,1` ile çarpılıp eklenir → adım adım `3.000`'e yaklaşır.

### 3. Hard Voting vs. Soft Voting (Slayt 20 / Final T11c & Soru 59)
* **Örnek A (T11c):** `[0,55, 0,52, 0,10]`, eşik `0,50`
  * **Hard:** `[1, 1, 0]` → 2'ye 1 **EVET (1)**
  * **Soft:** `(0,55 + 0,52 + 0,10) / 3 = 1,17 / 3 = 0,39 < 0,50` → **HAYIR (0)**
* **Örnek B (Soru 59):** `[0,60, 0,30, 0,40]`, eşik `0,50`
  * **Hard:** `[1, 0, 0]` → **HAYIR (0)**
  * **Soft:** `(0,60 + 0,30 + 0,40) / 3 = 1,30 / 3 ≈ 0,433 < 0,50` → **HAYIR (0)**

---

# ❓ SINIFTAN GELEBİLECEK 6 SORU VE KISA CEVAPLAR

1. **"XGBoost ve Gradient Boosting bu kadar güçlüyse neden Lojistik Regresyon veya Karar Ağacı öğreniyoruz?"**
   * *Cevap:* Birincisi, doğrusal/temiz veride Lojistik Regresyon bazen daha iyi veya neredeyse eşit skor verir (Slayt 23). İkincisi, kredi/sağlık gibi düzenlemeye tabi alanlarda açıklanabilirlik zorunludur. Üçüncüsü, karmaşık modelin gerçekten değer kattığını kanıtlamak için basit bir referans (baseline) şarttır.
2. **"Random Forest'ta `n_estimators`'ı 500 yerine 5.000 yaparsak aşırı öğrenme olur mu?"**
   * *Cevap:* Hayır. Ağaçlar birbirinden bağımsız (paralel) olduğu için ortalamanın varyansı sabitlenir, aşırı öğrenme artmaz; yalnızca eğitim ve tahmin süresi uzar. (Gradient Boosting'de ise tam tersi — fazla ağaç aşırı öğrenmeye yol açar!)
3. **"PCA yaptıktan sonra `PC1`'in ne anlama geldiğini nasıl açıklarız?"**
   * *Cevap:* `pca.components_` (bileşen yükleri) tablosuna bakarız. Mutlak ağırlığı yüksek değişkenler (ör. metrekare, oda sayısı, salon alanı) birlikte yüksekse `PC1`'e "Büyüklük Ekseni" diyebiliriz; ama her zaman temiz bir iş ismi çıkmayabilir — PCA'nın doğası budur.
4. **"PCA ile Özellik Seçimi'ni aynı projede birlikte kullanabilir miyiz?"**
   * *Cevap:* Evet — önce açıkça gereksiz/sabit/ID sütunları elenir, ardından kalan çok sayıda korelasyonlu sayısal sütun PCA ile sıkıştırılabilir. Ancak çoğu YBS tablo projesinde (10–20 sütun) iyi bir özellik seçimi PCA'dan daha anlaşılır sonuç verir.
5. **"Modelde drift oluştuğunu nasıl anlarız, ne sıklıkla yeniden eğitmeliyiz?"**
   * *Cevap:* İki şeye bakılır: (1) Yeni gelen `X` verisinin ortalama/dağılımı eğitim verisinden saptı mı? (2) Gerçek etiketler (`y`) geldikçe F1/AUC/MAE belirlediğimiz eşiğin altına düştü mü? E-ticarette haftalık/aylık, kredi riskinde çeyreklik yeniden eğitim yaygındır.
6. **"Finalde kod yazacak mıyız, yoksa kavram/hesaplama mı çıkacak?"**
   * *Cevap:* Final Soru Havuzu'ndaki yapıya dikkat çekin: 50 puan çoktan seçmeli + 50 puan açık uçlu (karışıklık matrisi, metrik/eşik seçimi, elle K-Means, destek-güven-lift, normalleştirme, PCA kümülatif varyans, Bagging/Boosting & Voting hesaplama ve yorumlama). Kod çıktısı yorumu (`confusion_matrix`) gelir, ezbere kütüphane sözdizimi değil mantık ölçülür.
