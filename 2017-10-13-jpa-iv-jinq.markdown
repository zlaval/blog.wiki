Jinq segítségével típusbiztos adatbázis lekérdezéseket írhatunk Java nyelven. 
Az adatbázist Java gyűjtemény streamként reprezentálja, melyen a megszokott műveleteket hajthatjuk végre 
(szűrés, csoportosítás stb). A Jinq az utasításokból SQL lekérdezést generál, melyet végrehajtva a kívánt adatokhoz juthatunk.

_Az alábbi táblázatok a hivatalos dokumentációból lettek átemelve.
_ A Jinq adott Java típusokon a következő műveleteket képes értelmezni és lefordítani:  

Java típus | Támogatott műveletek  
---|---  
String | equals(), compareTo()  
BigDecimal, BigInteger, Integer, int, Double, double, Long, long | ==, =, !=, +, -, *, /  
Float, float | ==, =, !=, +, -, *, /  
Boolean, boolean | !, &&, ||, ==  
byte[] | 
java.util.Date, java.sql.Date, java.sql.Time, java.sql.Timestamp, java.util.Calendar | equals(), before(), after()  
enums | ==, !=  
entities | ==, !=  
java.util.Collection | contains(), JPQL.isIn()  
AttributeConverter típusok | equals(), ==, !=  


Java típus | Támogatott műveletek  
---|---  
Instant | isBefore(), isAfter()  
LocalDate | isBefore(), isAfter(), isEqual()  
LocalTime | isBefore(), isAfter()  
LocalDateTime | isBefore(), isAfter(), isEqual()  
OffsetTime | isBefore(), isAfter(), isEqual()  
OffsetDateTime | isBefore(), isAfter(), isEqual()  
ZonedDateTime | isBefore(), isAfter(), isEqual()  

A következő metódusok az alábbi JPQL utasítássá fordulnak:  

Java |  | Fordított utasítás  
---|---|---  
Math.abs() BigDecimal.abs() BigInteger.abs()  | ABS()  
Math.sqrt()  | SQRT()  
int % | MOD()  
String.toUpperCase() String.toLowerCase()  | UPPER() / LOWER()  
String.trim()  | TRIM()  
String.substring(start,end) | SUBSTRING()  
String.length() | LENGTH()  
String.indexOf() | LOCATE()  
String.contains() | LOCATE() > 0  
String.startsWith() | LOCATE() = 1  
String + | CONCAT()  
JPQL.like()  | LIKE  

A továbbiakban néhány példa segítségével megnézzük a könyvtár működését. 
Ehhez az előző részekben megismert adatbázis struktúrát és entitásokat használjuk. 
Szükségünk lesz a Jinq függőségre a _build.gradle_ fájlban. 
    
```groovy
compile group: 'org.jinq', name: 'jinq-jpa', version: '1.8.22'
```    

Majd létre kell hoznunk egy _stream providert_ , mely a továbbiakban az entitás típusokhoz biztosítja a megfelelő stream objektumot. 
Egy _Singleton Bean_ -t hozunk létre, mely inicializálja és tárolja a _JinqJPAStreamProvider_ objektumot, a _repository-_ k 
ezen a példányon osztoznak. 
    
```java    
@Component
public class JinqSource {

    private JinqJPAStreamProvider streamProvider;

    @PersistenceUnit
    private EntityManagerFactory entityManagerFactory;

    @PersistenceContext
    private EntityManager entityManager;

    @PostConstruct
    private void init() {
        streamProvider = new JinqJPAStreamProvider(entityManagerFactory);
    }

    public <E> JPAJinqStream<E> stream(Class<E> entity) {
        return streamProvider.streamAll(entityManager, entity);
    }

}
```   

Ezután a saját repository implemenációkba injektálva használható. 
A lekérdezés előtt a stream providertől kell kérni egy új streamet az adott típusú entitáshoz. 
    
```java     
@Autowired
private JinqSource source;

(....)
private JinqStream<Programmer> stream() {
    return source.stream(Programmer.class);
}
```  

Majd a streamen keresztül különböző műveletek megadásával lekérdezhetjük az adatokat. 
A legegyszerűbb művelet a _toList_ mely visszatér a teljes tábla tartalmával, amit egy listába pakol. 
    
```java     
public List<Programmer> findAllWithJinq() {
    return stream().toList();
}
```   

