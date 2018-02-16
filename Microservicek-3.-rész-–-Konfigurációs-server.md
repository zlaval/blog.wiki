Szinte minden alkalmazás használ külső konfigurációs paramétereket az alkalmazás könnyebb személyreszabására, 
a környezet beállítására (például adatbázis elérés, jobok időzítése stb).
 
A konfigurációs beállítások többféleképpen is kezelhetők. Csomagolhatjuk az alkalmazás mellé, ez esetben minden változásnál 
újra kell fordítani és telepíteni az alkalamzást. Használhatunk konfigurációs fájlt a fajlrendszeren, 
de ez nem érhető el felhőből. Használhatunk környezeti változókat, ám ezek kezelése nehézkes. 
Nagy számú, több példányban futó szolgáltatásokból álló alkalmazás konfigurációinak kezelése kihívás. 
Képzeljük el, ha több száz service fut akár sok ezer példányban. Microservicenként karbantartani a konfigurációs fájlokat 
hatalmas munka és nagy hibaforrás is. Erre a problémára jelent megoldást a Spring Cloud Config, mely központosítja a konfigurációk 
kezelését. Az egyes szolgáltatások innen kérik el a konfigurációs állományokat és konfigurálják fel magukat. 
A konfigurációs szerver mögött gitben, fileban, stb... találhatók meg a tényleges paraméterek. A szolgáltatások HTTP-n kérik el ezeket.
 
![picture alt](https://github.com/zlaval/blog/blob/master/img/micro3-1.png "diagram")

Lehetőség van dinamikus konfigurálásra, azaz változtathatunk a beállításokon futásidőben. 
Ezt készőbb részletesebben megnézzük. 

Készítsünk egy új modult a projecten belül ( _File- >New->Module_). Válasszuk a Gradle típust, majd töltsük ki az ArtifactId-t. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro3-2.png "diagram")
 
![picture alt](https://github.com/zlaval/blog/blob/master/img/micro3-3.png "diagram")
 
  
Miután elkészült a modul, hozzuk létre a megszokott projektstruktúrát 
(jobb kattintás az újonnan létrehozott modulon->New->Directory, _src/main/java_ valamint a s _rc/main/resources_ ) 
  
![picture alt](https://github.com/zlaval/blog/blob/master/img/micro3-4.png "diagram")
  
A szülő projekthez adjuk hozzá a _settings.gradle_ fájlt és vegyük fel az új modult. 
    
```groovy
include 'config-server'
```

Nyissuk meg a modulban lévő _build.gradle_ fájlt, adjuk hozzá a Spring Cloud Config Server függőséget. 
    
```groovy    
dependencies {
    compile('org.springframework.cloud:spring-cloud-config-server')
}
```   

Hozzuk létre a ConfigServerApplication osztályt, amely egy egyszerű Spring Boot programindító, kiegészítve a 
@_EnableConfigServer_ annotációval, mely automatikusan felkonfigurálja a szervert. 
    
```java    
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```    

Már csak meg kell adnunk a konfigurációs fájlok elérési útját és kész is vagyunk.
Ehhez hozzunk létre [GitHubon ](https://github.com/zlaval/CarCreatorConfiguration/tree/master) 
egy új repositoryt és töltsük fel az application.yml fájlt:
 
```yaml
eureka:
 client:
  serviceUrl:
   defaultZone: http://localhost:8010/eureka/,http://localhost:8011/eureka/
```  

Egyelőre csak egy beállításunk van, amely a majdani Eureka Server elérését tartalmazza. 
(Ha valaki nem ismerné a yml formátumot, a fenti property egyenértékű a következő application.properties bejegyzéssel: 
eureka.client.serviceUrl.defaultZone=http://loc...) 

Meg kell adnunk a Config Servicenek, hol találja a konfigfájlt. Ehhez a resources mappába hozzuk létre az application.yml 
fájlt a következő tartalommal:
 
```yaml
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/zlaval/CarCreatorConfiguration
 
server:
  port: 8001
```

A létrehozott repository helye kerül az elérési útvonal alá. 
A server.port pedig specifikálja, melyik porton induljon el az alkalmazás. 
Hozzunk létre egy új [Spring Boot futási konfigurációt](https://javadevzed.files.wordpress.com/2017/02/80528-image2b008.png) 
és indítsuk el az alkalmazást. 

Írjuk be a böngészőbe a <http://localhost:8001/config-server/default/> címet. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro3-5.png "diagram")

A böngészőben látható a felvett paraméter. Természetesen éles alkalmazásnál érdemes az adatokat titkosítva tárolni.
 A következő részben az automatikus szolgáltatás regisztrációval és az Eurekával foglalkozunk. 
 
 Forrás [GitHubon](https://github.com/zlaval/CarCreatorMicroservice/tree/v0.2).
