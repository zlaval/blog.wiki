A Kotlin egy típusos, objektumorientált és funkcionális, JVM alapú programozási nyelv. Az első verziója 2016-ban jelent meg. 
Nagy előnye a többi JVM alapú nyelvhez képest, hogy teljesen kompatibilis a Javaval, 
azaz Kotlinból hívható Java kód és Java kódból is Kotlin kód úgy, mintha egy nyelvet használnánk.
Mivel a Java programkönyvtáraira épül, nincs szükség a típusok (pl List, Integer stb) közötti konverzióra. 
A Kotlin képes továbbá Javascripté, valamint LLVM segítségével natív kódra is fordulni. 
Az Android Studio 3.0 verziótól kezdve hivatalosan támogatott Android fejlesztési nyelv. 
A nyelvet a JetBrains fejlesztette. Fejlesztőkörnyezetük, az IntelliJ IDEA teljes támogatását élvezi. 
A Gradle build rendszer a Groovy mellett Kotlinban is programozható. Kotlinnal tömörebb, olvashatóbb, 
könnyebben tesztelhető és kevesebb hibával rendelkező kódot írhatunk. A következő fejezetekben a Kotlin fő képességeit nézzük végig: 

**Változó deklaráció:**
    
```kotlin
val number: Int = 4
val number = 4
var number = 5
```    

A nyelv kétféle változó típust különböztet meg. 
A _val_ kulcsszóval egyszer adhatunk értéket, ezután nem változtathatjuk meg, hasonlóan a 
Java _final_ módosítójához. A _var_ kulcsszóval pedig változtatható referenciát hozhatunk létre. 
A legtöbb esetben érdemes a _val_ típust használni és minél inkább törekedni az immutable állapot elérésére. 
A Kotlin képes automatikusan felderíteni a változók típusát, de megadhatjuk kézzel is a változó után írva, 
ahogy az fenti példában látható. 

**Funkciók / Metódusok**: 

Metódusokat a _fun_ kulcsszóval deklarálhatunk. 
A funkciókat nem kötelező osztályba foglalni. A visszatérési érték típusát a metódus után adhatjuk meg.
Ez sem kötelező, hisz automatikusan felderítésre kerül. Publikus metódusoknál érdemes megadni, hogy a hívó felet tájékoztassuk róla. 
Privát metódusoknál elhagyható. 
    
```kotlin   
fun add(a:Int, b:Int): Int {
    return a + b
}
```    

**Default paraméterek**: 

A funkciók paramétereinek adhatunk alapértéket. Az alapértékkel rendelkező paraméterek a függvény hívásakor opcionálisak. 
Amennyiben nem adunk át értéket, a default value értéket veszi fel a változó. 
A funkciókat nevesített argumentumokkal is hívhatjuk, ezesetben nem számít a paraméter átadás sorrendje. 
    
```kotlin   
fun printName(name: String, age: Int = 100) = println(age + name)

printName("Zalerix", 1)
printName("Zalerix")
printName(age = 1, name = "Zalerix")
```    

**Vezérlési szerkezetek:** 

Az alábbi _for_ ciklus kiírja a számokat 0-tól 10-ig (inkluzív). 
A _**..**_ egy függvényhívás, amely egy _Range_ típust hoz létre, melyen a ciklus végig iterál. 
Hasonlóan a Javaból ismert _enhanced for-loop_ hoz **.**
    
```kotlin    
for (i in 0..10)
    println(i)
```  

A _when_ kifejezés hasonló a Java _switch_ statementhez, de sokkal flexibilisebb. 
Bármilyen típuson használható. Kifejezésként használva az objektumra illeszkedő ág értékével tér vissza. 
    
```kotlin    
fun whenExpression(obj: Any): String =
        when (obj) {
            in 1..5 -> "One"
            "a" -> "A"
            else -> "what is this?"
        }
```  

Kotlinban az _if_ egy kifejezés, azaz visszatér a kifejezés értékével.
Így helyettesítheti a Javaból ismert ternary operátort (p.l.: x == null ? 0 : x) is. 
    
```kotlin    
fun ifExpression(a: Int, b: Int): Int = if (a < b) a else b
```   