```sql
SELECT * FROM PROGRAMMER 
``` 

Szűrésre a stream _where_ metódusát használjuk, mely egy _boolean_ visszatérésű funkciót vár paraméterként, 
melynek bemeneti paramétere a gyűjteményben tárolt típus (jelen esetben Programmer). 
    
```java     
public List<Programmer> findAllSenior() {
    return stream().where(p -> p.getSenior().equals(true)).toList();
}
```    

```sql
SELECT * FROM PROGRAMMER WHERE SENIOR = 'Y' 
``` 

Ha az osztály egy mezőjét szeretnénk csak legyűjteni, a _select_ utasítással megtehetjük. Paraméterként a kívánt mezőt adjuk át. 
    
```java    
public String findNameByIdNumber(String idNumber) {
    return stream()
            .where(p -> p.getIdNumber().equals(idNumber))
            .select(Programmer::getName)
            .getOnlyValue();
}
```   

```sql
SELECT NAME FROM PROGRAMMER WHERE ID_NUMBER = ? 
``` 

A _getOnlyValue_ kiveszi a streamben lévő egyetlen értéket. Amennyiben nem pontosan egy érték az eredmény, a metódus hívása hibát dob. 
Mivel az _idNumber_ szigorúan egyedi, így minden valós értékre egy eredmény lesz. Amennyiben nem valós idNumberrel hívjuk a metódust, 
kivételt kapunk. Könnyedén összeállíthatunk dinamikus lekérdezéseket is. A streamhez csak a szükséges feltételeket csatoljuk. 
    
```java     
public List<Programmer> findDynamically(String name, String idNumber) {
    JinqStream<Programmer> stream = stream();
    if (Objects.nonNull(name)) {
        stream = stream.where(p -> p.getName().equals(name));
    }
    if (Objects.nonNull(idNumber)) {
        stream = stream.where(p -> p.getIdNumber().equals(idNumber));
    }
    return stream.toList();
}
```  

```sql
SELECT * FROM PROGRAMMER WHERE NAME = ? AND ID_NUMBER = ? 
``` 

A fenti táblázatból láthattuk, mely Java operátorokat használhatjuk a lekérdezésekhez. A következő példában az 50 000-nél 
kevesebbet kereső programozókat listázzuk. 
    
```java     
public List<Programmer> findSalaryBelowFifty() {
    return stream().where(p -> p.getSalary() < 50_000).toList();
}
```   

```sql
SELECT * FROM PROGRAMMER WHERE SALARY < 50000 
``` 

A _join_ utasítással egy másik tábla sorait kapcsolhatjuk a fő tábla megfelelő soraihoz. 
A programozók telefonjait a következőképpen kapcsolhatjuk össze a programozó objektumokkal, melynek a visszatérési értéke 
egy párokból álló lista (A megfelelő elemek Descartes-szorzata): 
    
```java     
public List<Pair<Programmer, Phone>> findPhoneJoin() {
    return stream()
            .join((programmer, source) -> source.stream(Phone.class))
            .toList();
}
```   

```sql
SELECT PROGRAMMER.*, PHONE.* FROM PROGRAMMER AS PROGRAMMER CROSS JOIN PHONE AS PHONE 
``` 

Amennyiben megadott programozóhoz tartozó telefonokat szeretnénk lekérdezni (valamint például telefon típusra szűrni), 
akkor a _leftOuterJoin_ (vagy a _join)_ és _select_ utasítások kombinációjával tehetjük meg. 
    
```java    
public List<Phone> findProgrammerPhones(String name, String phoneType) {
    return stream().where(p -> p.getName().equals(name))
            .leftOuterJoin(p -> JinqStream.from(p.getPhones()))
            .select(Pair::getTwo)
            .where(p -> p.getType().equals(phoneType))
            .toList();
}
```  

```sql
SELECT PHONE.* FROM PROGRAMMER AS PROGRAMMER 
    LEFT OUTER JOIN PHONE AS PHONE ON PROGRAMMER.ID = PHONE.OWNER_ID 
    WHERE PROGRAMMER.NAME = ? AND PHONE.TYPE = ? 
```

A két utasítás szinte egyenértékű a _selectAll_ utasítással (különbség: a selectAll a programmer és 
a phone között inner join kötést használ, míg a join utasítás outer join-t viszont a select utasításban foglaltak miatt az eredmény azonos). 
    
