Singletonnak nevezzük, mikor egy osztálynak csak és kizárólag egy példánya létezhet.
 
Bár napjainkban a Singleton tervezési mintát sokan antipatternnek tartják, melynek oka a túlhasználat, 
nehéz tesztelés, újrahasznosítás hiánya, valamint a memóriaterületek nehézkes felszabadítása, 
ettől függetlenül lehet helye a szoftverfejlesztésben. 

Felhasználható például Absztrakt Gyárak létrehozására, 
loggoláshoz, cacheléshez, Építőkhöz (Builder), Homlokzat (Facade) patternhez... 

Javaban többféleképpen készíthetünk Singletont: 

Eager initialization esetében az osztály betöltésekor jön létre a példány. Akkor is létrejön, ha a kliens nem használja, ami erőforrás pazarló. 
    
```java    
public class EagerInitSingleton {

    private static final EagerInitSingleton eagerInitSingleton
            = new EagerInitSingleton();

    private EagerInitSingleton() {}

    public static EagerInitSingleton getInstance() {
        return eagerInitSingleton;
    }

    public void printHashCode() {
        System.out.println(eagerInitSingleton.hashCode());
    }

}
```    

A Statikus inicializálás hasonló problémákkal küzd mint az Eager inicializáció, de itt lehetőségünk van hibakezelésre. 
    
```java    
public class StaticInitSingleton {

    private static final StaticInitSingleton staticInitSingleton;

    private StaticInitSingleton() {}

    static {
        try {
            staticInitSingleton = new StaticInitSingleton();
        } catch (Exception e) {
            throw new RuntimeException("Here you can handle exceptions thrown while instantiate the singleton.");
        }
    }

    public static StaticInitSingleton getInstance() {
        return staticInitSingleton;
    }

    public void printHashCode() {
        System.out.println(staticInitSingleton.hashCode());
    }

}
``` 

Jobb megoldás, ha akkor hozzuk létre a példányt, amikor ténylegesen használni szeretnénk. 
Többféle lehetőség közül választhatunk: 

Az egyik a Dupla Ellenőrzéses Zárolás (Double-Checked Locking) használata, mellyel szálbiztosan hozhatjuk létre a példányt az első 
használatkor. Ebben az esetben ellenőrizzük, létrejött-e már a példány korábban. Ha igen, visszaadjuk. 
Ilyen esetben elkerüljük a szinkronizált blokkba való belépést, amely performancia problémát okozna, ha metódus szinten szinkronizálnánk. 
Látható hogy ezzel a módszerrel csak az első pár hívás érheti el a szinkronizált blokkot. 

Hogy miért szükséges a dupla ellenőrzés: 

Ha még nem jött létre a példány, akkor `A` szál belép a szinkronizált blokkba. Tegyük fel, hogy `B` szál közben ellenőrzi a példány létezését,
mivel `A` szál még nem hozta létre, így `B` szál is megpróbál belépni a szinkronizált blokkba.
Míg a szál nem végez, kénytelen a blokk előtt várakozni. Közben `A` szál létrehozza a példányt, és elengedi a lockot. 
Ekkor `B` szál belép a blokkba. Mivel itt újra ellenőrizzük a példány meglétét (amit `A` már létrehozott), így `B` szál nem hozza létre újra, 
szimplán kilép a blokkból. ezt követően bármelyik szál hívja a metódust, az első ellenőrzésnél látja a példány létrejöttét, így be 
sem lép a szinkronizált blokkba. 
    
```java    
public class DoublecheckedInitSingleton {

    private static volatile DoublecheckedInitSingleton doublecheckedInitSingleton;

    private DoublecheckedInitSingleton() {}

    public static DoublecheckedInitSingleton getInstance() {
        if (doublecheckedInitSingleton == null) {
            synchronized (DoublecheckedInitSingleton.class) {
                if (doublecheckedInitSingleton == null) {
                    doublecheckedInitSingleton = new DoublecheckedInitSingleton();
                }
            }
        }
        return doublecheckedInitSingleton;
    }

    public void printHashCode(){
        System.out.println(doublecheckedInitSingleton.hashCode());
    }

}
```  

A másik: **Bill Pugh** Singleton példányosítása, mely kiasználja, hogy egy osztály csak akkor töltődik be, 
amikor első alkalmommal használják, valamint az osztály betöltése szálbiztos, ezt a [JLS](https://docs.oracle.com/javase/specs/) garantálja.
Egy _statikus nested class_ t használ, amely a singleton osztály példányát tárolja. 
Az nested class példánya akkor jön létre, amikor az első getInstance() metódus hívás megtörténik. 
Ekkor létrejön az osztály statikus változója is. Így szinkronizálás nélkül tudunk létrehozni szálbiztos, lazy initialized singletont. 
    
```java    
public class InnerClassInitSingleton {

    private InnerClassInitSingleton() {}

    private static class InitHelper {
        private static final InnerClassInitSingleton innerClassInitSingleton
                = new InnerClassInitSingleton();
    }

    public static InnerClassInitSingleton getInstance() {
        return InitHelper.innerClassInitSingleton;
    }

    public void printHashCode() {
        System.out.println(InitHelper.innerClassInitSingleton.hashCode());
    }

}
```   

Lehetőségünk van Enumot használni Singleton létrehozásához, de ez nem flexibilis, valamint eager inicializálódik. Egy Enum mindig Singleton. 
    
```java    
public enum EnumSingleton {

    INSTANCE;

    public static void printHashCode() {
        System.out.println(INSTANCE.hashCode());
    }

}
``` 
