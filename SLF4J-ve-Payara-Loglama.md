# SLF4J ve Payara Loglama

> **Okuma:** ~3 dk · **İlgili modül:** `inventory/*`, `event-ticketing-service`, `game-catalog-service`

| | |
| --- | --- |
| **Ne işe yarar** | Uygulama kodunu loglama kütüphanesinden bağımsız kılar |
| **Anahtar** | Facade + binding, `slf4j-api`, `slf4j-jdk14` |
| **.NET karşılığı** | `ILogger<T>` soyutlaması ile Serilog/NLog sağlayıcıları |

## Façade Nedir?

[SLF4J](https://github.com/qos-ch/slf4j) — *Simple Logging Façade for Java* — farklı loglama framework'lerini tek bir arayüz arkasına alır. Uygulama kodu yalnızca arayüzü bilir:

```java
private static final Logger logger = LoggerFactory.getLogger(Publisher.class);

logger.info("Event gönderildi [{}]: {}", ROUTING_KEY, jsonMessage);
logger.error("RabbitMQ bağlantısı kurulurken hata oluştu: ", e);
```

`org.slf4j.Logger` ve `org.slf4j.LoggerFactory` dışında hiçbir import yoktur. Arkadaki motor değişse dahi kod değişmez.

## İki Bağımlılık, İki Rol

```xml
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>       <!-- arayüz -->
    <version>2.0.18</version>
</dependency>
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-jdk14</artifactId>     <!-- binding: JUL'a köprü -->
    <version>2.0.18</version>
</dependency>
```

İkinci kütüphane, **SLF4J** çağrılarını `java.util.logging` *(JUL - Java Util Logging)* üzerine yönlendirir. **Payara** tarafı kendi loglama altyapısını **JUL** üzerine kurduğu için, bu seçimle uygulama logları sunucunun kendi log akışına karışır: aynı dosya, aynı biçim, aynı yapılandırma.

Alternatif olarak `slf4j-simple`, `logback-classic`, `slf4j-log4j12` gibi binding türevleri kullanılabilir. Bağımlılığı değiştirmek yeterlidir; kod aynı kalır. Façade'ın tüm amacı budur.

## Parametreli Loglama

```java
logger.info("Event alındı: {}", figure.getName());              // doğru
logger.info("Event alındı: " + figure.getName());               // yanlış
```

İlk kullanımda string birleştirme, log seviyesi gerçekten etkinse yapılır. İkinci kullanımda ise `DEBUG` modu kapalı olsa bile metin birleştirme maliyeti ödenir. Yüksek trafikli uygulamalarda fark ölçülebilir hale gelir.

İstisna loglarken `e` nesnesini **son parametre** olarak vermekte yarar vardır zira SLF4J yığın izini *(stack trace)* otomatik olarak basar:

```java
logger.error("Mesaj işlenirken hata oluştu, DLQ'ya yönlendiriliyor: ", e);
```

## `System.out.println` Meselesi

Bu depoda bilinçli bir tutarsızlık vardır: `cdi-concept` ve `todo-app` gibi erken dönem örneklerinde `System.out.println` kullanılmıştır — amaç kavramı olabildiğince yalın bir şekilde göstermektir. Daha ileri modüller **SLF4J**'ye geçer. Loglama üretim ortamlarının hayat kurtaran, metrik üreten ve ön tedbirler alınmasını sağlayan kritik bir bileşenidir.

System.out.println meselesine dönecek olursak, `arch-guard-lab` bu tercihi bir kurala dönüştürür ve ADR-0004 altında test eder:

```java
GeneralCodingRules.NO_CLASSES_SHOULD_ACCESS_STANDARD_STREAMS
    .as("ADR-0004: Do not use System.out / System.err ")
    .because("Logging via SLF4J is used.");
```

**Gerekçe:** `System.out` çıktısı seviyelendirilemez *(INFO, WARN, ERROR vb.)*, biçimlendirilemez *(pattern ile)*, yönlendirilemez *(örneğin bir dosyaya veya uzak bir log sunucusuna)* ve merkezi bir toplayıcıya aktarılamaz.

## Log Seviyeleri

| **Seviye** | **Ne zaman** |
| --- | --- |
| `ERROR` | İşlem başarısız, müdahale gerekebilir |
| `WARN` | Beklenmedik ama işlem sürdü |
| `INFO` | İş akışının önemli adımları |
| `DEBUG` | Geliştirme sırasında ayrıntı |
| `TRACE` | Çok ayrıntılı izleme |

## Tuzaklar

- **Birden fazla binding.** Classpath'te iki binding varsa SLF4J uyarı basar ve birini rastgele seçer.
- **Binding'i hiç eklememek.** `slf4j-api` tek başına hiçbir yere yazmaz; "no-operation" uyarısı görürsünüz.
- **Logger'ı `static final` yapmamak.** Her örnek için yeni logger üretmek gereksizdir.
- **Hassas veri loglamak.** Parola, token, kişisel veri log dosyasına düşerse orada kalır. Üretimde güvenlik zafiyeti oluşturur.
- **Loglama uğruna istisna yutmak.** `logger.error` çağırıp istisnayı yeniden fırlatmamak, transaction'ın rollback olmamasına yol açabilir.

## İlgili Sayfalar

- [Fluent Bit ve OpenObserve](Fluent-Bit-ve-OpenObserve)
- [ArchUnit ile Mimari Testler](ArchUnit-ile-Mimari-Testler)
- [Application Server ve Payara Micro](Application-Server-ve-Payara-Micro)
