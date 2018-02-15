A Java 8 egyik legnagyobb újdonsága a _Stream_ , amellyel gyűjteményeken (listák, setek..) 
hajthatunk végre különböző műveleteket deklaratívan. Az iteráció a leggyakrabban használt művelet a 
gyűjteményeken és közben utasítások végrehajtása az elemein. Ebben a streamek sokat segíthetnek ha jól használjuk őket. 
Egy stream lehet egy szálon futó vagy párhuzamos és tartalmazhat köztes (intermediate) és záró (terminal) műveleteket.
A záróműveletek a láncolt műveletek futásának eredményét állítják elő. A köztes műveletek pedig a streamet adják vissza, 
így egymás után tudjuk láncolni a műveleteket (pipeline). A stream műveletek csak akkor futnak le, 
ha a záróművelet hívódik. Ezután a stream lezárul, nem használható fel újra. 
Egy stream létrehozása elég egyszerű: Collection.stream(). 

Nézzünk egy egyszerű pédát. 
Adott egy lista, mely 0-tól 9-ig tartalmazza a számokat. A célunk egy új lista előállítása, mely az 
számokat tartalmazó listában lévő elemekből válogatja ki a páros számokat. Ezt stream nélkül így csinálnák: 
    
```java
private void oldStyleListFilter() {
    List<Integer> filterable = getIntegers();
    List<Integer> filtered = new ArrayList<>();
    for (Integer element : filterable) {
        if (element % 2 == 0) {
            filtered.add(element);
        }
    }
}
```        

Most nézzük meg, hogy tudjuk megoldani streammel: 
    
```java    
private void streamListFilter() {
    List<Integer> filterable = getIntegers();
    List<Integer> filtered =
    filterable.stream()
       .filter(e -> e % 2 == 0)
       .collect(Collectors.toList());
}
```   

Láthatjuk hogy mennyivel rövidebb és olvashatóbb a kód. 
A filterable kollekcióból létrehozzuk a streamet (mely egy view a filterable listára, 
a műveletek nem befolyásolják az eredeti listát). A streamet a filter művelet leválogatja az általunk definiált 
Predicate alapján, majd a collector 
egy új collection-be visszaadja az eredményt. A Collectors osztály tartalmazza a legtöbbet használt kollektorokat. 

Nézzük meg a stream által használt legáltalánosabb műveleteket. A példa gyűjteményünk a következő: 
    
 ```java   
private List<String> testStringData() {
    List<String> strings = new ArrayList<>();
    strings.add("foo");
    strings.add("bar");
    strings.add("home");
    strings.add("sworld");
    strings.add("play");
    strings.add("animal");
    strings.add("sworld");
    strings.add("car");
    strings.add("sun");
    strings.add("java");
    return strings;
}
  ```  

**forEach** 

Záró művelet, mely minden elemen végrehajtja a paraméterként kapott műveletet. 
    
```java    
testData.stream().forEach(System.out::println);
  ```  

Kiírja a lista elemeit a beillesztés sorrendjében: foo, bar, home, sworld... 

**count** 

Záró művelet, mely megadja a stream pipeline végén az elemek számát. 
    
 ```java   
testData.stream().count(); //=10
  ```  

**filter** 

Intermediate művelet, mely a paraméterként kapott Predicate alapján kiválasztja a feltételnek megfelelő elemeket. 

```java
testData.stream()
    .filter(str -> str.length() == 3)
    .collect(Collectors.toList()) 
```

Kiválasztjuk a pontosan három betű hosszúságú listaelemeket, és a collect terminális művelettel egy új listát hozunk létre belőlük. 
Az eredmény: [foo, bar, car, sun] 

**sort** Intermediate művelet, mely rendezi a stream elemeit a kapott Comparator alapján, vagy ennek hiányában az elemek 
természetes sorrendjét állítja elő. 

```java
testData.stream()
    .sorted()
    .forEach(System.out::println);
 
testData.stream()
    .sorted((a, b) -> b.compareTo(a))
    .forEach(System.out::println);
```

Az első stream az elemeket természetes sorrendbe rendezi. Stringeknél ez az ABC sorrend. 
A második stream a paraméterként kapott comparator arapján fordított abc sorrendbe rendezi az elemeket 
(az ehhez hasonló, gyarkan használt műveletek elő vannak készítve, pl a 2. sor comparatora helyettesíthető a 
Comparator.reverseOrder() függvényhívással) 

**map** 

