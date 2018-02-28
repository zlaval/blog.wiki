A SOLID egy betűszó, mely az objektumorientált programozás öt alapelvének kezdőbetűjéből áll. 
Ezeket az elveket betartva könnyebben karbantartható rendszereket fejleszthetünk.
_A példák a könnyű átláthatóság miatt nem mindig követik a java szabványokat._ 

**Single Responsibility / Egy felelősség:** 

Egy osztálynak egy és csakis egy feladata lehet. Csak egy oka lehet hogy megváltozzon. 
Nézzük meg mit jelent ez a gyakorlatban. 

Legyen egy Employee osztályunk, mely az alkalmazottakat írja le. 
    
```java  
public class Employee {
    String name;
    int wagePerHour;

    public Employee(String name, int wagePerHour) {
        this.name = name;
        this.wagePerHour = wagePerHour;
    }
}
```      

Valamint egy SalaryCalculator osztályunk, mely kiszámolja az alkalmazott havi bérét. 
    
```java     
public class SalaryCalculator {

    private final Employee employee;

    public SalaryCalculator(Employee employee) {
        this.employee = employee;
    }

    private int calculateMonthlySalary() {
        return employee.wagePerHour * 8 * 20;
    }

    public void reportSalary() {
        System.out.println(String.format("%s havi bére %d HUF", employee.name, calculateMonthlySalary()));
    }

}
```      

Mi a probléma? A SalaryCalculator nem csak kiszámolja, hanem riportot is készít a havi bérről. 
Képzeljük el, ha később pdf vagy xml riportot is szeretnénk előállítani. 
Módosítanunk kell az osztályt, pedig a bérszámítás módja nem is változik. 
Lehet hogy a régi riport is kell. A megoldás a felelősségi körök elkülönítése. 
Távolítsuk el a reportSalary() metódust a SalaryCalculator osztályból, 
majd hozzuk létre a SalaryReporter interfacet és egy implementációját. 
    
```java     
public interface SalaryReporter {
    void report();
}
public class StdoSalaryReporter implements SalaryReporter {

    private final SalaryCalculator salaryCalculator;

    public StdoSalaryReporter(SalaryCalculator salaryCalculator) {
        this.salaryCalculator = salaryCalculator;
    }

    @Override
    public void report() {
        System.out.println(salaryCalculator.calculateMonthlySalary() + " HUF/hónap");
    }
}
```      

Mint látható az implementációnk a standard outputra írja az eredményt, de bármikor implementálhatunk pdf formátumot előállító riportoló osztályt. 

Állítsunk elő egy riportot: 
    
```java     
public static void main(String[] args) {
        Employee e = new Employee("Conan a barkács", 3000);
        SalaryCalculator sc = new SalaryCalculator(e);
        SalaryReporter sr = new StdoSalaryReporter(sc);
        sr.report();
}
```      

Elkülönítettük a felelősségi köröket és könyen módosíthatóvá/cserélhetővé tettük a rendszerünk komponenseit. 

**Open-close / Nyilt-zárt:** 

A szoftver komponenseknek nyitottnak kell lenniük kiterjesztésre, de zártnak a módosításra. 
Tehát ha új viselkedéssel szeretnénk egyik osztályunkat felvértezni, nem az eredeti osztályunkat módosítjuk, 
hanem egy leszármazott osztályt hozunk létre és itt addjuk hozzá vagy írjuk felül a kívánt logikát. 
Nézzünk egy példát. 

Adott Car osztály: 
    
```java     
public class Car {
    public String manufacturer;
    public CarType carType;

    public Car(String manufacturer, CarType carType) {
        this.manufacturer = manufacturer;
        this.carType = carType;
    }

    public enum CarType {
        SportCar, Limousine, Cabrio
    }
}
 ```     

Szeretnénk kiszámolni, mekkora autóadót kell fizetni, erre létrehozzuk a CarTaxCalculator osztályt: 
    
```java     
public class CarTaxCalculator {

    private final Car car;

    CarTaxCalculator(Car car) {
        this.car = car;
    }

    public int calculateTax() {
        switch (car.carType) {
            case Cabrio:
                return 1000;
            case Limousine:
                return 2000;
            case SportCar:
                return 3000;
            default:
                return 0;
        }
    }
}
 ```     

Mi történik ha bejön egy új típus, például városi terepjáró? 
Új case esetet kell felvennünk. Ezzel sértjük a nyilt-zárt elvet. 
Alakítsuk át a programunkat úgy, hogy könnyen bővíthető legyen. 

Ehhez átlakítjuk a CarTaxCalculator osztályt: 
    
