# Entity Yaşam Döngüsü ve Dirty Checking

> **Okuma:** ~4 dk · **İlgili modül:** `event-ticketing-service`, `todo-app`

| | |
| --- | --- |
| **Ne işe yarar** | `merge` çağırmadan `UPDATE` üretilmesinin açıklaması |
| **Anahtar** | managed / detached durumları, `@PrePersist` |
| **.NET karşılığı** | EF Core change tracking |

## Dört Durum

| **Durum** | **Anlamı** | **Nasıl girilir** |
| --- | --- | --- |
| **New / Transient** | Yeni oluşturulmuş anlamındadır, veritabanıyla ilgisi yoktur | `new Booking()` |
| **Managed** | Persistence context tarafından izleniyor | `persist()` ya da `find()` |
| **Detached** | Bir zamanlar yönetiliyordu, artık yönetilmiyor | Transaction/context kapanınca |
| **Removed** | Silinmek üzere işaretlenmiş | `remove()` |

Bu kartın tamamı, **managed** ile **detached** arasındaki farkın pratik sonucundan ibarettir.

## Sihir: Dirty Checking

`TicketBookingService` içindeki akışa dikkatle bakın:

```java
Event event = eventRepository.findById(eventId);     // managed
eventRepository.reserveSeats(event, seatCount);      // yalnızca setter çağrılıyor
```

`reserveSeats` metodu aşağıdaki gibidir:

```java
public void reserveSeats(Event event, int seatCount) {
    if (event.getSeatsSold() + seatCount > event.getTotalSeats()) {
        throw new InsufficientCapacityException(event.getId(), seatCount);
    }
    event.setSeatsSold(event.getSeatsSold() + seatCount);
}
```

Hiçbir yerde `merge`, `update` ya da `save` çağrısı yoktur. Yine de veritabanına bir `UPDATE` sorgusu ulaşır.

Bunun nedeni, `find` ile getirilen nesnenin **managed** durumda olmasıdır. Persistence context nesnenin ilk halinin bir kopyasını tutar ve commit anında ikisini karşılaştırır. Fark bulursa gerekli SQL'i kendisi üretir. Buna **dirty checking** denir.

Aynı davranışı `JpaCustomerRepository.chargeWallet` metodunda görebilirsiniz.

## Peki Neden Bazı Yerlerde `merge` Var?

```java
public Optional<Game> update(Long id, Game game) {
    Game existing = entityManager.find(Game.class, id);
    if (existing == null) return Optional.empty();
    game.setId(id);
    return Optional.of(entityManager.merge(game));
}
```

Burada `game`, HTTP gövdesinden gelen ve JSON'dan üretilmiş bir nesnedir — persistence context onu hiç görmemiştir, yani **detached** halindedir. `merge`, bu nesnenin durumunu yönetilen bir kopyaya aktarır.

Kural basitçe şudur:

- Nesne bir transaction içinde `find` ile geldiyse → setter yeter
- Nesne dışarıdan geldiyse → `merge` gerekir

`merge` metodunun **verdiğiniz nesneyi değil, yeni bir yönetilen kopyayı** döndürdüğüne dikkat edin. Sonraki işlemlerde dönen nesneyi kullanmak gerekir.

## Transaction Sınırının Dışı

**Transaction** tamamlanınca **persistence context** kapanır ve tüm nesneler **detached** durumuna geçer. **Detached** bir nesne üzerinde yaptığınız değişiklikler **hiçbir yere yazılmaz** ve hata da almazsınız.

## Yaşam Döngüsü Kancaları

```java
@Entity
public class Todo {

    private LocalDate dateCreated;

    @PrePersist
    private void init() {
        setDateCreated(LocalDate.now());
    }
}
```

Oluşturulma tarihinin business içerisinde ayarlaması gerekmez. JPA *(Java Persistence API)* `persist` öncesinde bu metodu çağırır.

| **Kanca Anotasyonu** *(Hook Annotation)*** | **Ne zaman** |
| --- | --- |
| `@PrePersist` / `@PostPersist` | `INSERT` öncesi / sonrası |
| `@PreUpdate` / `@PostUpdate` | `UPDATE` öncesi / sonrası |
| `@PreRemove` / `@PostRemove` | `DELETE` öncesi / sonrası |
| `@PostLoad` | Veritabanından okunduktan sonra |

## Tuzaklar

- **Detached nesnede setter çağırıp kaydedildiğini sanmak.** Sessiz veri kaybına neden olur.
- **`merge` sonrası eski referansı kullanmaya devam etmek.** Yönetilen olan, dönen nesnedir.
- **Yaşam döngüsü kancasında başka entity'lere dokunmak.** Davranış öngörülemez. *(kancalar basit kalmalıdır)*
- **Dirty checking maliyetini unutmak.** Yönetilen nesne sayısının fazla olması, commit anında bir karşılaştırma maliyeti oluşturur. Toplu işlemlerde `clear()` ya da toplu sorgular *(batch queries)* düşünülmelidir.
- **Enum'larda `EnumType.ORDINAL`.** `Game` sınıfında bilinçli olarak `STRING` kullanılmıştır; sıralı değerler enum'a yeni bir eleman eklendiğinde eski kayıtların sessizce yanlış türe işaret etmesine neden olur.

## İlgili Sayfalar

- [EntityManager, PersistenceContext ve JPQL](EntityManager-PersistenceContext-ve-JPQL)
- [JTA, @Transactional ve Propagation](JTA-Transactional-ve-Propagation)
