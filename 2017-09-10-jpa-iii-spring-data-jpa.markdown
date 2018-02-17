A Spring Data JPA (SDJPA) egyike a Spring Frameworkre épülő Spring Data moduloknak, 
mely az alkalmazás adatbázis műveleteket vezérlő rétegének implementációját hivatott egyszerűbbé tenni. 
Biztosítja az alap CRUD műveleteket, valamint interfészek segítségével létrehozhatjuk a saját adatbázis műveleteinket 
a megfelelő kulcsszavak használatával. Ezekhez a keretrendszer elkészíti az implementációs osztályokat. 
Természetesen akár SQL, JPQL (Java Persistence Query Language) illetve a Criteria Api használatára is lehetőségünk van, 
valamint személyre szabott osztályokat is készíthetünk, melyeket a SDJPA felhasznál az implementációs osztályok létrehozásához. 

Vegyük fel a Gradle függőségek közé a SDJPA-t. 

```groovy
//Spring Boot
compile('org.springframework.boot:spring-boot-starter-data-jpa')
//Spring
compile group: 'org.springframework.data', name: 'spring-data-jpa', version: '1.11.6.RELEASE'
```

Majd a konfigurációs osztályban engedélyezzük a JPA repository-kat az _@EnableJpaRepositories_ annotáció segítségével.
 
Ezután hozzuk létre a repository interfészeket az entitásokhoz. A keretrendszer szkenneli az általunk megadott csomagokat 
(vagy alapesetben a teljes projektet) és létrehozza a megfelelő implementációs osztályokat az interfészekhez. 
A JpaRepository interfészből származtatjuk a saját repositorykat, mely biztosítja az alapvető CRUD műveleteket. 
Két generikus paramétert kell átadni, mely az entitás osztály és az _id_ típusa. 
    
```java    
public interface ProgrammerRepository extends JpaRepository<Programmer, String>{
}
```

_Az @Inject/@Autowired_ segítségével a megfelelő helyre "fecskendezzük" a _ProgrammerRepository_ interfészt és 
használhatjuk is az örökölt műveleteket: 
    
```java     
@Transactional
@Service
public class DatabaseOperationServiceImpl implements DatabaseOperationService {

    @Autowired
    private ProgrammerRepository programmerRepository;

    @Override
    public void doSomeOperation() {
        Programmer programmer = new Programmer();
        [...]
        programmerRepository.save(programmer);
        [...]
        programmerRepository.findAll();
    }

}
```  

Az SDJPA képes névkonvenció alapján az interfész metódusok nevéből lekérdezéseket generálni. 
Ráadásul így a lekérdezések elnevezése is egységes lesz. 

A példákban előző részben létrehozott entitásokhoz készítünk lekérdezéseket. 

```java     
public interface AddressRepository extends JpaRepository<Address, String>{

    List<Address> findByCityAndStreet(String city, String street);

}
```   

**findByCityAndStreet**_(=select * from address a where a.city=var1 and a.street=var2):_ A _findBy_ kifejezéssel 
jelezzük, lekérdezést szeretnénk létrehozni. A _City_ és _Street_ az _Address_ entitás két mezője, ezek feltételként való 
megadásával szeretnénk szűrni az adatokat. Az _And_ a lekérdezés feltételében a két szűrő mező relációját határozza meg, 
azaz a mindkét értékre illeszkedő sorok kerülnek csak az eredményhalmazban. A paraméterlistában átadott változók automatikusan 
behelyettesítésre kerülnek a _where_ feltételbe. 

A következő kulcsszavak használatára van lehetőség (a hivatalos dokumentációból átemelt táblázat).  

Kulcsszó | Példa | Generált SQL részlet  
---|---|---  
And|findByLastnameAndFirstname|… where x.lastname = ?1 and x.firstname = ?2  
Or|findByLastnameOrFirstname|… where x.lastname = ?1 or x.firstname = ?2
Is,Equals|findByFirstname, findByFirstnameIs, findByFirstnameEquals|… where x.firstname = ?1  
Between|findBStartDateBetween|… where x.startDate between ?1 and ?2  
LessThan|findByAgeLessThan|… where x.age < ?1    
LessThanEqual|findByAgeLessThanEqual|… where x.age <= ?1   
GreaterThan| findByAgeGreaterThan|… where x.age > ?1   
GreaterThanEqual|findByAgeGreaterThanEqual|… where x.age >= ?1  
After|findByStartDateAfter|… where x.startDate > ?1  
Before|findByStartDateBefore|… where x.startDate < ?1  
IsNull|findByAgeIsNull|… where x.age is null  
IsNotNull, NotNull|findByAge(Is)NotNull|… where x.age not null  
Like|findByFirstnameLike|… where x.firstname like ?1  
NotLike|findByFirstnameNotLike|… where x.firstname not like ?1  
StartingWith|findByFirstnameStartingWith|… where x.firstname like ?1 (% kerül az érték elé)   
EndingWith|findByFirstnameEndingWith|… where x.firstname like ?1 (% kerül az érték mögé)  
Containing|findByFirstnameContaining|… where x.firstname like ?1 ( % köré kerül az érték)  
OrderBy|findByAgeOrderByLastnameDesc|… where x.age = ?1 order by x.lastname desc  
Not|findByLastnameNot| … where x.lastname ?1  
In|findByAgeIn(Collection ages)|… where x.age in ?1 
NotIn|findByAgeNotIn(Collection age)|… where x.age not in ?1  
True|findByActiveTrue()|… where x.active = true  
False|findByActiveFalse()|… where x.active = false  
IgnoreCase|findByFirstnameIgnoreCase|… where UPPER(x.firstame) = UPPER(?1)  
  