```java     
public abstract class TaxCalculator {

    protected final Car car;

    public TaxCalculator(Car car) {
        this.car = car;
    }

    public abstract int calculateTax();

    public Car getCar() {
        return car;
    }
}
```      

Létrehoztunk egy abstract osztályt, mely paraméterként kap egy Car objektumot és egy abstract calculateTax metódusa van. 
Az egyes típusokhoz így már létre lehet hozni a megfelelő calculátort.
Ehhez nem kell a régebbi kódjainkat módosítani, hisz enélkül is bővíthetjük a rendszert. 
    
```java     
public class SportCarTaxCalculator extends TaxCalculator {

    public SportCarTaxCalculator(Car car) {
        super(car);
    }

    @Override
    public int calculateTax() {
        return 3000;
    }
}

public class LimousineTaxCalculator extends TaxCalculator {

    public LimousineTaxCalculator(Car car) {
        super(car);
    }

    @Override
    public int calculateTax() {
        return 2000;
    }
}
```      

Próbáljuk ki: 
    
```java     
Car mustang= new Car("Mustang", Car.CarType.SportCar);
TaxCalculator sportCarTaxCalculator = new SportCarTaxCalculator(mustang);

Car limousin = new Car("Lincoln", Car.CarType.Limousine);
TaxCalculator limousineTaxCalculator = new LimousineTaxCalculator(limousin);

List<TaxCalculator> taxCalculators = new ArrayList<>();
taxCalculators.add(sportCarTaxCalculator);
taxCalculators.add(limousineTaxCalculator);

for (TaxCalculator tc : taxCalculators) {
   System.out.println(tc.getCar().manufacturer + " adója: " + tc.calculateTax() + " HUF");
}
```      

**Liskov substitution / Liskov helyettesítés:** 

Ha S altípusa T-nek, akkor egy T típusú objektum helyettesíthető S típussal anélkül, 
hogy megváltozna a program helyessége. Magyarul egy osztály legyen helyettesíthető a leszármazott osztályával anélkül, 
hogy a szoftver helyes működése megváltozna. 

Nézzük meg Uncle Bob példáját: 
    
```java     
public class Rectangle {
    int width;
    int hight;
    //getters and setters
}

public class Square extends Rectangle {

    @Override
    public void setWidth(int width) {
        super.setWidth(width);
        super.setHight(width);
    }

    @Override
    public void setHight(int hight) {
        super.setHight(hight);
        super.setWidth(hight);
    }
}

public class AreaCalculator {

    public int calculateArea(Rectangle rectangle) {
        return rectangle.getHight() * rectangle.getWidth();
    }
}
```      

Adott Rectangle (téglalap) osztályunk, melynek két mezője a matematikából ismert szélesség és magasság.
A Square (téglalap) ennek egy leszármazotja. Matematikában a négyzet egy olyan speciális téglalap, melynek magassága és szélessége egyenlő.
Eszerint felülírjuk a settereket, ha valamelyiket átállítjuk, akkor a másik is változzon. 
A harmadik osztályunk az AreaCalculator, mely egy Rectangle objektumot vár bemenő paraméterként és a területével tér vissza.
Látszólag teljesen jól működik, azt az eredményt kapjuk vissza amit vártunk: 
    
```java     
public static void main(String[] args) {
        AreaCalculator areaCalculator = new AreaCalculator();

        Rectangle rectangle = new Rectangle();
        rectangle.setHight(10);
        rectangle.setWidth(5);
        areaCalculator.calculateArea(rectangle);//50

        Square square = new Square();
        square.setWidth(5);
        areaCalculator.calculateArea(square);//25
}
```      

Próbáljuk most helyettesíteni a Rectangle objektumot Square objektummal: 
    
```java     
public static void main(String[] args) {
        AreaCalculator areaCalculator = new AreaCalculator();

        Rectangle substitute = new Square();
        substitute.setHight(10);
        substitute.setWidth(5);
        areaCalculator.calculateArea(substitute);//25
}
```      

