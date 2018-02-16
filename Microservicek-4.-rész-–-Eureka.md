Microservice architektúráknál nagy számú szolgáltatás kommunikál egymással. Ismerniük kell a függő servicek elérhetőségét.
Ezt nehéz egyesével konfigurálni. Ebben segít az Eureka szerver, melyhez a kliensek automatikusan regisztrálják magukat és 
felderíthetik a többi regisztrált szolgáltatást. Az Eureka metaadatokat biztosít (host,port,health stb) a kliensek számára, 
példányai pedig megosztják egymás között a szolgáltatások állapotait. A kliensek életjelet (heartbeats) küldenek az Eureka felé,
mely ha nem érkezik meg adott időközönként, eltávolítja a szolgáltatást a regisztrált kliensek közül. 

Hozzunk létre egy új modult, hasonlóan az [előző bejegyzésben](https://github.com/zlaval/blog/wiki/Microservicek-3.-r%C3%A9sz-%E2%80%93-Konfigur%C3%A1ci%C3%B3s-server) 
tárgyalthoz. Az artifactId legyen **eureka-server**. A _build.gradle_ fájlba vegyük fel az Eureka Server függőséget. 
    
```groovy
dependencies {
    compile('org.springframework.cloud:spring-cloud-starter-eureka-server')
}
```    

Ezt követően készítsünk egy új Spring Boot alkalmazásindító osztályt. 
    
```java    
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String... args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```  

Az _@EnableEurekaServer_ annotáció gondoskodik az Eureka szerver felkonfigurálásáról és elindításáról. 
Készítsük el a resources mappába az _application.yml_ fájlt és állítsuk be az Eureka szerver portját 8010-re. 

```yaml
server: port: 8010 [/code] 
``` 

Készítsük el a _bootstrap.properties_ (vagy .yml) fájlt a resources mappában a következő tartalommal:
 
```yaml
spring.application.name=car-creator-eureka 
``` 
  
A _bootstrap.properties_ az alkalmazás parent _application context_ jének bootstrap fázisában feldolgozásra kerül,
így az indulási paramétereket (pl honnan vegye a konfigurációs fájlt...) is befolyásolhatjuk. 
Itt adhatjuk meg az alkalmazás nevét, a Cloud Config url-jét, az ehhez tartozó titkosítás feloldásához szükséges adatokat stb. 
Később még visszatérünk rá. 

Indítsuk el az alkalmazást a [Config Serverhez](https://github.com/zlaval/blog/wiki/Microservicek-3.-r%C3%A9sz-%E2%80%93-Konfigur%C3%A1ci%C3%B3s-server) hasonlóan, 
majd nyissuk meg a böngészőben a <http://localhost:8010> URL-t. Az exceptionök, melyeket az egy példányban futó 
Eureka szerver miatt kapunk, hagyjuk figyelmen kívül. Éles környezetbn persze illik több példányban futtatni.
 
![picture alt](https://github.com/zlaval/blog/blob/master/img/microservice4.png "diagram")

Sok egyéb információ mellett az _**Instances currently registered wirh Eureka**_ alatti bejegyzések 
lesznek érdekesek számunkra, hisz itt találjuk majd a regisztrált microserviceket. 

A következő bejegyzésben elkészítjük a szolgáltatásainkat, melyek indulásnál automatikusan felkonfigurálják-, és beregisztrálják 
magukat az Eureka szerverhez.
 
A forráskód [GitHubon](https://github.com/zlaval/CarCreatorMicroservice/tree/v0.2).