Nézzünk pár példát: 
    
```java     
public interface ProgrammerRepository extends JpaRepository<Programmer, String> {

    List<Programmer> findBySeniorTrue();

    List<Programmer> findByName(String name);

    List<Programmer> findByName(String name, Sort sort);

    Page<Programmer> findByName(String name, Pageable pageable);

    Programmer findByIdNumber(String idNumber);

}
```   

**findBySeniorTrue**: A _Programmer_ entitás _senior_ változójának _true_ értékére szűrve kérdezi le a rekordokat. 
Mint látható, ez esetben nem adunk át paramétert, minden esetben a _senior_ == _true_ értékre történik a szűrés. 
A _Sort_ típusú paraméter segítségével rendezhetjük az eredményhalmazt. Ez a lekérdezés az _order by_ feltételben kerül felhasználásra. 
    
```java     
Sort.Order order = new Sort.Order(Sort.Direction.ASC, "name");
Sort sort = new Sort(order);
programmerRepository.findByName("Joe Doe", sort);
```   

A _Pageable_ segítségével lapozhatóan kérhetjük le a sorokat. Ez jól használható nagy eredményhalmazoknál. 
Az eredmény _Page_ típus lesz, mely tartalmazza a lapozáshoz szükséges metaadatokat, valamint az adott lapszámon 
lévő, elemszámnak megfelelő mennyiségű rekordot. 
    
```java     
Pageable pageable = new PageRequest(0, 2);
Page<Programmer> programers = programmerRepository.findByName("Joe Doe", pageable);
long elements = programers.getTotalElements();
long totalPages = programers.getTotalPages();
Iterator<Programmer> it = programers.iterator();
it.forEachRemaining(p -> System.out.println(p.getIdNumber()));
```  

_PageRequest_ ben átadjuk az oldalszámot, valamint a lap méretét. A pédában a 0. lapot kérjük el, laponként két elemszámmal. 
A _getTotalElements_ visszaadja a lekérdezés által visszaadott rekordok számát (az összeset, nem csak az adott lapét), 
a _getTotalPages_ pedig az összes lapszámot. Az _iterator()_ metódus hívásával az adott lapon lévő elemekhez kapunk iteratort, 
mellyel végiglépkedhetünk az elemeken. 
    
```java    
public interface PhoneRepository extends JpaRepository<Phone, String> {

    List<Phone> findByOwnerOrderByImei(Programmer programmer);

}
```   

**findByOwnerOrderByImei** egy _Programmer_ entitást vár paraméterként, mely segítségével a kapcsolt _programmer_id_ mezője 
alapján lekéri a programozóhoz tartozó telefonokat ( _join_ ), az _imei_ oszlop alapján sorrendezve. További példák: 
    
```java    
public interface AddressRepository extends JpaRepository<Address, String>{

    List<Address> findByHouseNumberBetween(Integer min, Integer max);

    List<Address> findByCityIn(List<String> city);

    List<Address> findByHouseNumberGreaterThan(Integer min);

    Address findByProgrammerName(String name);

}
```  

A **findByProgrammerName** az _address_ tábla egy rekordját kéri le a kapcsolt _programmer_ táblában található programozó neve 
(_name_) alapján (tábla join). Az interfész metódusokon lehetőségünk van _@Query_ annotáció segítségéve SQL illetve JPQL 
lekérdezéseket létrehozni. 
    
```java    
@Query("select p from Phone p where p.imei=?1")
Phone findByImei(String imei);

@Query("select p from Phone p where p.type=:tp")
List<Phone> findByType(@Param("tp") String type);

@Query(value = "select * from phone where imei=?1", nativeQuery = true)
Phone findByImeiNative(String imei);

@Modifying
@Query("update Phone p set p.price=?1 where p.imei=?2")
void updatePriceByImei(Double price, String imei);
```  

Az annotáció értékként egy _JPQL_ lekérdezést vár (illetve _nativeQuery = true_ esetén _SQL_ kifejezést). 

Amennyiben az adatbázis művelet módosítja az adatokat, jelezni kell a _@Modifying_ annotáció segítségével.