Intermediate művelet, mely a gyűjtemény elemekből az átadott Function alapján előállítja a kimeneti objektumokat.
A kimeneti objektum típusa az átadott Function eredményének típusától függ. A pédában String típusú objektumokból előállítjuk
a Word típusú objektumokat. Készítünk egy Word nevű osztályt: 
    
```java    
class Word {
  String name;

  Word(String name) {
      this.name = name;
  }

  @Override
  public String toString() {
      return "Szó: " + name;
  }
}
  ```  

A Stringeket tartalmazó lista minden elemből készítünk egy Word objektumot, majd forEach-el kiiratjuk őket: 

```java
testData.stream()
        .map(str -> new Word(str))
        .forEach(System.out::println);
```

Az eredmény: 
    
```text    
Szó: foo
Szó: bar
Szó: home
Szó: sworld
Szó: play
Szó: animal
Szó: sworld
Szó: car
Szó: sun
Szó: java
 ```   

**flatMap** 

A map műveletnél egy elemből egy másik objektumot állítottunk elő, de van olyan helyzet, amikor egy elemből több 
objektumot szeretnénk előállítani. Ebben lesz segítségünkre a flatMap művelet. Vegyünk egy Person osztályt, mely tartalmazza 
az adott személy nevét, és egy listát a telefonszámaival. Szeretnénk kilistázni a telefonszámokat. 
    
```java    
class Person {
    String name;
    List<String> phoneNumbers;
}
 ```   

A people lista tartalmazza a Person objektumokat. A flatMap művelettel a személyhez tartozó phoneNumbers listákból streamet
készítünk és 'kisimítjuk', vagyis az n darab listánkból egy listát hozunk létre. 

```java
people.stream()
      .flatMap(person -> person.phoneNumbers.stream())
      .forEach(System.out::println);
```

A következő listára: 
    
```java    
 List<Person> people = new ArrayList<>();
 people.add(createPerson("Aladár", "123456", "234567"));
 people.add(createPerson("Cecil", "312897", "564684", "658416", "268965"));
 people.add(createPerson("Dezső"));
```   

Az alábbi eredményt kapjuk: 
    
```text    
[123456
234567
312897
564684
658416
268965]
```    

Láthatjuk hogy a 3 Person objektumhoz tartozó 3 listából egy listát állítottunk elő. 

**További hasznos műveletek:**
 
**allMatch, anyMatch, noneMatch** : Termináló műveletek, melyek igaz-hamis értékkel térnek vissza az adott állításra: 

```java
boolean anyWordLongerThanFiveCharacter = testData.stream()
    .anyMatch(str -> str.length() > 5)
```

**Reduce:** 

Termináló művelet, mely egy eredményt állít elő a gyűjteményből. Minden lépésben kivesz egy elemet a gyűjteményből 
és hozzácsatolja az előző eredményhez. Két dolgot kap az adott iteráció, egy végeredmény típusú accumulator változót 
és az aktuális elemet, majd ezeket kombinálja. Például az első 100 szám összege: 

```java
IntStream.range(0, 100)
    .reduce((accumulator, number) -> accumulator += number);
```

Természetesesen megadhatunk kezdőértéket is, ekkor az accumulator ezt az értéket veszi fel az első iteráció előtt. 

Nézzük meg egy 4 elemű listára a fenti reduce műveletet: 
    
 ```text   
A lista elemei: [1,3,7,10]
1, accumulator = 0  , element = 1  -> 0 +  1  (= 1)
2, accumulator = 1  , element = 3  -> 1 +  3  (= 4)
3, accumulator = 4  , element = 7  -> 4 +  7  (= 11)
4, accumulator = 11 , element = 10 -> 11 + 10 (= 21)
végeredmény = 21
  ```  

Látható, hogy az accumulator mindig az előző sor végeredményét veszi fel értéknek. 

**Distinct:** 

Intermediate művelet, a többször előforduló elemeket szűri ki. 
    
```java   
testData.stream().distinct()
  ```  

**Peek** 

Segítségével betekinthetünk a streambe, majd folytathatjuk a feldolgozást. 
Loggolásnál és debuggolásnál hasznos. 

'Kiloggoljuk' a nagybetűssé alakított elemeket az adott állomáson: 

```java
testStringData().stream()
        .map(String::toUpperCase)
        .peek(System.out::println)
        .count()
```

**Pipeline** 

A streamek igazi ereje a műveletek kombinálásában rejlik. A test listából kiszűrjük a duplikált elemeket, 
majd vesszük a 3 betűnél hosszabb szavakat, melyeket abc sorrendbe rendezünk és leképezzük belőle a 
"Learn new word:" előtaggal ellátott karakterláncot, végül az egészet egy listába gyűjtjük: 
    
