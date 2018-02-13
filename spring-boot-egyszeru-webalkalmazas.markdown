Első bejegyzésemben szeretném bemutatni, milyen könnyedén készíthetünk webalkalmazást Spring Boot segítségével. Egy egyszerű, autókat listázó példaprogramot fogunk fejleszteni. A használt segédeszközök, keretrendszerek (később részletesebb bemutatásukat is tervezem): 

  1. **[IntelliJ IDEA](https://www.jetbrains.com/idea/download/) Ultimate** : A próbaverzió 30 napig ingyenesen használható, ez lesz a fejlesztőkörnyezetünk.
  2. **Spring Boot 1.5.1:** 'Előre konfigurált' Spring keretrendszer.
  3. **Vaadin 7.75:** A vizuális megjelenítést végzi.
  4. **JPA (Hibernate 5):** ORM keretrendszer, az adatbázis műveletekért felelős.
  5. **Spring Data JPA** : Adatbázis műveletek megírását könnyíti.
  6. **H2 Database:** Memóriában futó SQL adatbázis.
  7. **Gradle:** Függőségkezelő és build rendszer.



Standard háromrétegű architektúra alapján készítjük a programot. Az egyszerűség kedvéért a rétegek elválasztását nem project, csak csomagszinten valósítjuk meg.

![picture alt](https://github.com/zlaval/blog/blob/master/img/60e4b-diagram.png "diagram")

Vágjunk is bele!

Első lépés, az IntelliJ elindítása, itt válasszuk az New Project opciót. Mivel a Spring Boot initializer integrálva van a fejlesztőkörnyezetbe, így egyszerűen csak kattintsunk a **Spring Initializr** opcióra. (Aki más fejlesztőeszközt használ, megteheti ezt a [spring.io](http://start.spring.io/) oldalon, majd importálhatja a letöltött projekt vázat)

[![picture alt](https://javadevzed.files.wordpress.com/2017/02/9c6e4-1.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/9c6e4-1.png)

Ha az első lépésen túljutottunk, felkonfigurálhatjuk a programunkat. Gradlet használunk a függőségek kezelésére és az építésre. Group és Artifact azonosítókról később, most legyen a Group az package struktúránk, az Artifact pedig a projekt neve. Packaging-et állítsuk jar-ra, embedded (alkalmazásba csomagolt) Tomcat szerveren fogjuk futtatni az alkalmazást, így nem kell külön webservert telepíteni, majd az alkalmazást deployolni rá. A többit beállítást a csatolt képről puskázhatjátok.

[![picture alt](https://javadevzed.files.wordpress.com/2017/02/bbf4b-2.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/bbf4b-2.png)

Következő lépésben kiválaszthatjuk az alkalmazásunk által használt java csomagokat.

[![picture alt](https://javadevzed.files.wordpress.com/2017/02/06577-3.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/06577-3.png)

Ha minden jól ment, a következő képernyő fogad minket:

[![picture alt](https://javadevzed.files.wordpress.com/2017/02/984ec-4.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/984ec-4.png)

Gratulálok, van egy futtatható projektünk. Most jön a programozás. Valósítsuk meg a saját mini alkalmazásunkat. A következő részben lépésről-lépésre fogunk haladni, és folyamatosan kipróbáljuk az elkészült részeket. 

**1, Kezdetleges UI létrehozása.** 

Hozzunk létre egy view nevű package-et és benne a CarUi osztályt. 
    
```java    
    @SpringUI
    @Theme("valo")
    public class CarUi extends UI {
    
        @Override
        protected void init(final VaadinRequest request) {
            final VerticalLayout layout = new VerticalLayout();
            final Label label = new Label("Hello World");
            layout.addComponent(label);
            setContent(layout);
        }
    }
```    

A @SpringUI annotáció gondoskodik az osztály automatikus detektálhatóságáról és a bean konfigurációról, valamint megadja a bean scopeját (VaadinSession). Az init() függvényben létrehozunk egy Layoutot, amihez hozzáadjuk a 'Hello word' szöveget tartalmazó labelt.
 
Indítsuk el az alkalmazást. Ennek legegyszerűbb módja, ha az IntelliJ jobb felső sarkában kiválasztjuk a futtatás menüpont Edit Configurations lenyílóját.

[![](https://javadevzed.files.wordpress.com/2017/02/790cc-5.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/790cc-5.png)

Itt kiválasztjuk Spring Boot configurationt, majd beállítjuk a futtatni kívánt osztályunkat.

[![](https://javadevzed.files.wordpress.com/2017/02/80528-image2b008.png?w=300)](https://javadevzed.files.wordpress.com/2017/02/80528-image2b008.png)
[![](https://javadevzed.files.wordpress.com/2017/02/5ca23-image2b010.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/5ca23-image2b010.png)

Ha megvagyunk mentjük és az ugyancsak a jobb felső sarokban lévő ikonnal elindítjuk a programot.

[![](https://javadevzed.files.wordpress.com/2017/02/0f004-image2b10.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/0f004-image2b10.png)

**2, Adatbázis** 

Konfiguráljuk be az adatbázisunkat. A Spring Boot szerencsére ezt is leegyszerűsíti. Nekünk csak meg kell adnunk az adatbázis elérését, a többit elvégzi a keretrendszer. Nyissuk meg a resources mappa alatt található application.properties filet és töltsük fel az alábbi tartalommal:
 
 ```properties
 spring.datasource.driverClassName=org.h2.Driver
 spring.datasource.jdbcUrl=jdbc:h2:mem:testdb
 spring.datasource.username=sa 
 spring.datasource.password= 
 spring.datasource.maximumPoolSize=5 
 ```
 
 Ezzel a beállítással minden programindításnál létrejön egy üres adatbázis a memóriában. Éles alkalmazáshoz lehetőleg ne használjuk. 
 
 Ha szeretnénk h2 consolról hozzáférni az adatbázisunkhoz, a következő beállítás felvételével megtehetjük. 
 
 ```properties
 spring.h2.console.enabled=true
 ``` 
  
  Az alkalmazás indulása után böngészhetjük is az [adatbázis](http://localhost:8080/h2-console/) tartalmát. (Ne felejtsük el beállítani a jdbc url-t) Jelenleg még nem lesz egyetlen táblánk sem.
  
  [![](https://javadevzed.files.wordpress.com/2017/02/6a85c-image2b013.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/6a85c-image2b013.png)
  
  Készítsünk táblát az autóink tárolásához. Az alábbi diagramon láthatjuk a tábla vázlatát.
  
  [![](https://javadevzed.files.wordpress.com/2017/02/0a4da-dbterv.png?w=281) ](https://javadevzed.files.wordpress.com/2017/02/0a4da-dbterv.png)
  
  Hozzunk létre egy domain nevű package-et és ebben egy Car nevű osztályt. Ez lesz a modellünk. Car objektumokba kerül beolvasásra az adatbázisunk Car táblájának tartalma.
    
```java     
    @Getter
    @Setter
    @Entity
    @Table(name = "Car")
    public class Car {
    
        @Id
        @GeneratedValue
        @Column(name = "id", nullable = false, unique = true)
        private Long id;
    
        @Basic
        private String manufacturer;
    
        @Basic
        private String type;
    
        @Column(unique = true)
        private String licencePlate;
    
        @Basic
        private String color;
    
        @Basic
        private Integer capacity;
    
        @Basic
        private LocalDate dateOfManufacture;
    
    }
```   

Az osztályunk egy Car nevű táblából táplálkozik. Jpa annotációk segítségével írjuk le a kapcsolatokat az osztály és a tábla között. @Basic a változót mappeli a megfelelő adatbázis mezőhöz. A @Column hasonló, de konfigurálható a mezőnév és sok más apróság. Az @Id és a @GeneratedValue annotációkkal elérjük, hogy az id mező automatikusan töltődjön és ez legyen az elsődleges azonosítója a rekordnak. JPA-ról később részletes bejegyzést készítek. A Lombok @Getter és @Setter annotációi létrehozzák a mezők publikus getter/settereit. Ennek megfelelő IDE támogatásához telepítsük az IntelliJ pluginjai közül a lombok plugint.

Nyissuk meg újra az application.properties fájlunkat és vegyük fel az alábbi beállítást: 

```properties
spring.jpa.properties.hibernate.hbm2ddl.auto=create-drop \
``` 

A beállítás megmondja a Hibernate-nek, hogy minden indításnál hozza létre az adatbázisban az entitásainkból (jelen esetben a Car osztályból) a táblákat. Éles környezetben, valódi adatbázissal ezt állítsuk validate értékre. Ha most újraindítjuk az alkalmazásunkat, és belépünk az adatbázis kezelő felületre, láthatjuk hogy megjelent ott a Car nevű táblánk.
[![](https://javadevzed.files.wordpress.com/2017/02/08120-image2b13.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/08120-image2b13.png)

Töltsük fel adattal az adatbázisunkat. A resources könyvtárban hozzunk létre egy import.sql nevű filet a következő tartalommal:
 
 ```sql
 insert into car (id,manufacturer,type,color,capacity,licence_plate) values (1,'Ford','Focus','Blue',1600,'ABC123'); 
 ``` 
 
 A script automatikusan megfut ha a Hibernate hbm2dll beállítása create vagy create-drop. Ezzel el is készült az adatbázisunk. 
 **3, Az adatelérési réteg** 
 
 Most már van adat az adatbázisban, de valahogy ki is kell nyernünk. Ebben lesz segítségünkre a Spring Data JPA nevű könyvtár. Segítségével interface-ekkel definiálhatjuk az egyszerűbb adatbázis műveleteket, melyekből végül sql utasítások generálódnak. 
 
 Készítsünk egy repository package-et és benne egy CarRepository interfacet. 
    
 ```java    
    @Transactional(propagation = Propagation.MANDATORY)
    public interface CarRepository extends JpaRepository<Car, Long> {
    
    }
```
    

A @Transactional(propagation = Propagation.MANDATORY) sor kikényszeríti, hogy tranzakcióba burkolt metódusokból hívjuk az interface metódusait. A tranzakciókról részletesebben később, röviden annyi elég, hogy egységbe foglalja a műveleteket. Tehát vagy minden lefut, vagy hiba esetén a hívás előtti állapot áll vissza. Jó példa erre bankoknál az utalás. Képzeljük egy hogy a kártyánkról levonja a rendszer a pénzt, de a jóváírás közben egy váratlan hiba lép fel. Tranzakció nélkül a pénz elveszne, pontosabban a bank járna jól. Tranzakcióba foglalva viszont a hiba miatt az első művelet sem valósul meg. 

JpaRepository-ból származik az interfaceünk. Az ebből származó interfaceket automatikusan felismeri a keretrendszer és bekerülnek a applicationcontextbe, így szabadon injektálhatjuk(@Autowired) az osztályainkba. A szülő interface biztosít számunkra pár általános metódus, így ezeket nem szükséges minden alkalommal megírnunk (pl: save,findAll). A generikus paraméterek () jelentése a JpaRepositorynál: első helyen az entitásunk, második helyen a tábla azonosítójának típusa. 

**4, Az autókat megjelenítő táblázat** 

A CarUi osztályunkat alakítsuk át úgy, hogy az adatbázisban lévő sorokat jelenítse meg a képernyőn. Injectáljuk be a CarRepository interfacet a CarUi osztályba (ezt később refaktoráljuk, nem jó dizájn, ha a megjelenítési réteg ismeri az adatelérési réteget, de most tesztelni megfelelő lesz). 
    
 ```java    
    @Autowired
    private CarRepository carRepository;
  ```   

Építsük fel a listánkat. A Vaadin Grid osztályát fogjuk használni. A [linken](http://demo.vaadin.com/sampler/#ui/grids-and-trees/grid/features) online kipróbálhatjuk ezt, és a többi Vaadin komponenst is. Deklaráljunk egy carGrid nevű metódust a CarUi osztályunkban, majd a layout.addComponent metódusban hívjuk meg. 
    
 ```java    
    @SpringUI
    @Theme("valo")
    public class CarUi extends UI {
    
        @Autowired
        private CarRepository carRepository;
    
        @Override
        protected void init(final VaadinRequest request) {
            final VerticalLayout layout = new VerticalLayout();
            layout.addComponent(carGrid());
            setContent(layout);
        }
    
        private Grid carGrid() {
            final BeanItemContainer<Car> carBeanItemContainer = new BeanItemContainer<>(Car.class, carRepository.findAll());
            final Grid grid = new Grid(carBeanItemContainer);
            grid.setSizeFull();
            return grid;
        }
    
    }
   ```    

Létrehozunk a gridet, melynek konstruktorában átadunk egy BeanItemContainert, ami egy grid által használt tároló az entitásainkhoz. Ezt a carRepository interfaceünk findAll metódusával töltjük, amely visszaadja az összes rekordot az adatbázisunkból. 

Indítsuk el a programot, a [képernyőn](http://localhost:8080/) láthatjuk a gridünket.

[![](https://javadevzed.files.wordpress.com/2017/02/545e2-image2b2.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/545e2-image2b2.png)

Tüntessük el az Id mezőt és állítsunk be magyar nyelvű oszlopcimkéket, valamint az oszlopsorrendet is alakítsuk olvashatóbbá. 

 ```java
  grid.removeColumn("id");
```
 
 A BeanItemContainer datasource-szal rendelkező grideknél az oszlopokra a T típusú entitás (esetünkben Car) mezőivel hivatkozhatunk.
  
  Kérjük el a fejlécet és írjuk át az oszlopok neveit. 
    
```java   
    final Grid.HeaderRow headerRow = grid.getDefaultHeaderRow();
    headerRow.getCell("manufacturer").setText("Márka");
    headerRow.getCell("type").setText("Típus");
    headerRow.getCell("licencePlate").setText("Rendszám");
    headerRow.getCell("color").setText("Szín");
    headerRow.getCell("capacity").setText("Hengerűrtartalom");
    headerRow.getCell("dateOfManufacture").setText("Gyártás dátuma");
```   

Már csak a sorrendet kell módosítanunk, melyet a következőképpen tehetjük meg: 

```java
    grid.setColumnOrder("manufacturer", "type", "color", "capacity", "dateOfManufacture", "licencePlate"); 
```

**5, Service (Üzleti logikai) réteg** 

A megjelenítési és adatelérési rétegek közé létrehozunk egy új réteget, ez valósítja meg az alkalmazásunk logikáját.
 
 Készítsünk egy újabb package-et service néven. Majd itt hozzunk létre egy CarService interfacet. 
    
```java     
    public interface CarService {
    
        List<Car> findAll();
    
        Car save(Car car);
    
        void delete(Car car);
    
    }
```   

Három metódust definiálunk, amelyek az alapvető adatbázis műveleteinket írják le.
 
A CarUi osztályunkból távolítsuk ki a CarRepository interface használatát, és helyette injektáljuk a CarService interfacet. 
    
```java     
    -@Autowired
    -private CarRepository carRepository;
    
    +@Autowired
    +private CarService carService;
    
    -final BeanItemContainer<Car> carBeanItemContainer = new BeanItemContainer<>(Car.class, carRepository.findAll());
    +final BeanItemContainer<Car> carBeanItemContainer = new BeanItemContainer<>(Car.class, carService.findAll());
```    

Még el kell készítenünk a CarService implementációját, de előtte egy rövid kitérő, miért van szükségünk az interfacere és miért az interfacet injektáljuk. Szeparáció szempontjából hasznos, hisz a mögötte lévő implementáció könnyen cserélhető, így lazábban kapcsolt lesz a rendszerünk. A másik fontos dolog, a Spring az általunk írt, @Transactional-lel annotált osztályból egy proxy osztályt hoz létre, ami a metódusok hívása előtt és után megfuttatja a tranzakcióba foglaláshoz szükséges műveleteket(around advice). Ha az osztályon kívülről több metódust hívunk, akkor mindegyik külön tranzakcióba kerül, hisz az osztályba való behívás indítja és a metódus visszatérése zárja a tranzakciót, ahogy az alábbi ábrán is látható:

[![](https://javadevzed.files.wordpress.com/2017/02/b4eef-transaction.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/b4eef-transaction.png)

A service packageben hozzunk létre egy CarServiceImpl osztályt, amely megvalósítja a CarService interfacet. 
    
```java     
    @Service
    @Transactional
    public class CarServiceImpl implements CarService {
    
        @Autowired
        private CarRepository carRepository;
    
        @Override
        @Transactional(readOnly = true)
        public List<Car> findAll() {
            return carRepository.findAll();
        }
    
        @Override
        public Car save(final Car car) {
            return carRepository.save(car);
        }
    
        @Override
        public void delete(final Car car) {
            carRepository.delete(car);
        }
    
    }
```    

Ahogy látható, az osztályunk egyelőre csak a repository interfaceünket hívja, de itt valósíthatjuk meg az üzleti logikáinkat (pl: a hengerűrtartalomból kalkulálhatunk adó kategóriát...). Az egyetlen új dolog a @Service annotáció, mely auto detektálhatóvá teszi az osztályt a Spring classpath scanje számára, így automatikusan példányosodik és konfigurálódik. A @Transactional pedig a fent leírt módon gondoskodik a metódushívások atomivá tételéről. (A readonly=true property jelzi, hogy az adott tranzakcióban csak olvasás történik az adatbázisból) 

**6, Szerkesztés és mentés**

Tegyük a grid sorait szerkeszthetővé: 
    
```java    
    grid.setEditorEnabled(true);
```     

Dupla kattintással az adott sorra, a sor szerkeszthetővé válik.

[![](https://javadevzed.files.wordpress.com/2017/02/4f58f-image2b017.png?w=300) ](https://javadevzed.files.wordpress.com/2017/02/4f58f-image2b017.png)

Következő lépésként a mentést kell megírnunk.
 
Készítünk egy CommitHandlert, amit a jobb oldali Save gombra kötünk: 
    
```java    
    private FieldGroup.CommitHandler saveAction() {
            return new FieldGroup.CommitHandler() {
                @Override
                public void preCommit(FieldGroup.CommitEvent commitEvent) throws FieldGroup.CommitException {
    
                }
    
                @Override
                public void postCommit(FieldGroup.CommitEvent commitEvent) throws FieldGroup.CommitException {
                    BeanItem<Car> bi = (BeanItem<Car>) commitEvent.getFieldBinder().getItemDataSource();
                    carService.save(bi.getBean());
                }
            };
    }
```     

A Save gomb megnyomásakor kivesszük az adott rekordot a gridből, majd a serviceünk save metódusát meghívva elmentjük. 

```java  
grid.getEditorFieldGroup().addCommitHandler(saveAction());
``` 


Szeretnénk sorokat is felvinni. A grid fejlécébe felveszünk egy gombot, amellyel üres sorokat adhatunk a táblázatunkhoz. 

A carGrid metódus grid változóját emeljük ki osztályszintre. Hozzuk létre az addButtonToCarGridHeader metódust, melyet a carGrid metódusból hívunk meg. 
    
```java     
    private void addButtonToCarGridHeader() {
            Grid.HeaderRow extraHeader = grid.prependHeaderRow();
            extraHeader.join("manufacturer", "type", "color", "capacity", "dateOfManufacture", "licencePlate");
            HorizontalLayout buttonLayout = new HorizontalLayout();
            buttonLayout.addComponents(newCarButton());
            extraHeader.getCell("manufacturer").setComponent(buttonLayout);
    }
```     

A prependHeaderRow metódussal egy új fejléc sort adunk a gridhez, majd hozzáadjuk a newCarButton metódus által visszaadott gombot. 

Létrehozunk egy gombot, mely gombnyomásra példányosít egy új Car objektumot és beteszi a gridünk végére. 
    
```java      
    private Button newCarButton() {
            Button button = new Button();
            button.setIcon(FontAwesome.PLUS);
            button.setDescription("Új sor hozzáadása");
            button.addClickListener(event -> {
                Car car = new Car();
                grid.getContainerDataSource().addItem(car);
                grid.editItem(car);
            });
            return button;
    }
```    

Elindítva a programot, képesek leszünk új sorokat rögzíteni. Két problémánk maradt: a dátum mezőt töltve hibát kapunk, mivel a beírt String és a LocalDate közé nincs beállítva konverterünk. Valamint új rekord beszúrásánál az összes mezőbe a null felirat jelenik meg, ami csúnya.
 
A két probléma megoldását és a forráskódot megtaláljátok [githubon](https://github.com/zlaval/springvaadinsimple). 