```java     
@Override
public List<Phone> findProgrammerPhones(String name, String phoneType) {
    return stream().where(programmer -> programmer.getName().equals(name))
            .selectAllList(Programmer::getPhones)
            .where(phone -> phone.getType().equals(phoneType))
            .toList();
}
```   

```sql
SELECT PHONE.* FROM PROGRAMMER AS PROGRAMMER 
    INNER JOIN PHONE AS PHONE ON PROGRAMMER.ID = PHONE.OWNER_ID 
    WHERE PROGRAMMER.NAME = ? AND PHONE.TYPE = ? 
``` 

A fontosabb számítási műveletekhez külön metódusokat találhatunk (pl.: sum, average, count stb). 
    
```java    
public Double calculateAverageSalary() {
    return stream().avg(Programmer::getSalary);
}

public Long countProgrammersInDatabase() {
    return stream().count();
}

public Long calculateSumOfSalary() {
    return stream().sumInteger(Programmer::getSalary);
}

public Integer findBestSalary() {
    return stream().max(Programmer::getSalary);
}
```    

```sql
SELECT AVG(SALARY) FROM PROGRAMMER 
SELECT COUNT(ID)   FROM PROGRAMMER 
SELECT SUM(SALARY) FROM PROGRAMMER 
SELECT MAX(SALARY) FROM PROGRAMMER 
``` 

Az eredmény rendezésére az _orderby_ utasítás használható, melynek azt a mezőt kell átadni, 
amelyikkel alapján szeretnénk a sorrendet beállítani. A példában a _name_ oszlopot gyűjtjük le, így a _name - > name_ utasítás 
a név alapján sorrendezi az eredményt. 
    
```java     
public List<String> findProgrammerNamesOrderByName() {
    return stream().select(Programmer::getName).sortedBy(name -> name).toList();
}
```   

```sql
SELECT NAME FROM PROGRAMMER ORDER BY NAME ASC 
``` 

Ha szeretnénk kiszűrni a duplikációkat, a _distinct_ utasítással megtehetjük. 
    
```java     
public List<String> findDistinctProgrammerNames() {
    return stream().select(Programmer::getName).distinct().toList();
}
```   

```sql
SELECT DISTINCT NAME FROM PROGRAMMER 
``` 

A feltételekben _or, and_ és egyéb utasításokat is használhatunk 
    
```java    
public List<Programmer> findByNameOr() {
    return stream()
            .where(p -> p.getName().startsWith("Jo")
                    || p.getName().startsWith("Ja"))
            .toList();
}
```   

```sql
SELECT * FROM PROGRAMMER WHERE LOCATE('JO', NAME) = 1 OR LOCATE('JA', NAME) = 1 
``` 

A Java 8 új dátum api-jának funkcióival könnyedén szűrhetünk dátumokra és végezhetünk rajtuk műveleteket. 
    
```java     
public List<Programmer> createdBefore(LocalDateTime date) {
    return stream().where(p -> p.getCreatedAt().isBefore(date)).toList();
}
```   

```sql
SELECT * FROM PROGRAMMER WHERE CREATED_AT < ? 
``` 

Allekérdezést is létrehozhatunk a kapcsolt táblákhoz, amit filterezhetünk is. 
Például amennyiben listázni szeretnénk a Java nyelvel (is) foglalkozó programozókat, a következőképpen tehetjük meg: 
    
```java     
public List<Programmer> findJavaUsers() {
    return stream().where(p ->
            JPQL.isIn("Java",
                    JinqStream.from(p.getProgrammingLanguages())
                            .select(ProgrammingLanguage::getName)
            )
    ).toList();
}
```    

```sql
SELECT * FROM PROGRAMMER AS PROGRAMMER 
    WHERE 'Java' IN( SELECT PL.NAME FROM PROGRAMMER_TO_PROGLANGUAGE AS PTP, PROGRAMMING_LANGUAGE AS PL 
                  WHERE PROGRAMMER.ID = PTP.PROGRAMMER_ID AND PTP.PROG_LANG_ID = PL.ID ) 
``` 

Rengeteg hasznos funkciót találhatunk még, melyek megkönnyítik a lekérdezések komponálását.
További információ a hivatalos dokumentációban olvasható. 
 
Hivatalos dokumentáció [itt](http://www.jinq.org/docs/queries.html#N66943). 

A példa forrás letölthető [GitHubról](https://github.com/zlaval/database).
