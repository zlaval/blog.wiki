Szinte mindenki használt már _ternary operátort_ egyszerűbb elágazások végrehajtásához. 
    
```java   
String value = someBoolean == true ? something : whatever;
```    

Látszólag ugyanúgy működik mint egy _if_ kifejezés, de nézzük meg, mi a különbség a kettő között. 
    
```java     
    Object value = null;
    
        if (true) {
          value = new Integer(10);
        } else {
          value = new Double(10);
        }
    
    System.out.println(value);
```    

Az eredmény _10_ lesz, ahogy vártuk. Írjuk át a kifejezést ternary operátorra: 
    
 ```java    
    Object value = true ? new Integer(10) : new Double(10);
    
    System.out.println(value);
```        

Az eredmény ebben az esetben meglepő módon _10.0_ lesz és _Double_ típusú. 
Hogy ez miért történik, kiderül a [JSL-15.25](http://docs.oracle.com/javase/specs/jls/se8/html/jls-15.html#jls-15.25) specifikációból, 
mely szerint: 

>BNC (binary numeric promotion) kerül elfogadásra a második és harmadik operátorra,
mely meghatározza a visszatérési érték típusát. Ha szükséges az érték kidobozolása (unboxing) is megtörténik.
 
A fenti linken található táblázatok részletesen leírják a lehetséges eseteket. 

Ez alapján nézzük meg, mi történik, ha az első értékünk null. 
    
```java     
    Integer nullInt = null;
    
    Object value = true ? nullInt : new Double(10);
    
    System.out.println(value);
 ```       

Azt várnánk, hogy a _value_ értéke _null_ lesz, ám ehelyett a következő hibaüzenetet kapjuk: 

>Exception in thread "main" java.lang.NullPointerException at com.zlrx.Ternary.main(Ternary.java:22)` 

Látszólag sehol nem kaphatunk _NullPointerExceptiont_. 
A hibát az Autoboxing okozza, ugyanis egy null referenciájú objektumot próbál kicsomagolni.
