A terheléselosztás egy módszer [klaszterezett](https://hu.wikipedia.org/wiki/Sz%C3%A1m%C3%ADt%C3%B3g%C3%A9pf%C3%BCrt) számítógépek, 
szolgáltatások közötti feladatelosztásra, túlterhelés elleni védekezésre. Az terheléselosztás többféle algoritmus alapján történhet. 
A legismertebb ezek közül a _Round Robin_ , mely az erőforrás listát körkörösen használja. 
A szerveroldali terheléselosztás problémás lehet, főleg microservice környezetben. Szűk keresztmetszete lehet a rendszernek. 
Nehézkes szolgáltatásonként konfigurálni. A kliens két ugrással éri el a hívott szolgáltatást. 
Kliensoldali terheléselosztásnál ezek a problémák kiküszöbölhetők, mivel a terheléselosztó az alkalmazás része. 

Szerveroldali és kliensoldali terheléselosztás működése: 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro6-1.png "diagram")

A _Ribbon_ egy kliens oldali terheléselosztó, integrálva az Eureka Serverrel.
Így az elérhető szolgáltatások listája a szolgáltatás felderítésen(service discovery) keresztül meghatározott. 
A szolgáltatás lista zónára filterezett, tehát a terheléselosztó a kliens zónájában található szolgáltatások közül választ, 
amennyiben van elérhető (pl US,EU...), így elkerülhető a nagy késleltetés. 

Vegyük fel a _Ribbon_ függőséget a _clients_ modul _build.gradle_ fájljába. 
    
```groovy
compile 'org.springframework.cloud:spring-cloud-starter-ribbon'
```    

Hozzuk létre a _Wheel Service_ modult és az indításhoz szükséges osztályt, valamint a property fájlokat a megszokott módon. 
A Wheel Service _bootstrap.yml_ fájljába állítsuk be az alkalmazás nevét, a profilt és a konfigurációs szolgáltatás elérését. 
    
```yaml
spring:
  application:
    name: wheel-service
  profiles:
    active: wheel
  cloud:
    config:
      uri: http://localhost:8001
```    

A _profiles_ beállítás a konfigurációs szolgáltatás által GitHubról felolvasott application.yml fájlból a wheel szekció által 
tartalmazott beállításokat csak ehhez a servicehez engedi rendelni (lásd lent). 

Ahhoz hogy a terheléselosztást reprezentálni tudjuk, a Wheel Servicenek legalább két példányban kell futnia. 
Ehhez nem elég a Wheel Service modul _resource/application.yml_ fájlban megadni, hogy minden példány más, random porton induljon, 
de biztosítani kell az instanceoknak egyedi nevet is. A modul _bootstrap.yml_ fájljában tehetjük meg a 
következő bejegyzés hozzáadásával, mely egy random számot fűz a szolgáltatás neve után. 
    
```yaml
eureka:
  instance:
      instanceId: ${spring.application.name}:${spring.application.instance_id:${random.value}}
```    
    

Alakítsuk át a Creator UI _TesztController_ osztályát úgy, hogy terheléselosztott klienst használjon. 

```java
@RestController
public class TestController {
 
    @Inject
    private LoadBalancerClient loadBalancerClient;
 
    @RequestMapping("/carpart")
    public List<String> getCarParts() {
        ServiceInstance serviceInstance = loadBalancerClient.choose("engine-service");
        List<String> engines = new RestTemplate().getForObject(serviceInstance.getUri(), List.class);
        return engines;
    }
 
    @RequestMapping("/")
    public String getWheel() {
        ServiceInstance serviceInstance = loadBalancerClient.choose("wheel-service");
        return new RestTemplate().getForObject(serviceInstance.getUri(), String.class);
    }
 
}
```

A _loadBalancerClient.choose("wheel-service")_ 'véletlenszerűen' (default Round Robin) választ az aktív kliensek közül, 
majd a választott szolgáltatástól kéri el az adatokat. A _choose_ metódus bemenő paramétere a microservice bootstrap.yml-ben definiált neve.

A Wheel Serviceben hozzunk létre egy REST kiszolgálót, melyen keresztül elkérhetjük a kerék méretét 
(jelenleg Stringként, később létrehozunk egy Wheel osztályt, mely tartalmazza a kerék adatait.). 
    
```java    
@RestController
public class WheelController {

    @Value("${wheel}")
    private String wheel;

    @RequestMapping("/")
    public String getWheel() {
        return wheel;
    }

}
```   

A @Value annotációval értéket injektálhatunk az osztályváltozóba property fájlból. 
Az értéket fel kell vinnünk a [GitHub konfigurációk](https://github.com/zlaval/CarCreatorConfiguration) közé az application.yml fájlba. 

```yaml
spring:
  profiles: wheel
wheel: R17
``` 

A --- elválasztóként szolgál profilok között. Az aktív profil a _wheel_ lesz. 
Amelyik szolgáltatás ezzel a profillal rendelkezik, hozzáfér a wheel: R17 beállításhoz. Mivel a _bootstrap.yml-_ ben beállítottuk 
ezt a profilnevet, így a @Value("${wheel}") annotációval ellátott mező megkaphatja az értéket. 

Készítsünk egy új _application-hun.yml_ fájlt GitHubon, az application.yml mellett a következő tartalommal: 

```yaml

---
wheel: R20
``` 

Amennyiben egy Wheel szolgáltatás profiljai közé felvesszük a _hun_ profilt, a service wheel értéke felülíródik az új értékkel. 
A többi érték a default application.yml fájlból kerül beállításra. Így tudunk p.l. zónánként egyedi konfigurációt beállítani 
a szolgáltatás példányoknak. 

Készítsünk két konfigurációt a Wheel Service futtatásához. Egyiket a szokásos módon, a másiknál állítsuk be 
az _Active Profiles_ -t _hun_ értékere (a képen látható módon). 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro6-2.png "diagram")

Indítsuk el a szolgáltatásokat (Config Server, Eureka, Creator UI és a két Wheel Service példányt egymás után).
Töltsük be a Creator UI felületet böngészőben (a random port megtalálható a logban). 

Ha frissítjük az oldalt (F5), láthatjuk, hogy egyszer _R17_ máskor _R20_ értéket kapunk, attól függően, melyik szolgáltatáshoz 
irányítja a kérést a Load Balancer. 

A következő részben elkészítjük a deklaratív REST klienst Feign segítségével. 

Forráskód elérhető [GitHubon](https://github.com/zlaval/CarCreatorMicroservice/tree/v0.6).
