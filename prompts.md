Hasan Arda prompts:
"We have a project. Can you recommend us some datasets with links?"
"We made a distribution. Can you tell whats my task step by step?"
"What is the first step?"
"Next step?"
"How do I extract `census-income.data`, `census-income.test`, and `census-income.names` from the archive?
Response: Run this in a new cell:
!mkdir -p data/raw
!tar -xzf census.tar.gz -C data/raw
!ls data/raw"
"age						AAGE
| class of worker				ACLSWKR
| industry code					ADTIND
| occupation code				ADTOCC
| adjusted gross income				AGI
| education					AHGA
| wage per hour					AHRSPAY
| enrolled in edu inst last wk			AHSCOL
| marital status				AMARITL
| major industry code				AMJIND
| major occupation code				AMJOCC
| mace						ARACE
| hispanic Origin				AREORGN
| sex						ASEX
| member of a labor union			AUNMEM
| reason for unemployment			AUNTYPE
| full or part time employment stat		AWKSTAT
| capital gains					CAPGAIN
| capital losses				CAPLOSS
| divdends from stocks				DIVVAL
| federal income tax liability			FEDTAX
| tax filer status				FILESTAT
| region of previous residence			GRINREG
| state of previous residence			GRINST
| detailed household and family stat		HHDFMX
| detailed household summary in household	HHDREL
| instance weight				MARSUPWT
| migration code-change in msa			MIGMTR1
| migration code-change in reg			MIGMTR3
| migration code-move within reg		MIGMTR4
| live in this house 1 year ago			MIGSAME
| migration prev res in sunbelt			MIGSUN
| num persons worked for employer		NOEMP
| family members under 18			PARENT
| total person earnings				PEARNVAL
| country of birth father			PEFNTVTY
| country of birth mother			PEMNTVTY
| country of birth self				PENATVTY
| citizenship					PRCITSHP
| total person income				PTOTVAL
| own business or self employed			SEOTR
| taxable income amount				TAXINC
| fill inc questionnaire for veteran's admin	VETQVA
| veterans benefits				VETYN
| weeks worked in year	


these are the columns can you make this in col = ["age", ...] format for me?"
...


Sevde Kayıt 1: Aşama 0 ve Task 1 (Veri Okuma ve Profilleme)
* **Prompt:** Proje planı PDF'ini ve UCI Census Income (KDD) veri seti linkini paylaşarak Kişi A sorumlulukları için en kısa sürede uygulanabilir kodları ve veri profilleme adımlarını istedim.
* **AI'ın Verdiği:** UCI sunucusundan veri setini indiren, `.names` dosyasından 41 sütun başlığını ayrıştıran, `data/raw/` altına kaydeden ve tekrar eden satırlar ile `?` / `Not in universe` değerlerini raporlayan Python kodu.
* **Neyi Değiştirdin:** Klasör yollarını Google Colab çalışma dizinine (`data/raw/`) göre uyarladım.
* **Nasıl Doğruladın:** Kodu Google Colab'da baştan sona çalıştırdım; train setinde 199.523 satır ve 41 sütun, test setinde 99.762 satır ve 41 sütun okunduğunu ve sütun isimlerinin veri tipleriyle uyuştuğunu çıktılardan teyit ettim.
Kayıt 2: Task 3 (Modelleme ve Dengesiz Sınıf Değerlendirmesi)
* **Prompt:** Veri sızıntısını önleyecek şekilde Pipeline ve ColumnTransformer kullanan, DummyClassifier (baseline) ile RandomForestClassifier modellerini F1, Recall ve PR-AUC metrikleriyle kıyaslayan kod istedim.
* **AI'ın Verdiği:** StandardScaler ve OneHotEncoder içeren scikit-learn Pipeline yapısı, class_weight='balanced' parametreli Random Forest ve metrik karşılaştırma tablosu kodu.
* **Neyi Değiştirdin:** Kişi B henüz `data/curated/` dosyasını oluşturmadığı için arşiv dosyalarını otomatik bulup açan, tekrar eden satırları temizleyen ve `instance weight` sütununu çıkaran ön adımı notebook başına entegre ettim.
* **Nasıl Doğruladın:** Colab'da çalıştırarak train (%6,2) ve test yüksek gelir oranlarının korunduğunu, Dummy modelin F1=0.00 verirken Random Forest modelinin F1=0.4166 skoruna ulaştığını doğruladım.
Kayıt 3: Task 5a (Adalet Analizi ve k-Anonimlik Genelleştirmesi)
* **Prompt:** Cinsiyet ve ırk grupları bazında model adaletini (Recall/F1) ölçen ve yaş, cinsiyet, ırk, doğum ülkesi sütunlarıyla k-anonimlik kontrolü yapıp k=1 durumunda genelleştirme uygulayan kod istedim.
* **AI'ın Verdiği:** Alt grup kırılımında metrik hesaplama döngüsü, quasi-identifier gruplama ile k=1 tespiti ve yaş aralıkları (binning) sonrası yeniden model eğitimi kodu.
* **Neyi Değiştirdin:** Yaş aralıklarını [0-18, 19-30, 31-45, 46-60, 60+] olarak belirleyip hem tekil kişi sayısındaki düşüşü hem de model F1 skorundaki değişimi aynı çıktıda raporladım.
* **Nasıl Doğruladın:** Orijinal veride 2.423 olan k=1 sayısının genelleştirme sonrası 228'e düştüğünü ve modelin F1 skorunun 0.4166 olarak sabit kaldığını çıktı tablosundan teyit ettim.