Rengeteg API függvény segíti a munkát. Ilyen például a _with_ funkció, 
mely egy objektumot vár paraméterként és a funkció kontextusában _this_ -ként használhatjuk: 
    
```kotlin    
class Person(val name: String, val age: Int, val weight: Int)

val joe = Person("Joe Doe", 33, 80)

with(joe) {
    println(name)
    println(age)
    println(weight)
    println("My name is $name and I'm $age years old. I'm $weight kg.")
}

val name = with(joe) { name }
println(name)
```   

Az előző példában láthattuk, használhatunk változóneveket String literálokban.
 A változókat a _$_ jel segítségével jelöljük. A megfelelő változó értéke automatikusan behelyettesítésre kerül a szövegbe. 
 Műveleteket is végezhetünk a Stringen belül, ez esetben _${}_ blokkba kerül a művelet. 
    
```kotlin   
class Person(val idNumber: String,
             val name: String,
             val age: Int,
             val adult: Boolean = true)

val joe = Person("549843KL", "Joe Doe", 38)
val anotherJoe = Person("549843KL", "Joe Doe", 38)

println("$joe and $anotherJoe is equals?: ${joe == anotherJoe}")
```    

Látható, új objektum létrehozásához nincs szükség a _new_ kulcsszóra.
Lehetőségünk van többsoros Stringek létrehozására is. A _trimMargin_ metódus a _pipe_ (|) 
karakter előtti spaceket levágja. Ennek segítségével ízlés szerint formázhatjuk a Stringet. 
    
```kotlin    
val multiLineStr = """In Kotlin
    |we can use
    |multiline strings
""".trimMargin()
 ```     

**Osztályok:** 

Egy fájlban több osztályt is deklarálhatunk. Alapesetben minden osztály és metódus _final_. 
Az _open_ kulcsszóval megnyithatjuk meg az osztályokat, lehetővé téve az adott osztályból történő öröklődést. 
    
 ```kotlin   
open class Vehicle(val type: String) {
    open fun wheelNumber(): Int {
        return 4
    }
}
 ```  

A konstruktort az osztály neve után definiáljuk.
A gyermek osztálynak szükséges meghívni a szülő osztály konstruktorát a megfelelő paraméterekkel. 
A leszármazott osztályoknál a felülírt metódusok jelölésére kötelező az _override_ módosító használta: 
    
 ```kotlin
class Bus(producer: String, type: String) : Vehicle(type) {
    override fun wheelNumber(): Int {
        return 6
    }
}
```    

Természetesen az _abstract_ osztályok és metódusok nyitottak, nem szükséges az _open_ kulcsszó használata: 
    
```kotlin
abstract class Animal {
    abstract fun getSize(): String
}

class Lion(name: String) : Animal() {
    override fun getSize(): String {
        return "Middle"
    }
}
 ```     

Interfacekben lehetőségünk van metódusokat deklarálnia, hasonlóan a Java 8 által bevezetett _default_ metódusokhoz, 
viszont itt fordításnál egy implementációs osztály jön létre, lehetővé téve a Java 8 előtti verzióra történő fordítást. 
    
```kotlin
interface Human {
    fun name(): String
    fun legNumber(): Int {
        return 2
    }
}

class Woman : Human {
    override fun name(): String {
        return "Laura"
    }
}
 ```     

Ha újabb konstruktort szeretnénk deklarálni (auxiliary constructor) a default konstruktoron felül, 
a _constructor_ kulcsszóval megtehetjük, azzal a megkötéssel, hogy minden konstruktornak (akár láncoltan) a 
fő konstruktort meg kell hívnia. 
    
```kotlin
class Address(zip: Int,
              city: String,
              street: String,
              houseNumber: Int,
              floor: Int,
              door: Int) {

    constructor(zip: Int,
                city: String,
                street: String,
                houseNumber: Int) : this(zip, city, street, houseNumber, 0, 0)
}
```     

