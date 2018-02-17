Ebben a fejezetben elkészítjük a Creator Ui és az Engine Service első változatát. 
Hozzunk létre egy új modult _clients_ néven, mely a container project lesz. Ezen belül hozzuk létre a _Creator UI_ és 
az _Engine Service_ modulokat. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro5-1.png "diagram")

A clients modul _build.gradle_ fájljába vegyük fel a kliensek közös függőségeit. 
    
    
    subprojects {
        group = "com.zlrx.javadevzed.microservice"
        archivesBaseName = "clients-${it.name}"
    
        dependencies {
            compile 'org.springframework.cloud:spring-cloud-config-client'
            compile 'org.springframework.cloud:spring-cloud-starter-eureka'
        }
    
    }
    

Minden kliensnek szüksége lesz a spring-cloud config-client és az eureka függőségére, így megtörténhet az automatikus konfiguráció 
és az Eureka Service-be történő regisztráció. 

A kliensek group azonosítója a szülő projektre illeszkedik.
A jar fájlok neve pedig egy _clients_ előtagot kap. Az _${it.name}_ hivatkozás a kliensek saját nevére. 
A következő lépésben adjuk hozzá a klienseket a szülő projekthez. A _settings.gradle_ fájlba kell 
includolni a modulokat (amennyiben nem történik meg automatikusan a modul létrehozásánál). 
    
    
    include 'eureka-server'
    include 'config-server'
    
    include 'clients:creator-ui'
    findProject(':clients:creator-ui')?.name = 'creator-ui'
    
    include 'clients:engine-service'
    findProject(':clients:engine-service')?.name = 'engine-service'
    

Készítsük el az alap könyvtár és package struktúrát, majd hozzuk létre az alkalmazás indítását leíró osztályt. 
    
    
    @SpringBootApplication
    @EnableDiscoveryClient
    public class CreatorUiApplication {
        public static void main(String... args) {
            SpringApplication.run(CreatorUiApplication.class, args);
        }
    }
    

Az _@EnableDiscoveryClient_ annotáció engedélyezi a kliensek automatikus regisztrációját az Eureka Serverhez. 
Adjuk meg a _bootstrap.yml_ fájlban a konfigurációs szerver elérését. 
A konfigurációs szerver biztosítja az szolgáltatások számára az Eureka Server URLjét. 

```yaml
spring:
  application:
    name: creator-ui
  cloud:
    config:
      uri: http://localhost:8001
``` 

Az _application.name_ beállítás megadja a kliens nevét. Ezen a néven lesz regisztrálva a szolgáltatás, 
valamint a többi kliens ezen a néven hivatkozhat rá. 

Mivel egy gépen fogjuk tesztelni az alkalmazást, így szeretnénk, 
ha több példány indításánál nem ugyanazon a porton próbálna hallgatni a kliens minden egyes példánya. 
Állítsunk be, hogy véletlenszerű, nem használt porton induljon az szolgáltatás. Ehhez az _application.yml_ fájlba kell felvenni 
a következő sort. 

```yaml
server:
  port: ${PORT:${SERVER_PORT:0}}
``` 

Készítsük el a Creator UI futtatásához szükséges konfigurációt. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro5-2.png "diagram")

Ha kész vagyunk, indítsuk el a szolgáltatásokat. Először a Config - , és Eureka Servicet, majd a Creator UI-t. 
Ha minden elindult, az [Eureka dashboardra](http://localhost:8010) belépve megjelenik a UI a regisztrált instanceok között.
 
![picture alt](https://github.com/zlaval/blog/blob/master/img/micro5-3.png "diagram")

Ismételjük meg a fenti lépéseket az Engine Service kliensre is. 
    
    
    @SpringBootApplication
    @EnableDiscoveryClient
    public class EngineServiceApplication {
        public static void main(String... args) {
            SpringApplication.run(EngineServiceApplication.class, args);
        }
    }
    

A _bootstrap.yml_ fájl: 

```yaml
spring:
  application:
    name: engine-service
  cloud:
    config:
      uri: http://localhost:8001
```

Az _application.yml:_ 

```yaml
server:
  port: ${PORT:${SERVER_PORT:0}}
```

Készítsük el az Engine Service kiszolgáló osztályát. Egyelőre egy egyszerű REST klienst hozunk létre, amely statikus adatként adja 
vissza a motorokat egy listában a default URL-en. 
    
    
    @RestController
    public class EngineController {
    
        @RequestMapping("/")
        public List<String> getEngines() {
            List<String> engines = new ArrayList<>();
            engines.add("V6");
            engines.add("V8");
            engines.add("V12");
            return engines;
        }
    }
    

Térjünk vissza a Creator UI modulhoz és készítsünk egy teszt controllert, mely elkéri a motorok listáját az Engine Servicetől 
és a böngészőben JSON formátumban kiírja a kapott adatot. Később a Creator UI egy Vaadinban írt felületet kap. 
    
    
    @RestController
    public class TestController {
    
        @Inject
        private DiscoveryClient discoveryClient;
    
        @RequestMapping("/")
        public List<String> getCarParts() {
            List<ServiceInstance> clients = discoveryClient.getInstances("engine-service");
            List<String> engines = new RestTemplate().getForObject(clients.get(0).getUri(), List.class);
            return engines;
        }
    
    }

Az osztályba beinjektáljuk a DiscoveryClient interfacet, mely segítségével el tudjuk kérni a kliensek listáját. 
Láthatjuk, a bootstrap.yml fájlban megadott névvel hivatkozhatunk az Engine Service-re. Ezután vesszük a listából az első klienst 
(mivel egy példányban indítottuk, így jelenleg a lista csak egy elemű) és elkérjük az engine microservicetől a motorok listáját. 
Ha elindítjuk a szolgáltatásokat, már láthatjuk az eredményt a Creator Ui URLjén. Később a kézzel történő service elkérést és 
adatkérést lecseréljük Feignre, mely egy deklaratív REST kliens építő. 

Indítsuk el sorban az szolgáltatásokat. Mielőtt az Engine Service elindul a következő képernyő fogad minket. 
A Creator UI random porton indul, melyet az alkalmazás kiloggol a konzolra, onnan kipuskázhatjuk.
 
![picture alt](https://github.com/zlaval/blog/blob/master/img/micro5-4.png "diagram")

Látható, hogy adott szolgáltatás kiesése problémás lehet, mivel a teljes szolgáltatás hívási fa hibát dobhat (cascade failur). 
Az ilyen esetek elkerülésére később nézünk megoldást. Indítsuk el az Engine Service-t is. 
Győződjünk meg róla hogy sikeresen beregisztrálta magát az Eureka Servicebe. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro5-5.png "diagram")

Frissítsük aCreator UI-t a böngészőben. Most már meg kell kapnunk az Engine Service adatait. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro5-6.png "diagram")

A következő bejegyzésben elkészítjük a többi klienst Feign segítségével, mely kiváltja a DiscoveryClientet és a programozott szolgáltatás hívást. 
Valamint beszélünk a Ribbonról, amely egy kliens oldali terheléselosztó. 

A forráskód elérhető [GitHubon](https://github.com/zlaval/CarCreatorMicroservice/tree/v0.5).
