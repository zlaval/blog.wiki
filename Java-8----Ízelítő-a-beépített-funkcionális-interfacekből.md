Az írás az [alábbi bejegyzés](https://github.com/zlaval/blog/wiki/Java-8-%E2%80%93-Functional-Interface-%C3%A9s-Lambda/) folytatása.
 
A leggyakrabban használt műveletekhez a java biztosítja a funkcionális interfaceket.
Ezekkel könnyedén adhatunk át különböző műveleteket a metódusainknak. Nézzük meg a főbb típusokat. 
 
**Supplier\<T>** 
 
Visszaad egy, a generikus típusban megadott típusú objektumot. Előre legyártott, vagy új objektumot is biztosíthatunk a segítségével. 
Az interface egyetlen get() metódust tartalmaz. 
    
```java    
Supplier<String> supplier = () -> "hello";
String hello=supplier.get();
```    

Új objektum létrehozása: 
    
```java     
Supplier<Car> carSupplier = Car::new;
Car car = carSupplier.get();
```    

De létrehozhatjuk a többször felhasználni kívánt streamjeinket is a segítségével 
(egy stream pipelineon csak egy terminális operátor hívható, így nem használhatjuk fel újra). 
    
```java     
Supplier<IntStream> intStremaSupplier= () ->
                IntStream.range(0, 100)
                        .filter(i -> i % 2 == 0)
                        .map(i -> i * 10);
```    

**Predicate\<T>** 

Boolean visszatérési értékű, egy bemenő paraméterrel rendelkező funkciót reprezentál. 
    
```java     
Predicate<Integer> evenIntPredicate = x -> (x & 1) == 0;
evenIntPredicate.test(10); //true
evenIntPredicate.test(11); //false
```   
A kifejezés teszteli, hogy a kapott szám páros-e. A Predicate interface deklarál néhány default metódust. 
    
```java     
Predicate<Integer> oddIntPredicate = evenIntPredicate.negate();
oddIntPredicate.test(10); //false
oddIntPredicate.test(11);  //true
```    

A negate megfordítja a logikát (exp => !exp). Az and() és or() metódusok segítségével Predicate-eket fűzhetünk 
össze a megfelelő logikai operátornak megfelelően. 

**Function<T,R>** 

Egy T típusú bemenő paramétert fogad és egy R típussal tér vissza. Gyakorlatilag a megadott logikával T objektumból R objektumot állít elő. 
    
```java     
public class FullName {
    private String surname;
    private String forename;

    //getters and setters
}

Function<FullName, String> concatName = fullName -> fullName.getForename() + " " + fullName.getSurname();
```    

A funkciónk egy FullName példányt vár, és egy Stringel tér vissza, melyben összefűzi a vezeték-,és keresztnevet. 

Nézzünk egy példát ahol különböző function-öket átadva más más eredményt kapunk : 
    
```java     
private void functionTest(Function<FullName, String> fun) {
        List<FullName> names = new LinkedList<>();
        names.add(new FullName("Gipsz", "Jakab"));
        names.add(new FullName("Tóth", "Erik"));
        names.add(new FullName("Tóth", "Alex"));
        System.out.println("===========================");
        for (FullName fn : names) {
            System.out.println(fun.apply(fn));
        }
        System.out.println("===========================");
}
```    

A functionTest() metódus egy funkciót vár, melyet a listában lévő összes elemre megfuttat és kiírja az eredményét. 
    
```java     
private void functionExamle() {
        Function<FullName, String> concatName = fullName -> fullName.getForename() + " " + fullName.getSurname();
        functionTest(concatName);
        Function<FullName, String> jutSurName = FullName::getSurname;
        functionTest(jutSurName);
}
```    

Az első funkció a teljes névvel tér vissza, a második csak a vezetéknévvel. Nézzük a futás eredményét: 
    
```text  
***************************
Jakab Gipsz
Erik Tóth
Alex Tóth
***************************
***************************
Gipsz
Tóth
Tóth
***************************
```    

A Function interface három default metódust tartalmaz, melyek visszatérési értéke minden esetben egy Function. 

  1. identity: a function visszaadja a bemeneti elemet (t => t)
  2. compose: egy functiont vár bemenetként amit az adott function elé fűz
  3. andThen: egy functiont vár bemenetként amit az adott function után fűz

**Consumer\<T>** 

Egy bemeneten végrehajtott műveletet reprezentál, nincs visszatérési értéke. 
    
```java     
Consumer<String> consumer = str -> System.out.println(str);
consumer.accept("hello világ");
```    

A consumer egy stringet vár, melyet kiír a képernyőre. 

**BinaryOperator\<T>** 

Két T típusú bemenő paraméterrel és T típusú visszatérési értékkel rendelkező műveletet reprezentál. 
    
```java     
BinaryOperator<Integer> binaryOperator = (a, b) -> a * b;
binaryOperator.apply(3, 5);
```    

Összeszorozzuk a bemenetként kapott számokat. Az eredmény 15 lesz. 
Érdemes megnézni a java.util.function csomagot, sok hasznos interface található benne az itt bemuattottak mellett.
A következő bejegyzésben megnézzük miért is jó és hogyan használjuk a gyakorlatban a functional interfaceket. 
 
A forráskód letölthető [innen](https://github.com/zlaval/FunctionalAndLambda).