_Sealed class_ segítségével olyan osztályt hozhatunk létre, 
melyből csak ugyanabban a fájlban deklarált osztályok öröklődhetnek. 
Ilyen osztályoknál minden lehetséges gyermek osztályt ismerünk, 
így például a _when_ kifejezésnél nem szükséges default ágat megadni, hisz minden lehetséges esetet ismerünk. 
    
```kotlin
sealed class Shape

class Rectangle : Shape()
class Circle : Shape()

when (shape) {
    is Rectangle -> print("Rectangle")
    is Circle -> print("Circle")
}
```    

A _Unit_ visszatérési érték (elhagyható) jelzi, ha nem térünk vissza semmivel. 
Hasonlóan a Java _void_ metódusaihoz. Deklarálhatunk _data class_ okat. 
Ezek olyan osztályok, melyek adattárolásra használhatóak (hasonlóan a POJO osztályokhoz). 
Minden data classhoz automatikusan létrejön az e _quals, hashcode, toString_ és _copy_ funkció. 
    
```kotlin
data class Person(val idNumber: String,
                  val name: String,
                  val age: Int,
                  val adult: Boolean = true)

val joe = Person("549843KL", "Joe Doe", 38)

println(joe)
println(joe.hashCode())
println(joe == joe)
println(joe === joe)
```    

A fenti kódot lefuttatva a következő kimenetet kapjuk: 
    
```text 
Person(idNumber=549843KL, name=Joe Doe, age=38, adult=true)
1218336471
true
true
```    

Az **==** megfelel a Java _equals_ metódusának, az === pedig az objektum azonosságot vizsgálja
(mint az == Java nyelvben). 
 
**Objektumok:** 

Létrehozhatunk objektumokat az _object_ kulcsszóval. Az objektumok Singleton példányok. 
    
```kotlin   
object Car {
    fun brand() = "Trabant"
}
println(Car.brand())
```    

Osztályon belül a _companion_ kulcsszóval társ objektumot hozhatunk létre.
Ennek metódusait az osztály nevével hivatkozva hívhatjuk: 
    
```kotlin
class Outer {
    companion object Factory {
        fun instance(): Outer = Outer()
    }
}
val outer = Outer.instance()
```   

A _companion object_ hasonlít a Javaból ismert statikus adattagokra, 
de valójában egy tényleges objektum, így például implementálhat interface-t is. 

**Láthatósági módosítók:** 

Javatól eltérően a Kotlin funkciók és változók alapértelmezetten publikusak.
 Természetesen megadhatunk láthatósági módosítókat. 
    
```kotlin
fun publicFun() {}

private fun privateFun() {}

internal fun internalFun() {}

abstract class A {
    protected fun sayHello() = print("hello")
}
```    

Az _internal_ kulcsszóval a metódus az adott modulon belül látható. 
A _protected_ kulcsszónak pedig csak osztályon belül van értelme. Minden más a Javaból ismer módon működik. 

**Safe cast:** 

Javatól eltérően, ha egy változó típusát ellenőriztük, majd az vizsgált típust szeretnénk használni, 
nem kell castolni a változót, ez automatikusan megtörténik. 
    
```kotlin
fun safeCast(obj: Any) {
    if (obj is String) //after check, no need to cast
        obj.length     //we can call string method on variable
}
```    

**Kiegészítő funkciók:** 

Lehetőségünk van kiegészítő funkciók ( _extension function_ ) hozzárendelésére a már létező osztályokhoz. 
Úgy használhatjuk őket, mintha az osztály részét képeznék, és az osztályon hívnánk meg a metódust. 
    
```kotlin
fun String.concat(str: String): String = this + str

val name: String = "Zal"
name.concat("erix")
```     

**Operator overloading:** 

