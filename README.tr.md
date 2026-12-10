# NextReport

**NextLife modülü.**

**Dil seçimi:** [English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

![NextReport: Gizliliği gözeterek raporlar](assets/module-cover.webp)

## NextLife’taki görevi

Paylaşımı onaylanmış bulguları, özel ayrıntıları koruyarak raporlar.

### Kapsam ve güvenceler

Yetkili kaynaklar kullanılır; raporun dönemi ve sınırları belirtilir. Yalnızca paylaşımı onaylanan bilgiler, hedef kitleye uygun ayrıntı düzeyinde yayımlanır.

## İlgili modüller

- [NextAgora](https://github.com/human-centered-computing/nextagora/blob/main/README.tr.md) · Fikirlerin planlama öncesinde tartışıldığı, sınandığı ve geliştirildiği açık bir alandır.
- [NextAudit](https://github.com/human-centered-computing/nextaudit/blob/main/README.tr.md) · Kanıtı ve ilgili sürümü bağımsız olarak doğrular; onay kararı vermez.
- [NextResult](https://github.com/human-centered-computing/nextresult/blob/main/README.tr.md) · Geri bildirim ve diğer kanıtlarla insanlara sağlanan faydayı ve olası zararları değerlendirir.

## Mevcut dokümantasyon

> Bu özel depo Framework tanımından başlatılmıştır. Geliştirme, sürüm ve işletim hazırlığı ayrı inceleme gerektirir. Asıl Framework malzemesi ve geçmişi korunur.
>
> [Kaynak tanım](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextReport/README.tr.md) · [Planlama ve analiz](https://github.com/human-centered-computing/nextroadmap/tree/main/NextReport)

> **Yerelleştirme standardı:** İngilizce esas, varsayılan ve yedek dildir; Almanca, Türkçe ve Arapça zorunlu seçilebilir çevirilerdir. Mevcut ek diller korunabilir. Bkz. [HCC politikası](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## Modül ilişkileri

![NextReport: Gizliliği gözeterek raporlar. Onaylı özetler.](assets/module-relationships.tr.svg)

## Depo ve modül bağımlılıkları

- **Bağımsız ürün deposu:** [NextReport](https://github.com/human-centered-computing/nextreport)
- [Framework depo kataloğu](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.tr.md)

**İlgili modüller ve depolar (tasarım bağlantılarıdır; çalışan entegrasyon kanıtı değildir):**

- [NextView](https://github.com/human-centered-computing/nextview) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextView/README.tr.md)
- [NextData](https://github.com/human-centered-computing/nextdata) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.tr.md)
- [NextResult](https://github.com/human-centered-computing/nextresult) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextResult/README.tr.md)
- [NextAudit](https://github.com/human-centered-computing/nextaudit) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.tr.md)

## Amaç

NextReport, NextLife platformunda operasyonel raporlar, analiz çıktıları ve dışa aktarılabilir özetler için planlanan uygulama çalışma alanıdır.

## Tasarım ve kabul ölçütleri (önerilen)

Rapor kaynaklarını, zaman aralıklarını, yetkileri ve belirsizliği tanımlayın. Operasyonel metrikler tek başına insan faydasını kanıtlamaz; etki değerlendirmesini NextResult ile ilişkilendirin.

## Mimari

Uygulamaya özgü ayarlar, arayüzler ve entegrasyonlar burada bulunur. Ortak açık kaynak Core bileşenlerini buraya kopyalamak yerine [merkezî Core kataloğundan](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.tr.md) sürümleri belirlenerek kullanırız.

## Mevcut çalışma

Kişisel NextLife deposunda [mevcut NextReport uygulama klasörü](https://github.com/muratdelen/NextLife/tree/main/apps/NextReport) bulunuyor. Bu bağlantı ileride inceleme ve uyarlama için referanstır; **kaynak kodlar ve yapılandırmalar bu depoya henüz aktarılmadı**. Taşımadan önce bağımlılıklar, lisanslar, gizlilik ve sır niteliğindeki veriler gözden geçirilmelidir.

**Durum:** Yalnızca başlangıç dokümantasyonu; uygulama kodunun aktarımı yapılmadı.