Az eredmény 25 lesz, pedig beállítottuk 10-re a magasságot és 5-re a szélességet, így 50-et várnánk eredményül.
Hiába leszármazottja Square Rectangle-nek, nem helyettesíthetik egymás anélkül hogy a rendszer helyessége ne sérülne.
A megoldás megtalálható [githubon](https://github.com/zlaval/SOLID/tree/master/src/com/zlrx/solid/lsp/solve).

**Interface segregation / Interface szétválasztás:** 

A kliensre nem szabad ráerőltetni az olyan metódustól való függőséget, amit nem használ. 
Több kliens specifikus interface jobb mint egy általános. 
    
```java     
public interface Animal {
    void setName();
    void run();
    void fly();
    void swim();
}

public class Bird implements Animal {

    @Override
    public void setName() {
        //implementáció
    }

    @Override
    public void run() {
        //implementáció
    }

    @Override
    public void fly() {
        //implementáció
    }

    @Override
    public void swim() {
        throw new UnsupportedOperationException();
    }
}

public class Fish implements Animal {
    @Override
    public void setName() {
        //implementáció
    }

    @Override
    public void run() {
        throw new UnsupportedOperationException();
    }

    @Override
    public void fly() {
        throw new UnsupportedOperationException();
    }

    @Override
    public void swim() {
        //implementáció
    }
}
```      

Az Animal interfaceünk minden mozgásformát támogat, viszont a konkrét implementációknál nem minden esetben lesz rá szükségünk.
Az ilyen interfaceket érdemes szétválasztani. 
    
```java     
public interface Animal {
    void setName();
}
public interface Flyable {
    void fly();
}
public interface Swimmable {
    void swim();
}
public interface Walkable {
    void walk();
}

public class Bird implements Animal, Flyable, Walkable {
    @Override
    public void setName() {
        //implementáció
    }

    @Override
    public void fly() {
        //implementáció
    }

    @Override
    public void walk() {
        //implementáció
    }
}

public class Fish implements Animal, Swimmable {
    @Override
    public void setName() {
        //implementáció
    }

    @Override
    public void swim() {
        //implementáció
    }
}
```      

A mozgásformákat külön interfacebe szerveztük ki, így minden kliens csak azt implementálja, amire szüksége van.

**Dependency Inversion / Függőség megfordítása:** 

A komponenseknek az absztrakciótól kell függeni, nem a konkrét implementációtól. 
Ez az elv segít lazán kapcsoltan tartani a rendszert. 

A példához a [korábban](https://github.com/zlaval/blog/wiki/Spring-Boot,-egyszer%C5%B1-webalkalmaz%C3%A1s-l%C3%A9trehoz%C3%A1sa) 
megismert Controller - Service - Repository struktúrát használjuk. 
    
```java     
public class Controller {
    List<String> getUsersName() {
        Service service = new Service();
        return service.loadUsersNameFromDb();
    }
}
public class Service {
    List<String> loadUsersNameFromDb() {
        Repository repository = new Repository();
        return repository.loadUsersName();
    }
}
public class Repository {
    List<String> loadUsersName() {
        return new ArrayList<>();
    }
}
```      

Az osztályok erősen függenenk egymástól, saját maguk hozzák létre a szükséges példányokat. 
Az egyes komponensek, rétegek nehezen cserélhetőek.
Képzeljük el, ha egy újfajta adatbázist szeretnénk bevezetni, melyet teljesen más sciptekkel használunk,
vagy egy régebbi csomag nem támogatottá válik és le kell cserélnünk. 
A megoldás, hogy absztrakciókat készítünk, és az függőségek a konkrét típust kívülről kapják (contructor, setter) 
Az osztályaink így csak az absztrakciótól függenek. 

Hozzuk létre az absztrakciós réteget: 
    
```java     
public interface Repository {
    List<String> loadUsersName();
}
public interface Service {
    List<String> loadUsersNameFromDb();
}
```      

Ezt követően a Contollerünk a Service absztrakciójától függ, a Service pedig a Repositorytól: 
    
```java     
public class Controller {

    private final Service service;

    public Controller(Service service) {
        this.service = service;
    }

    List<String> getUsersName() {
        return service.loadUsersNameFromDb();
    }
}

public class ServiceImpl implements Service {

    private final Repository repository;

    public ServiceImpl(Repository repository) {
        this.repository = repository;
    }

    @Override
    public List<String> loadUsersNameFromDb() {
        return repository.loadUsersName();
    }
}

public class RepostioryImpl implements Repository {
    @Override
    public List<String> loadUsersName() {
        ArrayList<String> queryResult = new ArrayList<>();
        queryResult.add("Erik");
        queryResult.add("Alex");
        return queryResult;
    }
}
```      

Az egyes osztályok a konstruktorukon keresztül kapják meg a függőségeiket. Példányosítsunk egy Controllert: 
    
```java     
public static void main(String[] args) {
        Repository repository = new RepostioryImpl();
        Service service = new ServiceImpl(repository);
        Controller controller = new Controller(service);
        controller.getUsersName().forEach(System.out::println);
}
```      

Egy kicsit nehézkesnek tűnhet, de szerencsére sok Dependency Injection megoldás létezik, melyek elvégzik ezt helyettünk.
(Spring, Guice) A SOLID elvek persze nem jelentenek univerzális megoldást mindenre,
de jó kiindulópont egy rendszer felépítésének megtervezésekor. 

A forrás letölthető [innen](https://github.com/zlaval/SOLID).
