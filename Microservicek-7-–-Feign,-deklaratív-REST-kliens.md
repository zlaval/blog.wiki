A Feign egy deklaratív Rest kliens, mely segítségével implementáció nélkül hívhatunk REST szolgáltatásokat. 
A RestTemplate egyik alternatívája, mely együttműködik az Eureka szerverrel és automatikusan használja a Ribbon terheléselosztót. 

A Kasztni kiszolgáló hívását Feign segítségével valósítjuk meg. 

Készítsük el a _Chassis Service_ modult és az alap struktúrát. 
Ezután készítsünk egy _chassis-interface_ modult is. Ez a modul közös eleme lesz a kommunikáló microserviceknek. 
Készítsük el a Chassis osztályt az interface modulon belül. 
    
```java
public class Chassis {
    private String producer;
    private Integer number;
    private String color;

[***] Constructor,getter,setter

}
```    

Vegyük fel a Chassis Service és a Cretor UI build.gradle fájljába függőségként a chassis-interface modult. 

```groovy
dependencies{
    compile project (':clients:chassis-interface')
}
```

Ezután írjuk meg a Chassis Service modul Rest kiszolgálóját. 
     
```java    
@RestController
public class ChassisController {

    @RequestMapping("/")
    public List<Chassis> getChassis() {
        List<Chassis> chassiss = new ArrayList<>();
        chassiss.add(new Chassis("Lada", 16545613, "Red"));
        chassiss.add(new Chassis("Audi", 69687455, "Green"));
        chassiss.add(new Chassis("Ford", 56453456, "Blue"));
        return chassiss;
    }

}
```   

Szükségünk van a Feign függőségre, így azt adjuk hozzá a clients _build.gradle_ jéhez. 
    
```groovy    
compile('org.springframework.cloud:spring-cloud-starter-feign')
```    

Hozzunk létre egy ChassisRestClient nevű interfacet a Creator UI modulon belül. 

```java      
@FeignClient("chassis-service")
public interface ChassisRestClient {

    @RequestMapping(value = "/", method = RequestMethod.GET)
    List<Chassis> getChassis();

}
```   

Az interface a _@FreignClient_ annotációnak értékül adott szolgáltatástól kér el adatot (az Eurekába regisztrált URL-re oldja fel a nevet).
A _@RequestMapping_ megadja, a szolgáltatás alap URL-jén belül hol érhető el az erőforrás. Elég meghívni ezt az interface metódust, 
a Feignnek köszönhetően futásidőben mögötte lesz az implementáció is. 

Adjuk hozzá a TestControllerhez, majd indítsuk el az egész rendszerünket. 
    
```java    
[***]
@Inject
private ChassisRestClient chassisRestClient;
[***]
@RequestMapping("/")
public List<Chassis> getChasses() {
   return chassisRestClient.getChassis();
}
``` 

A képernyőn megjelenik a három felvett kasztni JSON formátumban. 

Egy kis feladat: Alakítsátok át a Wheel-,és Engine Servicet is hasonló módszerrel. 

A megoldást a következő bejegyzésben találjátok, ahol röviden szót ejtünk a futásidejű újrakonfigurálásról, 
a Hystrix hibavédelemről, a Zuulról, végül a biztonságról. 

Forrás [GitHubon](https://github.com/zlaval/CarCreatorMicroservice/tree/v0.7).
