A Java Persistance API egy interface specifikáció, mely leírja az adatok menedzselését Java objektumok és egy relációs adatbázis között.
Többféle megvalósítása létezik, a legnépszerűbbek a Hibernate és az EclipseLink.
Az ilyen keretrendszereket röviden ORM-nek (Object to Relational Mapping) nevezzük.
JPA használatánál Entitásokat hozunk létre, ezek annotált Java osztályok, melyek az adatbázis tábláit képezik le.
Az ORM-eket számos kritika éri, többek között komplexitásuk, nehéz tanulhatóságuk, 
valamint az ORM-et használó rendszerek performancia problémái miatt, mely bár ténylegesen lassabb mint egy natív SQL, 
de mégis, a sebességproblémák fő oka inkább keresendő a rosszul megtervezett rendszerben mint az ORM-ekben.

A cikksorozatban a Hibernate implementáció segítségével mutatom be a JPA alapjait, a komplex alkalmazás konfiguráció 
elkerülése érdekében Spring Boottal együtt. Az adatbázis verziózása és az adatmigrálás Liquibase segítségével történik. 
A JPA saját lekérdező nyelve a JPQL (mely nagyban hasonlít az SQL-hez) és a Criteria API (mellyel dinamikusan állíthatunk össze lekérdezéseket) 
mellett a Spring Data JPA-t (interfacekből generált lekérdezések) és a JINQ keretrendszert (natural Java lekérdezések funkcionális stílusban) 
is kipróbáljuk.

A JPA entitások az adatbázis táblák leképezései Java osztályokká. 

Az _EntityManager_ kezeli az entitások életciklusát a _Persistance Context_ ben. 

Ezek a következők lehetnek: 

**New/Transient:** új entitás, még nincs adatbázisba mentve. 

**Managed/Persistenet:** mentett entitás, melyet az _EntityManager_ kezel.
 
**Detached** : mentett entitás, de már nem kezeli az _EntityManager_. 
Az objektum változások nem lesznek az adatbázisba mentve, míg az entitást kézzel nem mergelik. 

**Removed** : az entitás eltávolításra kerül az adatbázisból, az _EntityManager_ sem kezeli többé. 

Entitások között - a táblákhoz hasonlóan - összesen négyféle leképezést használhatunk (a példákban használt táblákat lásd lejjebb):
 
**@OneToOne** : 1-1 kapcsolat. Egy programozóhoz csak egy cím tartozhat és egy címhez csak egy programozó. 
 
**@OneToMany** : 1-n kapcsolat. Egy programozóhoz n darab telefon tartozhat, de egy telefonnak csak egy tulajdonosa lehet. 

**@ManyToOne:** n-1 kapcsolat. Az előző példa másik oldala, egy adott telefonhoz csak egy programozó tartozhat. 

**@ManyToMany** : n-n kapcsolat. Egy programozó n programozási nyelvet tanulhatott és egy programozási nyelvet n programozó ismerhet.
 
A _FetchType_ leírja a kapcsolt mezők viselkedését betöltésnél. Két értéke lehet, Lazy és Eager. @ _ManyToOne_ és @ _OneToOne_ kapcsolat 
esetén az érték Eager, egyéb esetben Lazy. Természetesen átállítható, pl: _@OneToOne(fetch = FetchType.LAZY)_. 
Eager esetén a kapcsolt entitás is betöltésre az eredetileg kért entitás betöltésével egy időben, míg Lazy esetén csak az első hivatkozáskor.

Az entitások tervezésénél komoly figyelmet igényel a _FetchType_ -ok megfelelő kezelése, hiszen egy egyszerűbb lekérdezéssel is 
betölthetjük akár az egész adatbázist, ami komoly performancia gondokat okozhat. Lazy esetén egy másik problémába is bele futhatunk. 
A tranzakció végén, amikor az _EntityManager_ lezárul, az entitás _detached_ állapotba kerül. Ha _detached_ entitás 
Lazy mezőjét akarjuk elkérni, a Jpa már nem tudja betölteni az adatbázisból, így _LazyInitializationException_ kivételt kapunk. 
A problémára többféle megoldás létezik (sql lekérés, entity graph ... ), melyeket később tárgyalunk. 

A példához az alábbi adatbázis struktúrát képezzük le: 