Ha nem szeretnénk a teljes entitást lekérdezni, csak pár mezőjét, vagy több entitás bizonyos mezőit, erre egyik lehetőségünk, 
ha egy saját _POJO_ osztályba kérdezzük le az eredményhalmazt. 

Vegyük a következő adattároló osztályt: 
    
```java    
package com.zlrx.database.pojo;
[..import statements..]

@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
public class ProgrammerNameAndCity {
    private String name;
    private String city;
}
```  

A _@Query_ annotáció segítségével írhatunk olyan lekérdezést mely a fenti osztály példányába tárolja a eredmény oszlopait. 
    
```java    
@Query(" select new com.zlrx.database.pojo.ProgrammerNameAndCity(p.name,p.address.city) " +
            "from Programmer p where  p.idNumber=?1")
ProgrammerNameAndCity findNameAndCityByIdNumber(String idNumber);
```   

Természetesen ha dinamikus-, vagy terjedelmesebb lekérdezésre van szükségünk, a fent említett módszerek nem igazán kielégítőek. 
Ez esetben létrehozhatunk saját repository osztályokat. 

Az _AddressRepository_ interfészhez készítünk saját implementációt.
Az itt létrehozott metódusok bekerülnek a _JpaRepository_ interfészből örököltek-, valamint 
az _AddressRepository_-ban definiált adatbázis műveletek közé. Ehhez három lépést kell megtennünk. 
Hozzunk létre egy saját repository interfészt és benne egy metódust. 
    
```java     
@NoRepositoryBean
public interface CustomAddressRepository {

    List<Address> findAllMatch(Integer zip,String city,String street,Integer houseNumber);

}
```   

A _@NoRepositoryBean_ annotáció jelzi a keretrendszernek, hogy az adott interfészhez nem szükséges implementációt generálnia, 
mi magunk implementáljuk. 

Második lépésként származtassuk le az _AddressRepository_ interfészt a _CustomAddressRepository_ interfészből.
Ezáltal az injektált _AddressRepository_ -t használó osztályok megkapják az új _findAllMatch_ metódust is. 
    
```java    
public interface AddressRepository extends JpaRepository<Address, String>, CustomAddressRepository {
```  

Majd készítsük el a _CustomAddressRepository_ implementációját. Ebben már az általunk választott módon valósíthatjuk meg a lekérdezéseket, 
akár _SQL, JPQL, Criteria API, Jinq_ vagy bármely nekünk tetsző megoldást használva. Az osztálynak implementálnia kell a 
_CustomAddressRepository_ interfészt, ezenfelül az osztály nevének a _CustomAddressRepository_ ból származó interfész nevével 
kell megegyeznie, megtoldva a végén az ' _Impl_ ' jelzővel (Az _@EnableJpaRepositories_ annotáció 
_repositoryImplementationPostfix_ beállításával ez a végződésminta megváltoztatható). 
Esetünkben _AddressRepositoryImpl_ lesz az osztály neve, a keretrendszer ezen a néven fogja keresni a 
_CustomAddressRepository_ implementációját. 

_@Repository_ annotációval jelezzük hogy az osztály egy repository implementáció. 
    
```java   
@Repository
public class AddressRepositoryImpl implements CustomAddressRepository {

    //EntityManager injektálása, ez vezérli a lekérdezést
    @PersistenceContext
    private EntityManager entityManager;

    //Egy saját JPQL lekérdezés, mely dinamikusan változik attól függően,
    //mely adatok nem null értéküek.
    @Override
    public List<Address> findAllMatch(Integer zip, String city, String street, Integer houseNumber) {
        StringBuilder sql = new StringBuilder(" select a from Address a where 1=1 ");
        addSqlSnippet("zip", zip, sql);
        addSqlSnippet("city", city, sql);
        addSqlSnippet("street", street, sql);
        addSqlSnippet("houseNumber", houseNumber, sql);
        sql.append(" order by a.city ");

        TypedQuery<Address> query = entityManager.createQuery(sql.toString(), Address.class);

        addParameter("zip", zip, query);
        addParameter("city", city, query);
        addParameter("street", street, query);
        addParameter("houseNumber", houseNumber, query);

        return query.getResultList();
    }

    private <T> void addParameter(String name, T value, TypedQuery<Address> query) {
        if (Objects.nonNull(value)) {
            query.setParameter(name, value);
        }
    }

    private <T> void addSqlSnippet(String name, T value, StringBuilder sql) {
        if (Objects.nonNull(value)) {
            sql.append(" and a.").append(name).append("=:").append(name);
        }
    }
}
```  

Lehetőségünk van saját _RepositoryFactory_ létrehozására, mely felhasználható többek között közös ős repository létrehozására. 
Az ősben létrehozott metódusokat örökli az összes repostory interfész, hasonlóan a _save_ vagy _findOne_ metódusokhoz. 
Erről és további érdekességekről a [hivatalos dokumentációban](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods.query-creation) 
olvashattok. 

A példák forráskódja megtalálható [GitHubon](https://github.com/zlaval/database).  