```java    
data.stream()
       .distinct()
       .filter(str -> str.length() > 3)
       .sorted()
       .map(str -> "Learn new word: " + str)
       .collect(Collectors.toList());
  ```  

Mint látható, az eddig tanult műveleteket fűztük egymás után. 
Tiszta és könnyen olvasható kódot kaptunk. Ugyanezt a logikát ciklusokkal megvalósítani jóval hosszabb 
idő és több a hibalehetőség is. A párhuzamosítás nehézségeiről nem is beszélve, ami a streameknél megoldott. 
De erről később. 

**A végrehajtás sorrendje** 

Fura lehet, hogy erről külön szót ejtünk, de hamarosan világos lesz hogy miért. 
Vegyünk egy 4 elemű listát [sword, animal, sun, java]. A lista elemeit abc sorrendbe rendezzük, majd leképezzük önmagára,
 végül leszűrjük a 3 betűnél hosszabb szavakra, majd ezeket kiiratjuk: 
    
```java    
data.stream()
    .sorted((a, b) -> {
        System.out.println("Sort element, compare " + a + " to " + b);
        return a.compareTo(b);
    })
    .map(str -> {
        System.out.println("Map element: " + str);
        return str;
    })
    .filter(str -> {
        System.out.println("Filter element: " + str);
        return str.length() > 3;
    })
    .forEach(str -> System.out .println("forEach loop: "+str));
  ```  

Lássuk az eredményt: 
    
```text  
Sort element, compare animal to sworld
Sort element, compare sun to animal
Sort element, compare sun to sworld
Sort element, compare sun to animal
Sort element, compare java to sun
Sort element, compare java to animal
Map element: animal
Filter element: animal
forEach loop: animal
Map element: java
Filter element: java
forEach loop: java
Map element: sun
Filter element: sun
Map element: sworld
Filter element: sworld
forEach loop: sworld
  ```  

Ahogy vártuk, először rendezzük az elemeket, viszont utána feltűnik, hogy minden elem egyesével végigmegy az egész láncon, 
és csak ezután jön a következő elem. Ebből kitalálható, hogy a műveletek sorrendje sokat számít, hisz ha először a 
filtert futtatjuk, akkor a kieső elemek a többi állomáson nem kerülnek feldolgozásra: 
    
 ```java   
data.stream()
    .filter(str -> {
        System.out.println("Filter element: " + str);
        return str.length() > 3;
    })
    .map(str -> {
        System.out.println("Map element: " + str);
        return str;
    })
    .sorted((a, b) -> {
        System.out.println("Sort element, compare " + a + " to " + b);
        return a.compareTo(b);
    })
    .forEach(str -> System.out.println("forEach loop: " + str));
``` 

Melynek eredménye: 
    
```text  
Filter element: sworld
Map element: sworld
Filter element: animal
Map element: animal
Filter element: sun
Filter element: java
Map element: java
Sort element, compare animal to sworld
Sort element, compare java to animal
Sort element, compare java to sworld
Sort element, compare java to animal
forEach loop: animal
forEach loop: java
forEach loop: sworld
```  

Ahogy látjuk a "sun" String a filter után nem kerül feldolgozásra a többi állomáson. 
A másik amit észrevehetünk, hogy a sorted művelet előtti műveletig az elemek vertikálisan haladtak végig a pipelineon, 
majd a rendezésnél horizontális végrehajtás történt. 
Ebből következik hogy kis odafigyeléssel sokat lehet gyorsítani a streamek végrehajtási sebességén. 

**Numerikus streamek** 

Pár szót ejtsünk a primitív típusok és a streamek kapcsolatártól. 
A stream interface generikus típust vár, mely csak objektum lehet, így a primitív típusok dobozoltan 
(boxed) használhatók csak (int = >Integer), ez viszont memória (int - 4 bájt, Integer 16 bájt) és számításigényesebb 
(ki-be dobozolás) is. A megoldás a streamek primitív specifikus funkciói, pl: IntUnarrayOperator, 
illetve a numerikus streamek, pl IntStream. Ha primitívekkel dolgozunk érdemes ezeket használni. 
    
```java    
IntSummaryStatistics statistics = IntStream.of(1, 3, 5, 7, 9).summaryStatistics();
System.out.println(statistics);
```  

A numerikus streamek saját műveletekkel is rendelkeznek, mint a fenti summaryStatistics, mely a forrás numerikus elemeket 
tartalmazó gyűjteményből állít elő statisztikát: 
    