![picture alt](https://github.com/zlaval/blog/blob/master/img/jpa1-1.png "diagram")

A _programmer_ táblából indulunk ki, mely tartalmazza a programozók adatait. A tábla 1-n kapcsolatban áll a _phone_ táblával, 
tehát egy programozónak több telefonja lehet, de egy telefon csak egy adott programozóhoz tartozhat. 

Az _address_ táblával 1-1 kapcsolatban áll, egy programozóhoz egy lakcím tartozhat, valamint egy lakcímen csak egy programozó lakhat (természetesen lakhatna több is,
de 1-1 kapcsolatot szimulálunk). 

A _programmer_ és a _programming_language_ tábla n-n kapcsolatban áll, hisz egy programozási 
nyelvet több programozó is ismer és egy programozó több nyelvet is megtanulhat. 

Jpa-ban a kapcsolatokat irányuk alapján két csoportba soroljuk: 

**Unidirectional** : egyirányú kapcsolat. Csak a tulajdonos oldalon jelenik meg a kapcsolt entitás. 
A _programming_language_ táblával ilyen irányú kapcsolatot alakítunk ki. 

**Bidirectional** : kétirányú kapcsolat. Mindkét oldalon megjelenik a kapcsolat, az inverz oldalon csak jelöljük, 
ki a kapcsolat tulajdonosa ( _mappedBy_ beállítással) 

Az entitások tervezésénél először kiemeljük a közös mezőket, 
ezek az _id, version, created_at_ és _updated_at_. Ezeket kiszervezzük egy ősosztályba.
A Jpa támogatja az ősosztályok mezőinek leképezését. Erre a _@MappedSuperclass_ annotációt használjuk, mely jelzi,
hogy a mezők nem külön táblában foglalnak helyet, hanem az alosztályhoz kapcsolt táblába vannak leképezve. 
    
```java   
@MappedSuperclass
@Getter
@Setter
@EqualsAndHashCode(of = "id")
public abstract class BaseEntity implements Serializable {

    @Id
    @Column(name = "id", nullable = false, unique = true, updatable = false, length = 32)
    protected String id = IdGenerator.generateId();

    @Version
    protected Long version;

    @Column(name = "created_at", nullable = false)
    protected LocalDateTime createdAt;

    @Column(name = "updated_at", nullable = false)
    protected LocalDateTime updatedAt;

    @PreUpdate
    protected void preUpdate() {
        setUpdatedAt(LocalDateTime.now());
    }

    @PrePersist
    protected void prePersist() {
        setCreatedAt(LocalDateTime.now());
        preUpdate();
    }

    @Transient
    public boolean isNew() {
        return Objects.isNull(version);
    }

}
```     

A _@Getter, @Setter_ és @_EqualsAndHashCode_ annotációk Lombok specifikusak, automatikusan generálják a jelölt metódusokat. 

Az adatbázisuk elsődleges kulcsát (primary key) _@Id_ annotációval jelöljük. 
Adatbázisban minden táblánál érdemes elsődleges kulcsot használni. A @_Column_ annotációval a tábla egy oszlopát képezzük le. 
Beállíthatjuk a leképezett oszlop nevét, hosszát és egyéb paramétereit. Esetünkben az _id_ egy generált, String típusú oszlop. 
Ennek okára később visszatérük. Az _id_ az entitás életciklusa alatt nem változik, ezért az _updatable_ beállítás _false_ értéket kap, 
ami megakadályozza a mező felülírását adatbázisban. Alapértelmezetten a Jpa az _id_ mezőt használva döntési el, 
hogy új vagy egy már mentett objektummal dolgozik. Mivel az _id_ -t generáljuk, ezt a szerepet a _version_ mező veszi át, melyet a 
@_Version_ annotációval jelölünk. A keretrendszer automatikusan megemeli a verzió számát egyel minden update-nél. 
A Spring Data Jpa használatával, a mező jelenléte esetén automatikusan a _version_ mező alapján érzékeli, - az _id_ helyett - 
új vagy mentett objektummal dolgozik-e. Amennyiben nem Spring Data Jpa-t használunk, akkor p.l. az mapping fájlban is megadhatjuk, 
mely mezőt használja ennek eldöntésére: 
    
```xml    
<hibernate-mapping package="com.zlrx.database.domain">

  <class name="Programmer" table="Programmer">

    <id name="id" column="id">
      <generator class="assigned" />
    </id>

   <version name="version" column="version" unsaved-value="null" />

    <!-- other fields -->

  </class>

</hibernate-mapping>
 ```    

Az _unsaved-value="null"_ megadja a rendszernek, hogy a null _version_ mezőt figyelje a null _id_ helyett. 

A @_PrePersist_ és @_PreUpdate_ annotációk segítségével _insert_ és _update_ előtti műveleteket állíthatunk be. 
Esetünkben az entitás létrejöttének, valamint az utolsó módosításának idejét állítjuk be, mely minden mentésnél automatikusan megtörténik, 
nem szükséges manuálisan beállítani a mező értékét. @_Transient_ annotációval olyan mezőt illetve metódust adhatunk az entitáshoz,
mely nem kerül mentésre az adatbázisban. Az _isNew()_ hívásakor dől el, milyen entitásról van szó, nem adatbázisból érkezik az adat. 

A _BaseEntity_ szülő osztályból származva képezzük le a táblákat entitásokká, majd beállítjuk a mezőket és táblakapcsolatokat. 
    
```java     
@Getter
@Setter
@Entity
@Table(name = "programmer")
public class Programmer extends BaseEntity {

    @Basic
    private String name;

    //hibernate specific
    @Type(type = "yes_no")
    private Boolean senior;

    @OneToOne(fetch = FetchType.LAZY, cascade = CascadeType.ALL)
    @JoinColumn(name = "address_id")
    private Address address;

    @OneToMany(mappedBy = "owner", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Phone> phones;

    @ManyToMany
    @JoinTable(name = "programmer_to_proglanguage",
            joinColumns = @JoinColumn(name = "programmer_id", referencedColumnName = "id"),
            inverseJoinColumns = @JoinColumn(name = "prog_lang_id", referencedColumnName = "id"))
    private List<ProgrammingLanguage> programmingLanguages;

}
```    

Az @_Entity_ annotáció jelzi, hogy az osztály egy entitás. 

A @_Table_ annotáció megadja a táblát, amelyet az entitás leképez. Alapesetben az osztály neve alapján próbálja meg feloldani a táblát, 
de a _name_ beállítással megadhatjuk a leképezendő tábla nevét. 

A @_Basic_ annotáció - hasonlóan a 

@_Column_ -hoz - egy mező - oszlop összerendelést jelez, minimális beállítási lehetőségekkel. 
Például nem adhatjuk meg a mező adatbázisbeli nevét, az adatbázisban kötelezően a mezővel megegyező néven kell szerepelnie az oszlopnak. 

A @_Type_ egy Hibernate specifikus annotáció. Segítségével megadhatjuk, milyen típusú adatbázis mezőre képezze le a Javaban használt típust.
Mivel nem minden adatbázis támogat logikai mezőket, így a boolean típust _char(1)_ típusú mezőre mappeljük, mely Y és N értéket vehet fel.
 
A _address, phones_ és _programmingLanguages_ mezőkben más entitásokat képezünk le. 

Az _address_ 1-1 kapcsolatban áll a programmer táblával, így a _@OneToOne_ annotációt használjuk. 
A _fetch_ beállítást _LAZY_ értékre állítjuk, mely jelzi hogy az entitás betöltésénél nem szeretnénk a kapcsolt 
entitást is betölteni. A _cascade_ beállítás megadja, a kapcsolt entitásra is végrehajtódjon-e a _Programmer_ entitáson végrehajtott művelet. 
Pédául egy programozó törlése esetén automatikusan törlődjön-e a kapcsolt _address_ adatbázis bejegyzés is. 
Természetesen beállíthatjuk egyes műveletekre is, pl REMOVE, MERGE .. cascade típusok használatával, 
vagy - ahogy a példában is szerepel - minden műveletre. 

@_JoinColumn_ annotáció segítségével megadjuk, hogy a _programmer_ táblában az _address_ tábla _id_ mezője az _address_id_ mezőbe 
kerüljön mentésre (foreign key). A kapcsolatot a _programmer_ tábla tárolja. Az _Address_ entitásban pedig megadjuk, hogy a _Programmer_ entitás 
_address_ mezője tárolja a kapcsolatot (_mappedBy="address"_). 

A _phones_ mező listában tárolja a programozóhoz tartozó telefonokat. 1-n kapcsolatban áll a két tábla. 
A kapcsolatot a _phone_ tábla tárolja, hisz egy programozó tartozhat egy telefonhoz, így a _Programmer_ entitásban 
csak azt kell megadnunk, hogy a _Phone_ melyik mezőben tárolja a kapcsolatot: _@OneToMany(mappedBy = "owner").
_ A Jpa ilyen esetben látja, telefonokra milyen kapcsolat segítségével tud lekérdezni: 
`select * from phone where owner_id=programmer.id` 

Az _orphanRemoval_ beállítás biztosítja, amennyiben egy _Programmer_ rekordot törlünk, vagy egy _Phone_ rekordot eltávolítunk 
a _Programmer_ entitás _phones_ listájából, akkor a hozzá tartozó _phone_ rekord __ is automatikusan törlődjön. 
Ez esetben nem csak a kapcsolat, hanem rekord is törlődik adatbázisból. 

A _programmer_ és _programming_languages_ n-n kapcsolatban áll. Ezt a kapcsolat típust nem lehet egyik táblába sem tárolni, 
hisz mindkét oldalon n darab _id_ tartozhat az adott rekordhoz, ezért egy köztes táblát hozunk létre, mely a tartalmazza a 
_programmer_ _id_ -ját és a _programming_languages_ _id_ -ját is. Pl:  

programmer.id | programming_language.id  
:---:|:---:  
1 | 4  
1 | 6  
1 | 9  
2 | 5  
2 | 7  

A @ _JoinTable_ annotáció leírja a kapcsólótábla nevét, valamint az azonosítókat tároló oszlopokat is megadja. 
A _programmer_ tábla _id_ mezője a _programmer_id_ mezőben, a _programming_language_ táblájé pedig a _prog_lang_id_ mezőben tárolódik. 
    
```java    
@Getter
@Setter
@Entity
@Table
public class Address extends BaseEntity {

    @Basic
    private Integer zip;

    @Basic
    private String city;

    @Basic
    private String street;

    @Column(name = "house_number")
    private Integer houseNumber;

    @OneToOne(mappedBy = "address")
    private Programmer programmer;

}
```    

A @_OneToOne_ mező a _mappedBy_ beállítás segítségével leírja, a kapcsolt entitás melyik mezője tárolja a kapcsolatot. 
A példában a _Programmer_ entitásban lévő _address_ mező tárolja, mely pedig leírja az adatbázis oszlop nevét. 
    
```java    
@Getter
@Setter
@Entity
@Table
public class Phone extends BaseEntity {

    @Basic(optional = false)
    @Enumerated(value = EnumType.STRING)
    private Producer producer;

    @Basic
    private String type;

    @Column(name = "imei", length = 50, nullable = false, unique = true)
    private String imei;

    @Column(name = "price", nullable = false, precision = 2)
    private Double price;

    @ManyToOne
    @JoinColumn(name = "owner_id")
    private Programmer owner;

}
``` 

A producer mezőben egy enumot képezünk le adatbázisban. Vegyük a következő enumot: 
    
```java    
public enum Producer {
    LG, Apple, Samsung
}
```    

_@Enumerated(value = EnumType.STRING)_ segítségével az enum karakterlánc típusú oszlopban tárolódik, ahová az enum neve kerül elmentésre 
(pl LG vagy Apple). Választhatjuk az _ORDINAL_ típust is, ekkor az enum sorszáma kerül egy egész szám típusú mezőbe (LG=0, Apple=1) 

A @_Column_ annotáció beállításai között megadhatjuk az adott mező egyedi-e. 
Ebben az esetben adatbázis oldalon egy értéket csak egy sor tartalmazhat. A _lenght_ beállítással megadatjuk a oszlop maximális hosszát. 
A _precision_ pedig lebegőpontos számoknál a tört helyiérték maximális pontosságát állítja be. 
    
```java     
@Getter
@Setter
@Entity
@Table(name = "programming_language")
public class ProgrammingLanguage extends BaseEntity {

    @Basic
    private String name;

    @Basic
    private String inventor;

    @Column(name = "release_date")
    private LocalDate release;

}
``` 

A példakód letölthető [GitHubról](https://github.com/zlaval/database/).
