Az egyik leggyakoribb programhiba a null referencia ( _NullPointerException_ ), melyet akkor kapunk, ha egy változónk 
nem hivatkozik semmilyen objektumra és metódus hívást próbálunk végrehajtani rajta. Mindenki találkozott már vele és 
mindenki gyűlöli. Még a feltalálója, Tony Hoare is milliárt-dolláros hibának hívja. 

```java
Car car = null;
car.getAge();
```

A _getAge_ hívásánál a következő futási idejű hibát kapjuk: 

```text
Exception in thread "main" java.lang.NullPointerException at
com.zlrx.javadevzed.optional.NullPointerExceptionExample.main
(NullPointerExceptionExample.java:11)
```

A Java 8 bevezette az _Optional_ tároló osztályt, mely ezt a problémát próbálja kezelni. 
Az Optional jelölhet egy értéket, vagy az érték hiányát. Az Optional immutable. 
    
```java    
String something = null;
Optional<String> string = Optional.ofNullable(something);
String value = string.orElse("default value");
System.out.println(value);
```    

A példában egy null hivatkozású Stringből állítunk elő Optionalt az _ofNullable_ statikus metódussal. 
Amikor szükségünk van az értékre, az Optionaltől elkérjük, illetve megadunk egy alapértéket, amelyet akkor kapunk vissza, 
ha az _Optional_ üres. Megvizsgálhatjuk, hogy az érték jelen van vagy hiányzik: 

```java
if (string.isPresent()) {
   //do some callculation
}
``` 
 
_Consumer_ segítségével megadhatjuk, mi történjen ha az érték jelen van. 
    
```java    
string.ifPresent(System.out::println);
```    

Mikor érdemes használni, és mikor nem? 

Leginkább publikus metódusok visszatérési értékeként használható, amikor a metódus üres értékel (null) is visszatérhet, 
így elkerülheti a hívó -aki nem tudja hogy null referenciát is kaphat - hogy a kihagyott null vizsgálat miatt NullPointerExceptiont kapjon.
Ezért ne használjunk null-t privát scopeon kívül, de érdemes kerülni az Optional túlhasználatát is. 

Mikor ne használjuk: 

  * Belső privát metódusoknál ne használjuk ha nem muszáj, növeli a komplexitást.
  * Ne használjuk osztályváltozóként, mivel az Optional nem szerializálható.
  * Soha ne használjuk metódus bemenő paramétereként. A hívó felet rákényszerítjük az érték becsomagolására, mely kényelmetlen lehet, illetve maga az Optional is lehet null, így dupla ellenőrzést kell végrehajtanunk.
  * Csak szimpla objektumok becsomagolására használjuk, ne használjuk például gyűjteményekkel. Gyűjtemény típusú visszatérési értéknél Optional és null helyett használjunk üres collectiont.

Pár **_rossz_** példa a fenti pontok alapján: 
    
```java    
private void methodWithOptionalParamMustCheckTwice(Optional<Car> carMaybePresent) {
  if (Objects.nonNull(carMaybePresent)) {
    if (carMaybePresent.isPresent()) {
      Car car = carMaybePresent.get();
      //Do some logic
    }
  }
}

public void valueMustWrapToCallMethodWithOptionalParam() {
  Car car = new Car();
  Optional<Car> carOptional = Optional.ofNullable(car);
  methodWithOptionalParamMustCheckTwice(carOptional);
}

public Optional<List<String>> collectionAsOptional() {
  List<String> strings = null;
  Optional<List<String>> nullList = Optional.ofNullable(strings);
  return nullList;
  //Never ever do this, or return null. Return with empty collection instead.
}
```    

És egy példa osztály, ami megfelelően alkalmazza az Optionalt: 
    
```java    
public class CarTuningApiExample {

  private CarDbSimulator repository = new CarDbSimulator();

  public Optional<Car> tuning(Car car) {
    if (car != null) {
      Car tuningCar = updateEngine(car);
      return Optional.ofNullable(tuningCar);
    }
    return Optional.empty();
  }

  private Car updateEngine(Car car) {
    Car tunable = refreshFromDb(car);
    if (tunable != null) {
      //make some tuning
      tunable.setHorsePower(300);
    }
    return tunable;
  }

  private Car refreshFromDb(Car car) {
    return repository.findCarById(car.getId());
  }

  class CarDbSimulator {
    Car findCarById(long id) {
      Random random = new Random();
      if (random.nextBoolean()) {
        return new Car("Tesla", 1);
      }
      return null;
    }
  }

}
```    

Az adatbázis szimulátor véletlenszerűen ad vissza Car objektumot vagy null-t. A privát metódusok a Car objektummal dolgoznak, 
hisz nagy overhead lenne ki-be csomagolni az Optionalokat minden művelethez. Az api használója a publikus metóduson keresztül 
már becsomagolva kapja az objektumot, így elkerülheti a null referenciából eredő hibákat. 

Optional létrehozása háromféleképpen történhet: 
    
```java    
Optional.ofNullable(maybeNull);
Optional.of(neverNull);
Optional.empty();
```    

Az _ofNullable_ bemenő paramétere lehet érték vagy null is. Null esetében egy üres Optional jön létre. 
Az _of_ metódus _NullpointerExceptiont_ dob, ha null referenciát kap. Az _empty_ pedig egy üres Optionalt hoz létre. 

Adatok elkérése Optionaltől: 
    
```java   
Optional<String> value = Optional.of("hello");
value.get();
value.orElse("world");
value.orElseGet(() -> "hi");
value.orElseThrow(() ->
        new IllegalArgumentException("Empty value is illegal here."));
```    

A _get_ metódussal elkérjük az értéket, mely ha üres _NoSuchElementExceptiont_ kapunk. Az _orElse_ a defaultként megadott értéket 
adja vissza, hasonlóan az _orElseGet_-hez, melynél a _Supplier_ által előállított értéket kapjuk meg. Az _orElseThrow_ pedig az 
általunk definiált kivételt dobja ha hiányzik az érték. 
    
```java    
Optional<String> name = Optional.of("Laura");
name.filter(val -> val.length() == 5);

Optional<Integer> nameLength = name.map(String::length);
name.flatMap(str -> str == null ? nameLength : Optional.of(str.length()));

Optional<Integer> sumOfChars = name.filter(val -> val
        .length() == 5)
        .map(String::length)
        .flatMap(num -> num < 1 ? Optional.empty() : Optional.of(num));
```    

A _filter_ visszaadja az adott Optionalt, ha teljesül a Predicate feltétele, egyébként üres Optionallel tér vissza. 
A _map_ átkonvertálja a T típusú értéket U típusúvá a megadott Function alapján, majd Optionalbe csomagolja. 
A _flatMap_ ugynúgy működik mint a map, de a funkció már meglévő Optionalt használ visszatérési értékként. 
A műveleteket természetesen láncolhatjuk egymás után. 

A teljes forrás elérhető [GitHubon](https://github.com/zlaval/Optional)
