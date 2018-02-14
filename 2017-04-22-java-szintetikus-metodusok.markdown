Amikor egy osztály beágyazott osztályt ( _inner/nested class_ ) foglal magába és ennek adattagjai privát elérésűek, 
a fordító szintetikus metódusokat generál azon adattagok eléréséhez, melyekre a befoglaló osztály hivatkozik. 
Mivel a JVM értelmezése szerint minden osztály top level class, fordításánál a beágyazott osztályok külön _class_ fájlba 
kerülnek (pl: _OuterClass$InnerClass.class_ ). Így viszont az OuterClass nem férhet hozzá az InnerClass 
privát adattagjaihoz. Erre jelentenek megoldást a szintetikus metódusok ( _synthetic methods_ ). 
A következő példában az OuterClass osztály tartalmaz egy InnerClass osztályt, melynek privát elérésű a konstruktora, 
metódusa és a változói is. Az OuterClass _userInner()_ metódusa használja ezen adattagokat a _notUsedInnerVariable_ mező kivételével. 
A _main_ metódusban kiíratjuk az InnerClass konstruktorokat, metódusukat, valamint megnézzük, melyek szintetikus metódusok 
(ezek elérési módosítója: _0x00001000_ ). 
    
```java 
public class OuterClass {

    public class InnerClass {

        private InnerClass() {}

        private String innerVariableUsedByOuter;
        private String notUsedInnerVariable;

        private void innerMethod() {}

    }

    public void useInner() {
        InnerClass innerClass = new InnerClass();
        innerClass.innerVariableUsedByOuter = "assign";
        innerClass.innerMethod();
    }

    public static void main(String[] args) {
        System.out.println("*************CONSTRUCTOR***************");
        for (Constructor<?> constructor : InnerClass.class.getDeclaredConstructors()) {
            System.out.println(constructor.getName());
            System.out.println("Synthetic: " + isSynthetic(constructor.getModifiers()));
            System.out.println();
        }
        System.out.println("*************METHODS***************");
        for (Method method : InnerClass.class.getDeclaredMethods()) {
            System.out.println(method.getReturnType() + " " + method.getName());
            System.out.println("Synthetic: " + isSynthetic(method.getModifiers()));
            System.out.println();
        }
    }

    static boolean isSynthetic(int mod) {
         return (mod & 0x00001000) != 0;
    }
}
```       

A programot futtatva az alábbi kimenetet kapjuk: 

```text
*************CONSTRUCTOR***************
com.zlrx.synthetic.OuterClass$InnerClass
Synthetic: true
 
com.zlrx.synthetic.OuterClass$InnerClass
Synthetic: false
 
*************METHODS***************
void access$200
Synthetic: true
 
class java.lang.String access$102
Synthetic: true
 
void innerMethod
Synthetic: false
```

A deklarált konstruktor mellé generálódott egy szintetikus metódus, valamint az _innerMethod()_ metódushoz 
(access$200) és az _innerVariableUsedByOuter_ mező eléréséhez (access$102) is egy-egy. 
Ám a külső osztályból nem használt _notUsedInnerVariable_ mezőhöz nem jött létre ilyen metódus.
