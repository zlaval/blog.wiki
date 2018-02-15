A Spring Retry segítségével deklaratívan újrafuttathatjuk azon metódusokat, melyek hibára futottak. 
Hasznos lehet például adatbázis vagy hálózati hiba esetén. Megadhatjuk mekkora késleltetéssel fusson újra a funkció, 
mely hiba esetén, valamint hányszor próbálkozzon. Amennyiben minden próbálkozás sikertelen, 
alternatív metódus hívására is lehetőségünk van. 

A Retry egy AOP _around adviceba_ burkolja a metódus hívást, 
mely egy _while_ ciklusban futtatja a metódust a megfelelő hibakezeléssel. 

Vegyük fel a függőséget a _build.gradle_ fájlba. 
    
```groovy
compile group: 'org.springframework.retry', name: 'spring-retry', version: '1.2.1.RELEASE'
```  
    

Majd engedélyezzük a funkcionalitást az _@EnableRetry_ annotáció segítségével. 
    
```java    
@SpringBootApplication
@EnableRetry
public class RetryApplication {
 [...]
}
```    

Létrehozunk egy interfészt, melyen a _save()_ metódus a _@Retryable_ annotációnak köszönhetően _RuntimeException_ 
kivétel esetén maximum négyszer újrafut, 500 milliszekundumos késleltetéssel.
Amennyiben nem paraméterezzük az annotációt, három újrapróbálkozás történik, egy másodperces késleltetéssel.
  
A _@Recover_ annotáció jelzi, ha a _save()_ metódus a maximális próbálkozásszám elérése esetén is hibára fut,
az annotált metódus fusson le mint alternatíva. A _recover()_ metódus visszatérésének és paraméter listájának meg kell egyezni 
a _@Retryable_ annotációval jelölt metódussal. Opcionálisan első paraméterként a hiba is átadható. 
    
```java    
public interface RetryService {

    @Retryable(maxAttempts = 4, value = RuntimeException.class, backoff = @Backoff(delay = 500))
    void save();

    @Recover
    void recover(RuntimeException e);

    void read();

}
```     

Az _save()_ futásakor az első két próbálkozásnál hibát dobunk, ezután lefut a metódus. 
Ez esetben a _recover()_ metódus nem hajtódik végre. Amennyiben négynél több újrapróbálkozás is hibára fut 
(írjuk át ötre a feltételt), a _recover()_ metódus hívódik. 
    
```java    
@Transactional
@Service
public class RetryServiceImpl implements RetryService {

    @Autowired
    private PersonRepository repository;

    private AtomicInteger counter = new AtomicInteger(0);

    @Override
    public void save() {
        Person person = new Person();
        person.setName("name_1_round" + counter.get());
        repository.save(person);

        if (counter.getAndIncrement() < 2) { // if > 4, recover will be called
            throw new RuntimeException("OOps");
        }

        Person anotherPerson = new Person();
        anotherPerson.setName("name_2_round" + (counter.get() - 1));
        repository.save(anotherPerson);
    }

    @Override
    public void recover(RuntimeException e) {
        Person person = new Person();
        person.setName("recover person");
        repository.save(person);
    }

    @Override
    public void read() {
        repository.findAll().forEach(System.out::println);
    }
```     

A futás kimenete a következő: 

```text
Person(name=name_1_round2)
Person(name=name_2_round2)
```

A _save()_ metódus tranzakcióban fut. Ahogy elvárjuk, és a _logból_ is látható, hiba esetén a tranzakció _rollbackel_ , 
majd minden újabb próbálkozásnál új tranzakció indul. A harmadik próbálkozásnál nem dobunk hibát, 
így ekkor a tranzakció sikeresen, _committal_ zárul.
 
```text
DEBUG - Retry Demo - main - Opened new EntityManager for JPA transaction
DEBUG - Retry Demo - main - begin
DEBUG - Retry Demo - main - Exposing JPA transaction as JDBC transaction
[...]
Throw an error
DEBUG - Retry Demo - main - Initiating transaction rollback
DEBUG - Retry Demo - main - Rolling back JPA transaction on EntityManager
DEBUG - Retry Demo - main - rolling back
DEBUG - Retry Demo - main - Closing JPA EntityManager after transaction
DEBUG - Retry Demo - main - Closing JPA EntityManager
[...]
DEBUG - Retry Demo - main - Checking for rethrow: count=1
DEBUG - Retry Demo - main - Retry: count=1
DEBUG - Retry Demo - main - Creating new transaction
DEBUG - Retry Demo - main - Opened new EntityManager for JPA transaction
DEBUG - Retry Demo - main - begin
DEBUG - Retry Demo - main - Exposing JPA transaction as JDBC transaction
[...]
DEBUG - Retry Demo - main - Initiating transaction commit
DEBUG - Retry Demo - main - Committing JPA transaction on EntityManager
DEBUG - Retry Demo - main - committing
``` 
 
A példa forráskódja megtalálható [GitHubon](https://github.com/zlaval/retry-demo). 
 
[Hivatalos dokumentáció](https://github.com/spring-projects/spring-retry)
