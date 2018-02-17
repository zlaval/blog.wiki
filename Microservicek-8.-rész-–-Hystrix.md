Ha egy microservice leáll, az egész rendszer hibás működéséhez vezethet. 
A Hystrix segítségével megadhatjuk, miként viselkedjen egy szolgáltatás, ha az általa hívott service nem elérhető, 
hibát dob esetleg túl lassan válaszol... 

Vegyük fel a clients modul _build.gradle_ fájljába a következő függőségeket: 
    
```groovy
compile('org.springframework.cloud:spring-cloud-starter-hystrix')
```    
    
A _CreatorUiApplication_ osztályban engedélyezzük a Hystrixet a következő annotációval. 

```java
[***]
@EnableHystix
public class CreatorUiApplication {
[***]
```    

Készítsünk a Creator UI modulban egy service nevű packaget, melyben hozzuk létre a _CarpartService_ interfacet. 
    
```java    
public interface CarpartService {
    List<Chassis> getChassis();
    List<Wheel> getWheel();
    List<Engine> getEngine();
}
```    

Készítsük el az interfacet implementáló osztályt is, mely a REST kliensek hívását fogja továbbítani a ui class felé. 
    
```java 
@Service
public class CarpartServiceImpl implements CarpartService {

    @Inject
    private ChassisRestClient chassisRestClient;

    @Inject
    private EngineRestClient engineRestClient;

    @Inject
    private WheelRestClient wheelRestClient;

    @Override
    @HystrixCommand(fallbackMethod = "getDefaultChassis")
    public List<Chassis> getChassis() {
        return chassisRestClient.getChassis();
    }

    @Override
    @HystrixCommand(fallbackMethod = "getDefaultWheel")
    public List<Wheel> getWheel() {
        return wheelRestClient.getWheel();
    }

    @Override
    @HystrixCommand(fallbackMethod = "getDefaultEngine")
    public List<Engine> getEngine() {
        return engineRestClient.getEngine();
    }

    private List<Chassis> getDefaultChassis() {
        return Collections.singletonList(new Chassis("Chassis default", 1, "gray"));
    }

    private List<Wheel> getDefaultWheel() {
        return Collections.singletonList(new Wheel(205, 45, 17));
    }

    private List<Engine> getDefaultEngine() {
        return Collections.singletonList(new Engine("Engine default", 250, 12));
    }

}
```  

A HystrixCommand annotációval megadhatjuk, ha egy adott metódussal probléma van, akkor mely másik metódusra fallbackeljen.
Például ha az Engine Service nem elérhető akkor a _getEngine_ hiba helyett a _getDefaultEngine_ értékével tér vissza.
  
A _CreatorUi_ osztályba injektáljuk a _CarpartService_ interfacet, a _*RestClient_ osztályokat pedig töröljük a _CreatorUi_ ból. 
    
```java  
@Inject
private CarpartService carpartService;
```  

Indítsuk el a Config és Eureka szervert, majd a Creator Ui-t. 
Ekkor, a többi szolgáltatás futásának hiányában a default értékek jelennek meg a felületen.

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro8-1.png "diagram")

Miután elindítjuk az Engine szolgáltatás is és sikeresen regisztrálja magát (kb 30 sec) az Eureka Serverhez, a default értékek 
helyett a szolgáltatás által visszadott érték jelenik meg. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro8-2.png "diagram")

Monitorozáshoz a [Hystrix Dashboard](http://techblog.netflix.com/2012/12/hystrix-dashboard-and-turbine.html) használható. 

Forráskód eléhető [itt](https://github.com/zlaval/CarCreatorMicroservice/tree/v0.8.1). 

Az előző részben kiírt feladat megoldása [itt](https://github.com/zlaval/CarCreatorMicroservice/tree/v0.8) található.
