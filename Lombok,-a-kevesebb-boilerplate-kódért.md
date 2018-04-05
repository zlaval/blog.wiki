A Lombok segít szebbé varázsolni a kódot a kötelezően megírandó részek kiváltásával. 
Nem kell többé setterekkel és getterekkel bajlódnunk vagy buildert írnunk. 
Ezt és sok más tipikus feladatot megvalósít helyettünk néhány annotáció segítségével. 
Nézzük meg a főbb képességeit. 

Hozzunk létre egy új Gradle projectet, majd adjuk hozzá a 
_build.gradle_ fájlhoz a lombok függőséget.
 
```groovy
dependencies { 
    compile group: 'org.projectlombok', name: 'lombok', version: '1.16.14' 
}
``` 
 
Mielőtt nekiállunk kódot írni, telepíteni kell a Lombok plugint és beállítani az annotáció feldolgozást. 
_File- >Setting->Plugins->Browse repositories_ útvonalon megnyíló ablakban keressünk rá a Lombok pluginra, majd telepítsük.

![picture alt](https://github.com/zlaval/blog/blob/master/img/lombok1.png "diagram") 

A telepítés után kapcsoljuk be az annotáció feldolgozást.

![picture alt](https://github.com/zlaval/blog/blob/master/img/lombok2.png "diagram")

A fejlesztőkörnyezet kész.
 
 **@Getter** és **@Setter** az osztályok mezőinek lekérő és beállító metódusait generálja automatikusan.
Az annotáció lehet osztály szintű, ilyenkor minden mezőhöz generálódik getter/setter (final mezőknél setter természetesen nem), 
illetve lehet mező szintű, ilyenkor csak az adott mezőhöz.
Létrehozunk egy Person osztályt, melyet átalakítunk Lombok annotációkkal. 
    
```java  
class Person {
    private String name;
    private int age;

    public String getName() {
        return this.name;
    }

    public int getAge() {
        return this.age;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```     

Átalakítás után a következő eredményt kapjuk: 
    
```java    
@Getter
@Setter
class Person {
    private String name;
    private int age;
}
 ```   

Látszik, mennyivel rövidebb és átláthatóbb kódot kaptunk. Próbáljuk ki a generált getter és setter metódusokat.
 
```java
public static void main(String[] args) {
    Person person = new Person();
    person.setName("Erik");
    person.setAge(4);
}
``` 
 
Gyakran felülírjuk az osztályok toString() metódusát, mivel így könyebben olvasható kimenetet kapunk.
Általában az osztály mezőinek nevét és értékét fűzzük össze. Minél több mezőből áll egy osztály, 
annál hosszadalmasabb feladat megírni a toString metódust. 
    
```java    
public String toString() {
        return "com.zlrx.javadevzed.lombok.Person(" +
                "name=" + this.getName() + ", age="
                + this.getAge() + ")";
}
```    

A **@ToString** annotáció segítségével a metódus automatikusan létrejön. 
Természetesen megadhatjuk, mely mezőket szeretnénk használni, illetve a mező neveket is szeretnénk-e látni
 és még sok mást is paraméterezhetünk. 
    
```java    
@Getter
@Setter
@ToString
class Person {
    private String name;
    private int age;
}
```    

Ha kiíratjuk ( _System.out.println(person)_ ) az Erik névvel rendelkező person objektumot, 
a következő kimenetet kapjuk: 

```text
Person(name=Erik, age=4)
```
 
Amikor a default, paraméter nélküli konstruktor nem megfelelő, paraméterezett konstruktorokat írunk. 
A Lombok három megoldást támogat konstuktor generálásra. **@NoArgsConstructor, @RequiredArgsConstructor** 
és **@AllArgsConstructor.** A _NoArgsConstructor_ paraméter nélküli konstruktort hoz létre, 
amennyiben nincs final mező az osztályban, egyébként fordítási hibát kapunk. Az _AllArgsConstructor_ egy minden mezőt 
tartalmazó konstruktort hoz létre, valamint a _@NotNull_ annotációval ellátott mezőknél null érték vizsgálatot is beilleszt.
 A _RequiredArgsConstructor ****_ annotáció a final és _@NotNull_ -lal annotált mezőkből hozza létre a konstruktort. 
    
```java    
@RequiredArgsConstructor
class Person {
    private final String name;
    private int age;
}
```

Az annotáció a következő konstruktort hozza létre: 
    
```java    
public Person(String name) {
     this.name = name;
}
 ```   

Használhatjuk is az új konstruktorunkat. 
    
```java    
Person person = new Person("Erik");
```   

Az **@EqualsAndHashCode** annotáció létrehozza a felülírt equals és hashcode metódusokat a választott mezőkkel. 
(Az equals és hashcode megvalósításának követelményeit és buktatóit külön cikkben részletesen megnézzük).
 
A teljes Person osztályunk így néz ki: 

Lombokkal: 
    
```java    
@Getter
@Setter
@ToString
@RequiredArgsConstructor
@EqualsAndHashCode
class Person {
    private final String name;
    private int age;
}
```    

és Lombok nélkül: 

```java
class Person {
    private final String name;
    private int age;
 
    public Person(String name) {
        this.name = name;
    }
 
    public String getName() {
        return this.name;
    }
 
    public int getAge() {
        return this.age;
    }
 
    public void setAge(int age) {
        this.age = age;
    }
 
    public boolean equals(Object o) {
        if (o == this) return true;
        if (!(o instanceof Person)) return false;
        final Person other = (Person) o;
        if (!other.canEqual((Object) this)) return false;
        final Object thisName = this.getName();
        final Object otherName = other.getName();
        if (thisName == null ? otherName != null :
                !thisName.equals(otherName)) return false;
        if (this.getAge() != other.getAge()) return false;
        return true;
    }
 
    public int hashCode() {
        final int PRIME = 59;
        int result = 1;
        final Object name = this.getName();
        result = result * PRIME + (name == null ? 43 :
                name.hashCode());
        result = result * PRIME + this.getAge();
        return result;
    }
 
    protected boolean canEqual(Object other) {
        return other instanceof Person;
    }
 
   public String toString() {
        return "com.zlrx.javadevzed.lombok.Person(" +
                "name=" + this.getName() + ", age="
                + this.getAge() + ")";
    }
}
``` 
 
A lombok annotációkkal ellátott osztály bármikor 'delombok'-olható.
A fenti kód is delombok álltal generált. _(IntelliJ-ben: jobb klikk- >refactor->delombok)_ 

A fenti öt annotáció által előállított metódusok annyira általánosak, hogy külön annotációt kaptak. 
A **@Data** egyenértékű a @Getter, @Setter, @ToString, @RequiredArgsConstructor és@EqualsAndHashCode 
annotációk összességével. Módosítjuk a Person osztályt. 
    
```java    
@Data
class Person {
    private final String name;
    private int age;
}
```    

Jó tervezés a csak értékek tárolására használt osztályaink immutable-é tétele (módosíthatatlan). 
Ezeket _value class_ -oknak hívjuk. Könnyen használhatóak akár párhuzamos számításoknál, 
hisz nem kell félnünk a szálak módosítása miatt létrejövő esetleges adat inkonzisztenciától. 
A **@Value** annotációval hozhatunk létre ilyen osztályt. 
    
```java    
@Value
public class Car {
    String name;
    Integer age;
}
 ```   

Mely megfelel a következő osztálynak: 

```java
public class Car {
    private final String name;
    private final Integer age;
 
    public Car(String name, Integer age) {
        this.name = name;
        this.age = age;
    }
 
    public String getName() {
        return this.name;
    }
 
    public Integer getAge() {
        return this.age;
    }
 
    public boolean equals(Object o) {
        if (o == this) return true;
        if (!(o instanceof Car)) return false;
        final Car other = (Car) o;
        final Object thisName = this.getName();
        final Object otheName = other.getName();
        if (thisName == null ? otheName != null :
               !thisName.equals(otheName)) return false;
        final Object thisAge = this.getAge();
        final Object otherAge = other.getAge();
        if (thisAge == null ? otherAge != null :
               !thisAge.equals(otherAge)) return false;
        return true;
    }
 
    public int hashCode() {
        final int PRIME = 59;
        int result = 1;
        final Object name = this.getName();
        result = result * PRIME + (name == null ? 43 :
              name.hashCode());
        final Object age = this.getAge();
        result = result * PRIME + (age == null ? 43 :
              age.hashCode());
        return result;
    }
 
    public String toString() {
        return "com.zlrx.javadevzed.lombok.Car" +
                "(name=" + this.getName() + "," +
                " age=" + this.getAge() + ")";
    }
}
```

Gyakran az adattároló osztályok építő mintát használnak az objektum létrehozására, 
mely elfedi a túl sok paramétert tartalmazó konstruktort és helyette láncolható mező setterekkel állítja be a szükséges értékeket.
Bár az építő használata kényelmes, az elkészítése hosszú idő. 
A **@Builder** annotáció azonban elvégzi helyettünk a munka ezen részét.
Természetesen ez az annotáció is paraméterezhető. 
  
Alakítsuk át a következő osztályt Lombokkal
 
```java
public class Home {
    private final String address;
    private final Integer roomNumber;
    private final Double squareMeter;
    private final boolean storey
    private final Integer price;
 
    Home(String address, Integer roomNumber, Double squareMeter,
         boolean storey, Integer price) {
        this.address = address;
        this.roomNumber = roomNumber;
        this.squareMeter = squareMeter;
        this.storey = storey;
        this.price = price;
    }
 
    public static HomeBuilder builder() {
        return new HomeBuilder();
    }
 
    public static class HomeBuilder {
        private String address;
        private Integer roomNumber;
        private Double squareMeter;
        private boolean storey;
        private Integer price;
 
        HomeBuilder() {
        }
 
        public Home.HomeBuilder address(String address) {
            this.address = address;
            return this;
        }
 
        public Home.HomeBuilder roomNumber(Integer roomNumber) {
            this.roomNumber = roomNumber;
            return this;
        }
 
        public Home.HomeBuilder squareMeter(Double squareMeter) {
            this.squareMeter = squareMeter;
            return this;
        }
 
        public Home.HomeBuilder storey(boolean storey) {
            this.storey = storey;
            return this;
        }
 
        public Home.HomeBuilder price(Integer price) {
            this.price = price;
            return this;
        }
 
        public Home build() {
            return new Home(address, roomNumber, squareMeter, storey, price);
        }
 
        public String toString() {
            return "com.zlrx.javadevzed.lombok.Home.HomeBuilder"
                    +"(address=" + this.address + ", roomNumber="
                    + this.roomNumber + ", squareMeter="
                    + this.squareMeter + ", storey=" + this.storey
                    + ", price=" + this.price + ")";
        }
    }
}
```  
  
Az eredmény: 
    
```java    
@Builder
public class Home {
    private String address;
    private Integer roomNumber;
    private Double squareMeter;
    private boolean storey;
    private Integer price;
}
```    

A következőképpen építhetjük fel az objektumokat: 
    
```java    
Home home = Home.builder()
            .address("Budapest")
            .price(10_000_000)
            .roomNumber(1)
            .squareMeter(30.6)
            .storey(false).build();
```    

Éles szoftver elképzelhetetlen logolás nélkül. 
A **@Log** annotáció egy statikus loggert ad az osztályunkhoz. 
Az annotációnak több változata is létezik, attól függően, milyen logger implementációt szeretnénk haszánlni. 
Bővebb leírás [itt](https://projectlombok.org/features/Log.html) található. 
    
```java    
@Log
public class LogExample {
    public void logMethod() {
        log.info("LogExample.logMethod() is called!");
    }
}
```    

Melynek kimenete: 

```text
márc. 18, 2017 1:29:12 DU com.zlrx.javadevzed.lombok.LogExample logMethod
INFO: LogExample.logMethod() is called!
```

**@SneakyThrows** segítségével checked exception-öket dobhatunk anélkül, hogy deklarálnánk a metódus throws fejében.
 
**@Synchronized** segítségével a metódustörzset foglalhatjuk synchronized blokkba. 
 
A **val** segítségével típus megadás nélkül hozhatunk létre final lokális változót.
 A típus az inicializált objektum alapján kerül felderítésre. 
    
```java    
val me = new Person("Zalan");
```    

A péda forráskód elérhető [GitHubon ](https://github.com/zlaval/LombokFunctionality)

További éles és béta funkciókról [itt](https://projectlombok.org/features/) olvashattok.