Lehetőségünk van bizonyos operátorok túltöltésére. 
Nem használhatunk bármilyen karaktert, mint pl Scalaban, de megadott 
[kulcsszavakkal](https://kotlinlang.org/docs/reference/operator-overloading.html) a fontosabb műveleti jelek személyre szabhatóak. 
    
```kotlin
data class Point(val x: Int, val y: Int) {
    operator fun plus(p: Point): Point = Point(x + p.x, y + p.y)
    operator fun minus(p: Point): Point = Point(x - p.x, y - p.y)
}

val a = Point(3, 5)
val b = Point(12, 7)
val sum = a + b
```    

Az _a + b_ művelet hívásakor lefut az általunk a _Point_ osztályban deklarált _plus_ funkció. 
A Kotlin próbál null biztos lenni. A null típusok használatához külön engedély kell, enélkül a változók értéke nem lehet null. 
    
```kotlin
var name = null //compile time error
var address: String? = null //OK
```    

A _?_ karakter segítségével jelezhetjük, szeretnénk, hogy az adott változó null értéket is felvehessen. 
    
```kotlin
fun length(str: String?): Int {
    //return str.length //compile error

    //return str!!.length //maybe nullpointer exception
    return str?.length ?: 0  //OK with safe call operator
}
```    

Null értéket is felvehető típuson nem hívhatjuk meg az osztály metódusait, 
míg nem ellenőriztük hogy az értéke null-e, vagy engedélyeztük a futást explicit. 
Ezt kétféleképpen tehetjük meg, a _?_ és a _!!_ operátorokkal. Az előbbi csak akkor hívja meg a függvényt, 
ha az érték nem null, a második mindenképp meghívja, de lehetséges hogy nullpointer kivételt kapunk. 
Lehetőségünk van a null ellenőrzéseket láncolni, így minden funkció csak akkor hívódik, ha az előző érték nem null. 
    
```kotlin
class Address(val city: String)
class Person(val name: String, val address: Address?)

fun liveIn(person: Person?): String {
    return person?.address?.city ?: ""
}
```   

Használhatjuk a _let_ kulcsszót is a null elemek kiszűrésére, illetve p.l. 
gyűjteményeknél beépített funkció van null elemek szűrésre. Null értéket is megengedő típust nem rendelhetünk a 
null értéket meg nem engedő, azonos típushoz. 
    
```kotlin
fun listWithNull(list: List<String?>) {
    for (element in list)
        element.let(::print)

    //compile time error:
    val assignListWithNullableToListWithoutNullable: List<String> = list 

    val listWithoutNull: List<String> = list.filterNotNull()
}
```   

**Java együttműködés:**
 
A Kotlin teljesen együttműködik a Javaban írt kóddal és Javaból is meghívható a Kotlin kód: 
    
```java
//Java class with Kotlin call:
public class Operate {

    public Integer sum(int a, int b) {
        return a + b;
    }

    public void printPointCoordinates() {
        Point point = new Point(4, 5);
        System.out.println(point.getX() + " , " + point.getY());
    }

    public static void main(String[] args) {
        Operate operate = new Operate();
        operate.printPointCoordinates();
    }

}
```

```kotlin
//Kotlin with Java call:
fun main(args: Array<String>) {
    val operate = Operate()
    val sum = operate.sum(3, 6)
    println(sum)
}
```   

**Destructuring**: 

Segítségével objektumokból tömegesen hozhatunk létre az objektum elemeire hivatkozó változókat. 
A változók értékei az objektum mezőinek értékeit kapják meg sorrendben. 
    
```kotlin
data class Person(val name: String, val age: Int, val address: String)

val person = Person("Joe", 30, "Noszlop")
val (name, age) = person
```    

**Inline Lambda kifejezés:** 

Minden high ordered function (funkciót kap paraméterként, vagy funkcióval tér vissza ) egy önálló objektum.
Az _inline_ kulcsszóval deklarált funkció törzse bekerül a hívó metódusba, így nem jön létre új objektum és 
megspórolható annak minden költsége (metódushívás, stack létrehozás, memória foglalás stb) 
    
```kotlin
fun test() {
    printStr {
        "hello"
    }
}

inline fun printStr(f: () -> String) = print(f())
```    

A fenti példa a következő Java kóddá fordul (bytekódból visszafejtve): 
    
```kotlin 
public static final void test() {
    String printStr = "hello";
    System.out.print(printStr);
}
```    

**Infix operator:**

Segítségével a deklarált funkciót úgy hívhatjuk meg, mintha egy aritmetikai operátort használnánk.
P.l. az _add_ funkció hívási módjai: 
    
```kotlin
data class Num(val num: Int) {
    infix fun add(other: Num): Num {
        return Num(num + other.num)
    }
}

fun main(args: Array<String>) {
    val two = Num(2)
    val three = Num(3)

    val five = two add three
    val otherFive = two.add(three)
}
```    

**Kotlin high ordered function deklaráció:** 

A Java 8 által bevezetett lambda kifejezésekhez hasonlóan deklarálhatók és használhatók. 

```kotlin
val add: (Int, Int) -> Int = { a, b -> a + b }
val mul: (Int, Int) -> Int = { a, b -> a * b }
 
val five = add(2,3)
```

Az _add_ és _mul_ egy funkcióval tér vissza, melyet függvényként meghívhatunk. 

Lehetőségünk van függvénynek lambda kifejezések átadására: 
Az _operate_ metódus két számot és egy funkciót vár paraméterként, mely funkció két egész számot vár paraméterként 
és egy egész számmal tér vissza [(Int, Int) -> Int]. Az _operate_ a két kapott számon meghívja az átadott _operation_ függvényt,
 mely egy egész számot állít elő. Ezután az _operate_ ezzel a számmal tér vissza. 

```kotlin 
fun operate(a: Int, b: Int, operation: (Int, Int) -> Int) = println(operation(a, b))

operate(5, 3, { a, b -> a - b })
operate(2, 3, add) //the add function from the previous example

```

Javahoz hasonlóan metódus referencia is használhatunk: 

```kotlin 
fun addFun(a: Int, b: Int): Int = a + b
operate(6, 7, ::addFun)
```

A nyelv beépített funkcióihoz hasonlóan használhatjuk a saját funkcióinkat is:

```kotlin 
fun operate(num: Int, op: (Int) -> Int): Int = op(num)
val double = operate(2) {
   it * 2
}
```

Az _it_ kulcsszó a paraméterként átadott operandusra hivatkozik. Amennyiben nem adunk meg saját nevet és a 
funkción kívül csak egy paramétert kap a függvény, automatikusan az _it_ nevet kapja. 
Egyenértékű a következő kifejezéssel: 

```kotlin 
val double = operate(2) {num ->
   num*2
}
```

A Java _Stream_ ekhez hasonlóan a collection műveletek is lambda kifejezéseket várnak: 

```kotlin 
val list = listOf("a", "bb", "ccc", "dddd")
val filteredList = list
     .filter { str -> str.length < 4 }
.map { it + it }
.toList()
```

Az _ (underscore) segítségével helyettesíthetjük azon elemeket, amelyek a funkció szempontjából irrelevánsak: 

```kotlin 
val map = mapOf(1 to "a", 2 to "b")
map.forEach { _, value -> print(value) }
```

Az érték kiírásához a kulcsra nincs szükségünk, így azt helyettesítjük. 

**Generikusok:** 

Javahoz hasonlóan készíthetünk generikus típusokat 

```kotlin 
data class Bag<T>(var value: T)

val strBag = Bag<String>("Hello")
```

Lehetőségünk van típus megszorításra is: 

```kotlin 
data class Bag<out T : Number>(val value: T)
```
 
A T típushelyettesítő csak olyan típus lehet, amely a _Number_ osztályból származik. 
A Javaban használt kovariáns típusthelyettesítő (? extends Number) az [_out T : Number_] típusparaméterrel írható le.
A kontravariáns típus pedig [_in T : Number_] típusparaméterrel. 
 
A Kotlin könnyen bevezethető nyelv akár Java mellé, akár új projektben. 
Átláthatóbbá, gyorsabbá teszi a fejlesztést. Sok hasznos funkciója van még, ami segíti a munkát. 

Érdemes elolvasni a nyelv fejlesztőinek könyvét, mely részletesen tárgyalja a nyelv elemeit és 
összehasonlítja a Java nyelvel: 
[Kotlin in Action](https://www.manning.com/books/kotlin-in-action)

Funkcionális programozás szemszögéből: 
[Functional Kotlin](https://www.amazon.com/Functional-Kotlin-Optimize-Programming-Techniques/dp/1788476484)


A példák forrása megtalálható [GitHubon](https://github.com/zlaval/KotlinPresentation)
