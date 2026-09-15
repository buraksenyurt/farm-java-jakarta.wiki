# EntityManager, PersistenceContext ve JPQL

> **Okuma:** ~5 dk · **İlgili modül:** `todo-app`, `game-catalog-service`, `event-ticketing-service`

| | |
| --- | --- |
| **Ne işe yarar** | Nesnelerle veritabanı arasındaki tüm iletişimi yürütür |
| **Anahtar** | `@PersistenceContext`, `EntityManager`, JPQL |
| **.NET karşılığı** | `DbContext` + `DbSet` |

## EntityManager Nedir?

JPA'nın çalışan kalbi olan `EntityManager` nesneleri kalıcı hale getirir, sorgular, günceller ve siler. `DbContext` ile doğrudan karşılaştırılabilir — ancak `DbSet<T>` gibi tip başına bir özellik yoktur; tüm işlemler tek nesne üzerinden, tip parametresiyle yapılır.

```java
@ApplicationScoped
public class JpaGameRepository implements GameRepository {

    @PersistenceContext(unitName = "gameCatalogPU")
    private EntityManager entityManager;
}
```

`@PersistenceContext`, `@Inject` anotasyonu gibi davranmaz; CDI değil, **container** enjekte eder ve enjekte edilen şey thread'e duyarlı bir proxy'dir. `unitName`, `persistence.xml` içindeki persistence unit adına karşılık gelir. Eğer tek bir unit varsa yazılmayabilir — `todo-app` uygulamasında böyle yapılmaktadır.

## Temel İşlemler

| **Metot** | **Ne yapar** | **Muhtemel Entity Framework karşılığı** |
| --- | --- | --- |
| `persist(e)` | Yeni nesneyi yönetime alır | `Add` |
| `find(Type.class, id)` | Birincil anahtarla getirir | `Find` |
| `merge(e)` | Ayrık *(detached)* nesneyi yönetime geri alır | `Update` / `Attach` |
| `remove(e)` | Siler | `Remove` |
| `createQuery(...)` | JPQL *(Java Persistence Query Language)* sorgusu oluşturur | LINQ *(Language Integrated Query)* |

```java
public Todo createTodo(Todo todo) {
    entityManager.persist(todo);
    return todo;
}

public Todo findTodoById(Long id) {
    return entityManager.find(Todo.class, id);
}
```

## JPQL — Tablo Değil, Entity Sorgulamak

```java
entityManager
    .createQuery("SELECT g FROM Game g WHERE g.genre = :genre", Game.class)
    .setParameter("genre", genre)
    .getResultList();
```

Burada adı geçen `Game`, veritabanındaki tablonun adı **değildir**. Fiziksel tablo adı `games`'tir ve `@Table(name = "games")` ile bildirilmiştir. JPQL, entity sınıfı ve alanları üzerinden yazılan, veritabanı sağlayıcısından *(database provider)* bağımsız bir sorgulama dilidir. SQL diline çeviriyi JPA sağlayıcısı yapar.

Aynı JPQL sorgusu PostgreSQL, MySQL ve H2 üzerinde de çalışır. Buradaki örneklerde üçü birden kullanılıyor.

| | JPQL | SQL |
| --- | --- | --- |
| **Ne sorgular** | Entity ve alan adları | Tablo ve sütun adları |
| **Taşınabilirlik** | Veritabanından bağımsız | Lehçeye bağlı |
| **Doğrulama** | Deploy/çalışma zamanı | Çalışma zamanı |

## İsimlendirilmiş Parametreler

```java
.setParameter("genre", genre)      // doğru
```

Sorgu metnini string birleştirmeyle kurmak **SQL injection** saldırılarına davetiye çıkartır. İsimli parametreler hem güvenli hem de sorgu planı *(execution plan)* önbelleği açısından verimlidir.

## Kalıtılan Bir Tuzak: `getSingleResult()`

Sonuç yoksa `NoResultException`, birden fazlaysa `NonUniqueResultException` fırlatır — `null` dönmez. Bu nedenle repoda kullanılan repository'ler `find` ve `getResultList` metotlarını tercih eder ve dönüş değerlerini `Optional` ile sarmalar:

```java
public Optional<Game> findById(Long id) {
    return Optional.ofNullable(entityManager.find(Game.class, id));
}
```

## Tuzaklar

- **`@PersistenceContext` yerine `@Inject` kullanmak.** `EntityManager` bir CDI bean'i değildir; enjeksiyon başarısız olur.
- **`unitName` yanlış yazmak.** Deploy anında persistence unit bulunamaz hatası alırsınız.
- **Transaction dışında yazma işlemi.** `persist` çağrısı bir transaction bağlamı gerektirir; yoksa `TransactionRequiredException` istisnası oluşturur. Bkz. [JTA, @Transactional ve Propagation](JTA-Transactional-ve-Propagation).
- **`EntityManager`'ı alanda saklayıp paylaşmak.** Enjekte edilen proxy zaten thread'e duyarlıdır; elle örnek üretip saklamak veri yarışı sendromuna *(data races)* neden olur.
- **N+1 sorgu problemi.** Koleksiyon ilişkileri tembel yüklenir *(lazy loading)*; döngü içinde erişim her elemanda ayrı sorgu üretir. Burada çözüm `JOIN FETCH` kullanımı olabilir.

## İlgili Sayfalar

- [Entity Yaşam Döngüsü ve Dirty Checking](Entity-Yasam-Dongusu-ve-Dirty-Checking)
- [Veri Kaynağı Tanımlama](Veri-Kaynagi-Tanimlama)
- [JTA, @Transactional ve Propagation](JTA-Transactional-ve-Propagation)
