A Java 8 sok újdonsággal érkezett. Ezek közül talán a funkcionális programozás lehetőségének bevezetése az egyik legnagyobb újdonság. Ebben a bejegyzésben a lambda kifejezésekről és a funkcionális interface-ekről lesz szó, melynek elsajátítása szükség a Stream API megértéséhez.

Az egyik fontos változásnak köszönhetően immár lehetőségünk van az interface-ekben metódus törzsek deklarálására. 
Ezt a default kulcsszóval tehetjük meg. Bár ezzel úgymond szennyezzük az interfacet, ezért nem ajánlott a túlhasználata, 
de a visszafelé kompatibilitás miatt a Stream API bevezetéséhez szükség volt rá. Persze jól használva erős eszközt kapunk. 
    
```java    
public interface TriangularNumberCalculator {

    List<Integer> getTriangularNumbers(int... numbers);

    default int calculateTriangularNumber(int n) {
        return n * (n + 1) / 2;
    }

}
```    

A calculateTriangularNumber metódus kiszámolja a kapott szám háromszögszámát (első n természetes szám összege).
 Bármely osztály, amely implementálja az interfacet, használhatja a metódust, nem szükséges implementálnia a metódust, de természetesen felülírhatja. 
    
```java    
public class TriangularNumberCalculatorImpl implements TriangularNumberCalculator {

    @Override
    public List<Integer> getTriangularNumbers(int... numbers) {
        List<Integer> result = new ArrayList<>(numbers.length);
        for (int n : numbers) {
            int triangular = calculateTriangularNumber(n);
            result.add(triangular);
        }
        return result;
    }

    public static void main(String[] args) {
        TriangularCalculator tc = new TriangularCalculatorImpl();
        List<Integer> triangularValues = tc.getTriangularNumbers(20, 30, 40, 50);
        System.out.println(triangularValues);
    }

}
```    

Az osztály csak a getTriangularNumbers metódust implementálja, melyben használja a calculateTriangularNumber default metódust.
A paraméterként kapott numbers tömb minden elemének kiszámolja a háromszögszámát és egy listában visszaadja.
 
Mi történik ha egy osztály olyan interfaceket implementál, melyekben ugyanolyan nevű default metódusok találhatók? 
    
```java     
public interface GreetingInterface {
    default String hi() {
        return "hello";
    }
}

public interface HelloInterface {
    default String hi() {
        return "hello";
    }
}

public class Hi implements GreetingInterface, HelloInterface {
}
 ```   

Természetesen fordítási hibát kapunk: 

_Hi inherits unrelated defaults for hi() from types GreetingInterface and HelloInterface_ 

Ezt úgy tudjuk feloldani, hogy felülírjuk a metódust. 
    
```java     
    public class Hi implements GreetingInterface, HelloInterface {
    
        @Override
        public String hi() {
            return "hello";
        }
    }
 ```   

Lambda kifejezések segítségével egyszerűbben deklarálhatunk kifejezéseket, mint anonymous classokkal. 
Paraméterként adhatjuk át az általunk megírt működést a metódusainknak. A lambda kifejezésekkel sokkal tisztább kódot kapunk. 

Nézzünk egy példát, melyben egy interface anonymous implementációt alakítunk át több lépésben lambda kifejezéssé. 

Az interfaceünk egy tetszőleges F típusból konvertál T típusra: 
    
```java     
public interface Converter<F, T> {
    T convert(F from);
}
 ```   

Az implementációk az alábbi metódust fogják hívni. Egy integert vár, amelyet a kapott converterrel Stringgé alakítja és kiírja a standard kimenetre. 
    
```java     
void printConverted(int number, Converter<Integer, String> converter) {
        System.out.print(converter.convert(number));
}
```    

Java 8 előtt így hívtuk: 

```java 
Converter<Integer, String> converter = new Converter<Integer, String>() { 
    @Override 
    public String convert(Integer from) {
        return from.toString(); 
    } 
};
printConverted(10, converter);
```
  
Amellett, hogy sokat kell gépelni, nehezen is olvasható. Nézzük meg, hogy néz ki lambda kifejezést használva. Kiemelve látszik, mi hova került: 
 
     
```java     
Converter<Integer, String> converter = (Integer from) -> from.toString();
printConverted(10, converter);
```

Mennyivel egyszerűbb és átláthatóbb! A bal oldalon lévő 'Integer from' a kifejezés bemenő paramétere. A jobb oldalon pedig a rajta végzett művelet és a visszatérési érték áll.
 
Elhagytuk a metódus nevét, a return kulcsszót és az interfaceből való anonymous példányosítás kódját is.
 
Persze a funcional interfaceünk deklarálja a bemenő típus, így azt akár el is hagyhatjuk. 
    
```java     
Converter<Integer, String> converter = from -> from.toString();
printConverted(10, converter);
   ``` 

Ha a kifejezésben egy meglévő metódust hívunk és csak azt, valamint a paraméterlistája megegyezik a lambda bemenő paramétereivel, akkor metódus referenciával is hivatkozhatunk a metódus nevére, így egyszerűsítve a fenti kifejezést: 
    
```java     
Converter<Integer, String> converter = Object::toString;
printConverted(10, converter);
  ```  

Fontos hogy az interfaceünk kizárólag egy absztrakt metódust deklaráljon. A lambda kifejezés csak így használható. Erre a metódusra fog illeszkedni.
 
Használjuk a _@FunctionalInterface_ annótációt is. Ha az interfaceünkben több absztrakt metódust deklarálnánk,
 vagy valaki egy újabb metódust próbálna hozzáadni, a fordító észlelni fogja és fordítási hibát kapunk.
  Természetesen az annotáció nélkül is használható lambda kifejezésekhez, de ezzel védekezhetünk a véletlenek ellen. 
    
 ```java    
@FunctionalInterface
public interface Converter<F, T> {
    T convert(F from);
}
 ```   

Lambda kifejezések hatásköre:
 
A lokális változók elérése hasonló az anonymous osztályoknál megszokotthoz.
A lambda azonban nem csak a konstans változókhoz (pl: final int num) fér hozzá, hanem az effectively final
változókhoz is (azok a változók, amik nem final kulcsszóval vannak deklarálva, de inicializálás után nem változik az értéke. 
    
```java     
private void localVariableScope() {
        int multiplyer = 10;
        Converter<Integer, String> multiplyedIntToStringConverter =
        from -> String.valueOf(from * multiplyer);
        multiplyedIntToStringConverter.convert(10);
}
```    

Ha az num értékét változtatjuk, fordítási hibát kapunk: 
    
```java     
private void localVariableScope() {
        int multiplyer = 10;
        Converter<Integer, String> multiplyedIntToStringConverter =
        from -> String.valueOf(from * multiplyer);
        multiplyedIntToStringConverter.convert(10);
        multiplyer++;
}
```    

Az osztályszintű és statikus változókhoz, az anonymous osztályoknál megszokott módon, hozzáférünk, viszont a default metódusokhoz nem. 

A példa forráskódja letölthető [innen](https://github.com/zlaval/FunctionalAndLambda).
