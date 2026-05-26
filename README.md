# Language Native Embeddings

Language Native Embeddings, hedef dil veya alan için daha token-verimli ve daha başarılı embedding modelleri üretmeyi amaçlayan açık kaynak bir yöntem ve kaynak reposudur.

Bu projenin temel fikri şudur: Bir dil veya domain için önce ölçülebilir bir benchmark oluşturulur, sonra o dilin verisiyle yeni bir BPE tokenizer eğitilir, modelin tokenizer ve embedding katmanı bu dile göre yeniden kurulur, son olarak yeni embedding modeli benchmarklarda makul ve geliştirilebilir bir başarı gösterecek şekilde eğitilir.

Kısa özet: **benchmark oluştur, sistemi tasarla, benchmark'ta iyi bir puan al.**

## Neden Dil veya Alan Özelinde Embedding?

Çok dilli modeller çoğu zaman hedef dilde çalışabilir, ancak tokenizer verimsizliği ve embedding uzayındaki temsil eksikleri nedeniyle bazı dillerde veya alanlarda gereğinden fazla token kullanır ve daha düşük semantik kalite üretir.

Bu repo şu problemlere odaklanır:

- Hedef dil veya domain için daha verimli tokenizer üretmek.
- Sık kullanılan tokenleri doğrudan model tokenizer'ına eklemek.
- Bu tokenleri üretmek için kullanılan gereksiz alt tokenleri güvenli şekilde azaltmak.
- Yeni tokenizer'a uygun embedding layer oluşturmak.
- Orijinal embedding modelinin kalitesini koruyarak hedef dilde daha iyi bir model eğitmek.
- STSb ve MTEB benzeri benchmarklarla ilerlemeyi ölçülebilir hale getirmek.

## Ana Süreç

| Aşama                       | Amaç                                                                               | Çıktı                                                         |
| --------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Benchmark hazırlığı         | Hedef dil veya alan için başarıyı ölçmek.                                          | STSb veri seti, varsa MTEB görevi veya değerlendirme raporu   |
| BPE tokenizer eğitimi       | Hedef korpustan dil/domain-native tokenizer üretmek.                               | `tokenizer.json`, `vocab.json`, `merges.txt`, tokenizer kartı |
| Frekans analizi             | En faydalı ve en sık kullanılan tokenleri belirlemek.                              | Token frekans raporu, seçilen token listesi                   |
| Tokenizer yenileme          | Seçilen tokenleri model tokenizer'ına eklemek ve gereksizleşen tokenleri çıkarmak. | Yenilenmiş tokenizer dosyası                                  |
| Embedding katmanı oluşturma | Yeni tokenizer için embedding layer'ı baştan kurmak.                               | Yeni embedding matrisi ve başlatma raporu                     |
| Embedding hizalama          | Orijinal embedding çıktılarıyla yeni modeli aynı kaliteye yaklaştırmak.            | Öğrenci model, eğitim logları, karşılaştırma metrikleri       |
| Hedef dilde devam eğitimi   | Yeni modelin hedef dilde daha başarılı hale gelmesini sağlamak.                    | Yayınlanabilir embedding modeli                               |
| Nihai değerlendirme         | STSb ve MTEB üzerinde başarıyı ölçmek.                                             | Benchmark sonuçları ve model kartı                            |

## 1. Benchmark Öncelikli Yaklaşım

Bu projede model üretiminden önce ölçüm altyapısı hazırlanır.

Hedef dil veya alan için STSb benzeri bir benchmark yoksa önce bu benchmark hazırlanmalıdır. STSb veri seti, iki cümle arasındaki semantik benzerliği ölçmeye yarayan çift cümle ve skor yapısına sahip olmalıdır.

Önerilen STSb satır yapısı:

```json
{
  "sentence1": "Birinci cümle",
  "sentence2": "İkinci cümle",
  "score": 4.2,
  "language": "tr",
  "domain": "general",
  "split": "train",
  "source": "kaynak veya oluşturma yöntemi",
  "license": "lisans bilgisi"
}
```

STSb için önerilen split yapısı:

- `train`: eğitim veya model hizalama için kullanılabilecek örnekler.
- `validation`: model seçimi ve ayar kontrolü.
- `test`: nihai skor raporu.

Değerlendirme tarafında en az şu bilgiler raporlanmalıdır:

- Pearson korelasyonu
- Spearman korelasyonu
- Kullanılan embedding modeli
- Kullanılan pooling yöntemi
- Token başına verimlilik karşılaştırması

Hedef dil veya alan için MTEB görevi yoksa son aşamada MTEB uyumlu görevler hazırlanabilir. Eğer STSb veya MTEB zaten varsa hedef, bu benchmarklarda makul ve tekrar üretilebilir bir başarı göstermektir.

## 2. Veri Hazırlığı

Tokenizer ve embedding eğitimi için kullanılacak korpus, hedef dilin veya alanın gerçek kullanımını temsil etmelidir.

Korpus kartında şu bilgiler bulunmalıdır:

- Dil veya domain
- Veri kaynağı
- Lisans durumu
- Temizleme adımları
- Yaklaşık doküman ve token sayısı
- Kişisel veya hassas veri kontrolü
- Kullanılmaması gereken veri türleri

Temel kalite beklentileri:

- Lisans belirsizliği olan veri kullanılmamalıdır.
- Kopya ve çok düşük kaliteli metinler temizlenmelidir.
- Hedef dili temsil etmeyen aşırı gürültülü örnekler çıkarılmalıdır.
- Benchmark test verisi eğitim korpusuna sızmamalıdır.

## 3. BPE Tokenizer Eğitimi

İlk teknik hedef, hedef dil veya domain korpusu üzerinde yeni bir BPE tokenizer eğitmektir.

Raporlanması gereken tokenizer bilgileri:

- Tokenizer algoritması: `BPE`
- Eğitim korpusu
- Vocab boyutu
- Min frequency
- Normalization ayarları
- Pre-tokenization ayarları
- Special token listesi
- Üretilen dosyalar

Beklenen dosyalar:

```text
tokenizer.json
vocab.json
merges.txt
tokenizer_config.json
special_tokens_map.json
```

Special tokenlar korunmalıdır. Modelin kontrol tokenları, padding tokenı, unknown tokenı, BOS/EOS tokenları ve chat/template tokenları silinmemelidir.

## 4. Frekans Analizi ve Token Seçimi

BPE tokenizer eğitildikten sonra hedef korpus üzerinde frekans analizi yapılır. Amaç, en çok kullanılan ve modelin token verimliliğini belirgin şekilde artıracak tokenleri seçmektir.

Frekans raporunda şu alanlar önerilir:

```json
{
  "token": "örnek_token",
  "count": 125000,
  "document_frequency": 8421,
  "average_chars": 7.4,
  "old_token_count": 3,
  "new_token_count": 1,
  "estimated_saving": 2
}
```

Token seçerken yalnızca ham frekans değil, token tasarrufu ve semantik fayda da dikkate alınmalıdır.

Öncelikli token adayları:

- Hedef dilde çok sık kullanılan kelime parçaları
- Ekler veya morfolojik yapılar
- Domain terimleri
- Çok tokena bölünen ama sık geçen ifadeler
- Anlam taşıyan ve embedding kalitesini iyileştirebilecek tokenler

## 5. Tokenizer Yenileme

Seçilen tokenler, modelin tokenizer dosyasına yerleştirilir. Bu tokenleri oluşturmak için kullanılan ve artık gereksizleşen alt tokenler güvenli şekilde çıkarılabilir.

Bu aşamada dikkat edilmesi gerekenler:

- Special tokenlar asla silinmemelidir.
- Token ID çakışması olmamalıdır.
- Silinen tokenlerin modelin başka kritik dillerinde veya görevlerinde gerekli olup olmadığı kontrol edilmelidir.
- Tokenizer önce küçük bir örnek metin setinde denenmelidir.
- Eski ve yeni tokenizer için token sayısı karşılaştırması yapılmalıdır.

Raporlanması gereken metrikler:

- Ortalama token/sentence değişimi
- Ortalama token/character değişimi
- Hedef dilde token tasarrufu
- Silinen token sayısı
- Eklenen token sayısı
- Korunan special token sayısı

## 6. Embedding Layer Yeniden Oluşturma

Yeni tokenizer, yeni bir embedding matrisi gerektirir. Bu aşamada modelin embedding layer kısmı yeniden oluşturulur.

Önerilen başlangıç stratejisi:

- Korunan eski tokenler için orijinal embedding vektörleri kopyalanır.
- Yeni tokenler için, eski tokenizer ile elde edilen alt token embeddinglerinin ortalaması veya ağırlıklı ortalaması kullanılabilir.
- Domain terimleri için kompozisyon tabanlı başlatma raporlanır.
- Rastgele başlatılan tokenler ayrıca listelenir.

Beklenen çıktı:

```json
{
  "base_model": "orijinal embedding modeli",
  "old_vocab_size": 32000,
  "new_vocab_size": 32000,
  "embedding_dim": 768,
  "copied_tokens": 24000,
  "new_initialized_tokens": 7000,
  "random_initialized_tokens": 1000
}
```

## 7. Orijinal Embedding ile Hizalama

Yeni embedding modeli, önce orijinal embedding modelinin çıktısını yakalayacak şekilde eğitilir. Bunun için hedef dildeki metinler orijinal modelle vektörize edilir ve yeni model bu metin-vektör çiftleri üzerinde eğitilir.

Amaç, yeni tokenizer ve embedding layer değişikliğinden sonra modelin kalitesinin en az orijinal model seviyesine gelmesidir.

Önerilen eğitim hedefleri:

- Cosine similarity kaybı
- MSE veya L2 kaybı
- Contrastive loss
- Distillation tabanlı öğretmen-öğrenci eğitimi

Raporlanması gereken karşılaştırmalar:

- Orijinal model STSb skoru
- Yeni model ilk STSb skoru
- Hizalama sonrası STSb skoru
- Token verimliliği değişimi
- Ortalama embedding benzerliği

## 8. Hedef Dilde Devam Eğitimi

Yeni model orijinal kaliteye yaklaştıktan sonra hedef dil veya domain verisiyle eğitilmeye devam edilir. Bu aşamada hedef, yalnızca eski modeli taklit etmek değil, hedef dilde daha başarılı ve daha token-verimli bir embedding modeli üretmektir.

Kullanılabilecek eğitim verileri:

- Cümle benzerliği çiftleri
- Query-document çiftleri
- Pozitif/negatif retrieval örnekleri
- Paraphrase çiftleri
- Domain özel eşleşme verileri
- Sentetik ama kalite kontrolünden geçmiş örnekler

## 9. MTEB ve Nihai Değerlendirme

STSb temel başarıyı ölçmek için ilk adımdır. Projenin ileri aşamasında hedef dil veya domain için MTEB uyumlu görevler hazırlanmalıdır.

MTEB için aday görev türleri:

- Semantic textual similarity
- Retrieval
- Classification
- Clustering
- Reranking
- Pair classification

Nihai model kartında şu sonuçlar yer almalıdır:

- STSb skoru
- MTEB veya MTEB benzeri görev skorları
- Token verimliliği karşılaştırması
- Eğitim verisi özeti
- Base model bilgisi
- Kullanım örneği
- Sınırlamalar
- Lisans

## Standart Katkı Formatı

Katkıcıların her dil veya domain için şu bilgileri sağlaması beklenir:

```yaml
language: tr
domain: general
base_model: sentence-transformers/example-base-model
tokenizer_algorithm: BPE
vocab_size: 32000
embedding_dim: 768
training_corpus: corpus açıklaması
benchmark: STSb veya MTEB görevi
license: CC BY 4.0
published_artifacts:
  tokenizer: https://huggingface.co/...
  embedding_model: https://huggingface.co/...
  benchmark_dataset: https://huggingface.co/datasets/...
```

Önerilen katkı klasörü yapısı:

```text
contributions/
  tr-general-example/
    README.md
    corpus_card.md
    tokenizer_report.md
    frequency_report.md
    embedding_report.md
    evaluation.md
    notebooks/
```

Büyük veri, checkpoint ve model ağırlıkları GitHub'a eklenmemelidir. Bunlar Hugging Face gibi uygun platformlarda yayınlanmalı ve repo içinde linklenmelidir.

## Katkı Süreci

1. Hedef dil veya alan için issue açın ya da mevcut issue'ya yazın.
2. Önce benchmark durumunu belirtin: STSb/MTEB var mı, yoksa hazırlanacak mı?
3. Veri kaynaklarını ve lisans uygunluğunu açıklayın.
4. BPE tokenizer eğitim sürecini dokümante edin.
5. Frekans analizini ve seçilen tokenleri raporlayın.
6. Tokenizer yenileme stratejisini açıklayın.
7. Embedding layer yeniden oluşturma yöntemini raporlayın.
8. Orijinal model ve yeni model benchmark sonuçlarını karşılaştırın.
9. Tokenizer, model, benchmark veya notebook çıktılarını kendi Hugging Face profilinizden yayınlayın.
10. README'ye kısa açıklama ve link ekleyen pull request gönderin.

## Kalite Kontrol Listesi

Pull request göndermeden önce şu kontroller yapılmalıdır:

- Benchmark veya değerlendirme yöntemi açık mı?
- Veri kaynağı ve lisans durumu belirtilmiş mi?
- Tokenizer eğitimi tekrar üretilebilir mi?
- Special tokenlar korunmuş mu?
- Eklenen ve çıkarılan tokenler raporlanmış mı?
- Yeni tokenizer token verimliliğini artırıyor mu?
- Embedding layer başlatma yöntemi açıklanmış mı?
- Orijinal model ile yeni model karşılaştırılmış mı?
- STSb veya MTEB skoru raporlanmış mı?
- Model kartında kullanım örneği ve sınırlamalar var mı?

## Notebook ve Script Referansları

Bu repo büyüdükçe aşağıdaki örnekler eklenecektir:

- STSb veri seti hazırlama notebooku
- BPE tokenizer eğitim scripti
- Token frekans analizi scripti
- Tokenizer yenileme aracı
- Embedding layer yeniden oluşturma notebooku
- Öğretmen-öğrenci embedding hizalama eğitimi
- STSb değerlendirme scripti
- MTEB uyumlu görev hazırlama örnekleri

## Lisans

Bu repo için varsayılan lisans [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (`CC BY 4.0`) olarak belirlenmiştir.

Katkıcılar, yayınladıkları tokenizer, benchmark veri seti ve embedding modellerinin lisansını model veya dataset kartında açıkça belirtmelidir. Lisansı belirsiz veri veya model çıktıları ana listeye alınmaz.