```java    
IntSummaryStatistics{count=5, sum=25, min=1, average=5,000000, max=9}
```   

**Collectorok** 

Több példánál is a stream záróművelete a collect volt, mely egy Collectors.toList paramétert kapott bemenetként 
és egy listát állított elő. Azonban előfordul, hogy más formátumban szeretnénk a végeredményt. 
Nézzük meg néhány beépített Collectort, illetve azt, hogyan írhatunk sajátot. 

A teszt lista a következő: 
    
```java   
class Car {
     String name;
     Integer year;

     public Car(String name, Integer year) {
         this.name = name;
         this.year = year;
     }

     @Override
     public String toString() {
         return String.format("%s - %d", name, year);
     }
}

private List<Car> carsGenerator() {
        List<Car> cars = new ArrayList<>(10);
        cars.add(new Car("Audi", 2015));
        cars.add(new Car("Ford", 2011));
        cars.add(new Car("Volkswagen", 2015));
        cars.add(new Car("Bmw", 2013));
        cars.add(new Car("Lada", 1999));
        cars.add(new Car("Opel", 2015));
        cars.add(new Car("Seat", 2013));
        cars.add(new Car("Lamborghini", 2017));
        cars.add(new Car("Trabant", 2008));
        cars.add(new Car("Mercedes", 2011));
        return cars;
}
```  

**groupingBy** 

Csoportosítja az elemeket a megadott szabály szerint. 

```java
Map<Integer, List<Car>> carsMappedByYear =
        cars.stream()
        .collect(Collectors.groupingBy(car -> car.year));
```

Egy mapot ad vissza, melynek kulcsa a Car objektum year mezője, az értéke pedig az adott évben gyártott autók listája: 
    
 ```text  
{
2017=[Lamborghini - 2017],
2008=[Trabant - 2008],
2011=[Ford - 2011, Mercedes - 2011],
2013=[Bmw - 2013, Seat - 2013],
1999=[Lada - 1999],
2015=[Audi - 2015, Volkswagen - 2015, Opel - 2015]
}
  ```  

**avarageInt** 

Adott property értékeit átlagolja. 

```java
Double averageYear = cars.stream()
    .collect(Collectors.averagingInt(car -> car.year));
```

Az averageYear értéke: 2011,7. Ez az autók gyártási éveinek átlaga. 

**partitioningBy** 

Bizonyos szabály alapján felosztja a gyűjteményt két részre, amelyekre teljesül a feltétel és amelyekre nem. 

```java
Map<Boolean, List<Car>> carsPartitionedByYear = cars.stream()
    .collect(Collectors.partitioningBy(car -> car.year > 2012));

```

A 2012 előtt készült autók a false kulcshoz rendelődnek, 2012-től készültek pedig a truehoz. 

**Saját gyűjtő:** 

Nézzük meg először a Stream interface collect metódusát. 
    
```java    
<R> R collect(Supplier<R> supplier,
              BiConsumer<R, ? super T> accumulator,
              BiConsumer<R, R> combiner);
 ```   

Három paramétert vár és egy R típussal tér vissza. A supplier előállítja az eredménytároló új példányát, 
az accumulator az adott iteráció elemét hozzáfűzi a supplier által előállított eredménytárolóhoz. 
A combinernek a párhuzamos streameknél lesz szerepe, ez fogja a szálak álltal visszaadott részmegoldásokat összeféselni.
Készítsünk egy collectort, mely a stream eredményéből egy LinkedList típusú gyűjteményt állít elő. 

```java
List<Car> carsAfter2013 = cars.stream()
           .filter(car -> car.year > 2013)
           .collect(
                   LinkedList::new,
                   LinkedList::add,
                   LinkedList::addAll
           );
```

A LinkedList::new supplier előállítja a tároló objektumot [new Linkedlist()]. 
A LinkedList::add hozzáadja az elemeket a listához [(list,car)->list.add(car)]. 
A LinkedList::addAll összefésüli a listákat, ha párhuzamosan fut a stream [(leftList,rightList)->leftList.addAll(rightList)]. 

**Párhuzamos streamek** 

A műveletek párhuzamosítása általában jó dolog, jelentősen gyorsíthatja a feldolgozást. 
De nehéz feladat is. Streameket párhuzamosítani viszont nagyon egyszerű, csak meghívjuk a Collection.parallelStream() 
metódust és kész is vagyunk. Nézzünk egy példát. 

```java
TestData.fewTestStringData()
        .parallelStream()
        .map(String::toUpperCase)
        .forEach(System.out::println);
```

