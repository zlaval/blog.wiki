A rekurzív függvények hátránya, hogy gyorsan fogyasztják a stack-et. 
Nagy számú iterációnál elfogy a memória, ekkor JVM-en _StackOverflowError_ hibát kapunk. 

Nézzünk egy példát: Legyen _elements_ az első egymillió számot tartalmazó lista. 
Számítsuk ki a tömb elemeinek összegét rekurzívan. Az összeg megegyezik az első elem és a maradék lista 
összes eleme összegének összegével: 
    
```java    
int sumOfArray(List<Integer> elements) {
    if (elements.isEmpty())
        return 0;
    Integer actual = elements.remove(0);
    return actual + sumOfArray(elements);
}
```  

Ugyanez Kotlinban: 
    
```java   
fun sumOfArray(list: List<Int>): Int {
    if (list.isEmpty())
        return 0
    else
        return list.first() + sumOfArray(list.drop(1))
}
```    

A példa futtatásakor (valószínűleg) _java.lang.StackOverflowError_ hibát kapunk. 

A Kotlin képes a _tail rekurzív_ függvények optimalizálására. 
Ezek olyan függvények, melyeknél a rekurzív függvény utolsó végrehajtandó utasítás - visszatérés előtt - maga a rekurzív hívás. 
A fenti példában, bár az utolsó utasítás a _sumOfArray_ , az utolsó művelet az összeadás. 

A következő - módosított - függvény már tail rekurzív, ezt jelezzük a _tailrec_ kulcsszóval a fordítónak, 
ami elvégzi a szükséges optimalizációt. 
    
```java 
fun sumOfArray(list: List<Int>): Int {

    tailrec fun sum(acc: Int, elements: List<Int>): Int {
        if (elements.isEmpty())
            return acc
        else
            return sum(acc + elements.first(), elements.drop(1))
    }

    return sum(0, list)
}
```   

Egy belső függvényt definiálunk, amely egy _accumulator_ változóban tárolja a részeredményeket, 
így az összeadást a következő függvény hívása előtt el tudjuk végezni, a fent látható módon. 
A tail rekurzív függvényből fordított bytekódot visszafejtve láthatjuk az optimalizált Java forrást, 
mely egy do-while ciklussal váltja ki a rekurziót, elkerülve a verem túlcsordulást, de megőrizve a rekurzió minden előnyét. 
    
```java    
public final int invoke(int acc, @NotNull List<Integer> elements) {
    do {
        Intrinsics.checkParameterIsNotNull(elements, (String)"elements");
        if (elements.isEmpty()) {
            return acc;
        }
        int n = acc + ((Number)CollectionsKt.first(elements)).intValue();
        elements = CollectionsKt.drop((Iterable)elements, (int)1);
        acc = n;
    } while (true);
}
```  

Ha szeretnénk biztonságosabbá tenni a kódot, a beépített gyűjtemények helyett érdemes immutable gyűjteményeket 
(pl.: Vavr) használni, hisz ekkor minden iteráció csak és kizárólag konstansokkal dolgozik.
