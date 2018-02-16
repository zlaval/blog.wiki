Az [előző bejegyzésben](https://github.com/zlaval/blog/wiki/Java---Singleton-t%C3%ADpusok) a Dupla Ellenőrzéses 
Zároláshoz _volatile_ módosítóval láttuk el a _singleton_ példányt tartó változót. 
Ebben a bejegyzésben megnézzük mi egy _volatile_ változó és mikor kell használni. 

A Java _volatile_ kulcsszava csak osztály szintű változókon használható. Jelzi, hogy a változó értékét mindig a 
fő memóriából kell olvasni és nem cachelheti egyik szál sem, valamint megakadályozza a fordítót a 
kód újrarendezzésében és egyéb optimalizácíó elvégezésében, amely veszélyeztetné a többszálú környezetben való használatot. 
Biztosítja a változó írásának megtörténtét a kiolvasás előtt. 

A referenciák és primitívek írása és olvasása a long és double (64 bites) típusok kivételével atomi 
(megszakítás nélkül történik, egy lépésben). A long és double írása és olvasása is atomivá tehető a _volatile_ kulcsszó használatával. 
_Volatile_ nélkül a 64 bites adattípusok írása két lépésben történik, a felső és alsó 32 bit írása között pedig lehetséges, 
hogy egy másik szál olvassa a változót, mely így inkonzisztens állapotot lát. A _volatile_ ezt megakadályozza. 

Sok hiba forrása, hogy a fejlesztő azt hiszi, az írás és olvasás atomivá tételével szálbiztossá tette a változót. 
De gondoljunk csak az inkrementálás műveletre (pl: _volatileIntVariable++_ ): ebben az esetben 3 lépésben történik meg az inkrementálás:
(kiolvassa az értéket, megnöveli eggyel, majd visszaírja az értéket). Külön-külön mindegyik atomi művelet, 
de az egyes műveletek között más szál is írhatja vagy olvashatja a változót. 

A következő példában deklarálunk egy változót, majd létrehozunk egy ciklust, mely addig fut míg a változó értéke _true_. 
    
```java  
public boolean run = true;

public void runInSomeThread() {
    while(run){
        //dosomething
    }
}
```      

Az _A_ szál elindítja a _runInSomeThread_ metódust, egy _B_ szál pedig megváltoztatja a run értékét _false_ -ra. 
Mivel _A_ szál cachelhette a _run_ változó értékét, így lehetséges, hogy a ciklus soha nem ér véget. 
A változó _volatile_ ként történő deklarációjával elkerülhetjük ezt a problémát, hisz minden változás visszaírásra kerül a
fő memóriába és minden szál onnan olvassa ki az értéket. 
 
Mint látható, a _volatile_ szükséges lehet többszálas környezetben használt változókhoz, melyeket több szál írhat. 
A _volatile_ változó írásánál és olvasásánál nincs lockolás, így nem blokkolja a többi szál futását, mint a szinkronizált metódusok. 
Immutable és egy szálon használt változókhoz természetesen felesleges overhead a _volatile_ kulcsszó használata. 

Érdekesség: A _volatile_ változót és a _bridge_ metódust ugyanaz a konstans azonosítja (_0x00000040_), 
mely a [java.lang.reflect.Modifier ](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Modifier.html)osztályban található.