Ennyi az egész, a streamünk máris több szálon fut.
Hasonlítsuk össze a sequenciális és párhuzamos streamek futási sebességét.
Létrehozunk egy egymillió egyedi Stringet tartalmazó listát. 
A listát rendezzük először seqenciálisan, majd párhuzamosítva. 
    
 ```java   
private void parallelSpeedTest() {
    List<String> randomStrings = IntStream.range(1, 1_000_000)
        .boxed()
        .map(i -> UUID.randomUUID().toString())
        .collect(Collectors.toList());

    long streamStartTime = System.nanoTime();
    randomStrings.stream().sorted().collect(Collectors.toList());
    long streamEndTime = System.nanoTime();

    long ms = TimeUnit.NANOSECONDS.toMillis(streamEndTime - streamStartTime);
    System.out.printf("Stream rendezés időtartam: %d ms\n", ms);

    System.out.println("=================================");

    long parallelStreamStartTime = System.nanoTime();
    randomStrings.parallelStream().sorted().collect(Collectors.toList());
    long parallelStreamEndTime = System.nanoTime();

    long pms = TimeUnit.NANOSECONDS.toMillis(parallelStreamEndTime - parallelStreamStartTime);
    System.out.println(String.format("Parallelstream rendezés időtartam: %d ms", pms));
}
```    

A futásidők nálam: 
    
```text 
Stream rendezés időtartam: 509 ms
=========================================
Parallelstream rendezés időtartam: 218 ms
``` 

Több mint kétszer gyorsabb volt a párhuzamos feldolgozás.

Mielőtt rohannánk kicserélni az összes stream() hívást parallelStream()-re, vizsgáljuk meg, 
biztosan gyorsabb-e párhuzamosítva futtatni az adott műveletet. Mivel a szálak kezelése, összefésülése 
költséges és sok feladat nem párhuzamosítható jól, sok esetben a párhuzamos feldolgozás lassabb lesz. 
Hogy mitől függ? Sok tényező közrejátszik. Például mekkora adatmennyiséggel dolgozunk, mi az adattípus forrása 
(ArrayList-et könnyű kisebb részekre vágni, míg a LinkedListet számításigényes), 
hány processzorunk/magunk van és hogy mennyire költséges egy elem feldolgozása. 

A párhuzamos streamek a közös ForkJoinPoolt használják. 
A szálak száma a Poolban az elérhető processzorszámokkal fog megegyezni. 
Ezt a következőképpen kérhetjük el: 
    
```java   
ForkJoinPool.commonPool().getParallelism()
```   

Érdemes figyelni arra, hogy lassú stream műveletek az alkalmazás más párhuzamosított részeit is lassíthatják, 
mivel a parallel streamek a JVM szinten közös ForkJoinPoolt használják. 

A következő metódus önmagát mappeli egy párhuzamosított streamben, nézzük meg hogy melyik elem mappelése melyik szálban történik. 
    
```java    
private void parallelStreamThreads() {
    Arrays.asList("1", "2", "3", "4", "5", "6", "7").parallelStream()
            .map(s -> {
        System.out.println("Map     " + s + " value in thread: " + Thread.currentThread().getName());
        return s;
    })
    .forEach(s -> System.out.println("Foreach " + s + " value in thread: " + Thread.currentThread().getName()));
}
```   

Az eredmény: 
    
```text   
Map     5 value in thread: main
Map     7 value in thread: ForkJoinPool.commonPool-worker-6
Map     3 value in thread: ForkJoinPool.commonPool-worker-4
Foreach 3 value in thread: ForkJoinPool.commonPool-worker-4
Map     4 value in thread: ForkJoinPool.commonPool-worker-5
Foreach 4 value in thread: ForkJoinPool.commonPool-worker-5
Map     1 value in thread: ForkJoinPool.commonPool-worker-7
Foreach 1 value in thread: ForkJoinPool.commonPool-worker-7
Map     6 value in thread: ForkJoinPool.commonPool-worker-2
Map     2 value in thread: ForkJoinPool.commonPool-worker-3
Foreach 6 value in thread: ForkJoinPool.commonPool-worker-2
Foreach 7 value in thread: ForkJoinPool.commonPool-worker-6
Foreach 5 value in thread: main
Foreach 2 value in thread: ForkJoinPool.commonPool-worker-3
```  

Minden elem külön szálban, párhuzamosan került feldolgozásra. 

Párhuzamos streameket létrehozni könnyű és sokat gyorsíthatunk velük ha okosan használjuk. 

Forráskód elérhető [githubon](https://github.com/zlaval/Streams).
