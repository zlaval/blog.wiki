A Gradle egy nyílt forráskódú, projectépítés automatizáló eszköz. A Maven mellett jelenleg az egyik legnépszerűbb ilyen szoftver, 
azonban XML helyett Groovy (vagy Kotlin) nyelvet használ a feladatok leírására, mely egy dinamikus, script típusú programozási nyelv Java platformra. 
Ebben a bejegyzésben a projectépítés és függőségkezelés alapjait nézzük át. 

Hogy mire jó egy ilyen eszköz? Képzeljük el, ha minden függőséget interneten kellene megkeresnünk.
A programkönyvtárak verziójára figyelni. Bemásolni a projectbe a megfelelő helyre. Esetleg verziókezelőbe commitolni, 
hogy a csapattagoknak ne kelljen újra megkeresni mindent. A bemásolt függőségektől természetesen megnő a project mérete. 
Ha kézzel kellene lefordítani a projectet, összeállítani az archive fájlt (pl jar). 
Ezt az egész folyamatot kiváltja a Gradle. 

Első lépésként hozzunk létre egy új Gradle projectet. Az egyszerűség kedvéért ezt IntelliJ segítségével tegyük 
(bátrabbak használhatnak terminalt is). Az IDE létrehozza az alap könyvtárstruktúrát és egy _gradle.build_ fájlt. 
Ez a fájl lesz a projectünk leírója. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/Image%201.png "diagram")

A képen látható módon válasszuk ki a Gradlet. A következő képernyőn meg kell adnunk a _GroupId-_ t és _ArtifactId_ -t. 
A groupId egyedien azonosítja a projectet, emiatt szükséges egy jó névkonvenció. Általánosan elfogadott a csomagstruktúra 
domainjét használni _(pl: com = company [vállalat], zlrx = a vállalat neve vagy rövidítése, javadevzed = a project neve)_. 
Az artifactId az adott modult azonosítja a projecten belül, valamint ez lesz az archive (pl: jar) neve. 
A version pedig a project aktuális verziószáma. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/Image%202.png "diagram")

El is készült a projectünk. A Gradle java pluginjának alapbeállítása a Maven által meghatározott projectstruktúrát használja. 
A forráskód a _src/main/java,_ a tesztkód a _src/test/java_ mappába kerül. Az egyéb, a project által használt fájlok pedig 
a _src/main/resources_ illetve _src/test/resources_ mappákba. A projectépítés után a _build_ könyvtárban találjuk a lefordított fájlokat, 
összállított archívumokat. Nézzük meg az IDE által generált build.gradle file tartalmát (a felesleges sorokat eltávolítva). 

```groovy
group 'com.zlrx.javadevzed'
version '1.0-SNAPSHOT'
 
apply plugin: 'java'
 
repositories {
    mavenCentral()
}
```

Az első sor az általunk megadott groupId-t tartalmazza, ezt követi a verzió. A kiemelt sor a legfontosabb számunkra. 
A _java_ plugin definiálja a java project építéséhez szükséges feladatokat ( _task_ ).
Gradle build során különböző taskok futnak egymás után, melyek az építés egyes fázisait végzik. 
A taskok adott sorrendben végrehajtódva adják meg a végső kimenetet (esetünkben a jar fájlt). 
Mivel a java projectek építése jól általánosítható, így nem szükséges mindig újra és újra megírni az egyes taskokat. 
A legtöbb esetben elég az előre megírt és importált pluginokat használni, melyek tartalmazzák a legáltalánosabb feladatokat. 
Az utolsó három sor definiálja, hol található a függőségek feloldásához szükséges könyvtárgyűjtemény. 
Legismertebb a Maven központi gyűjteménye, mely [itt](https://mvnrepository.com/) és [itt](https://search.maven.org/) böngészhető. 

A build.gradle mellett található egy settings.gradle fájl, mely a project nevét tartalmazza. 
Ez az, amit artifactIdként megadtunk. 

```groovy
rootProject.name = 'gradle-basics'
``` 

A felépített archive ezt a nevet kapja. Természetesen ezt megváltoztathatjuk. 
Vegyük fel a build.gradle fájl végére a következő sort: 

```groovy
archivesBaseName = 'mygradlesoftware' 
```

Az idézőjelek között megadott szöveg lesz a jar fájl neve. 

Nézzük meg, milyen feladatokat ír le a java plugin. Ehhez írjuk be konzolba a következő parancsot 
(telepített és beállított gradle szükséges). 

```groovy
gradle build
``` 

Vagy a képen látható módon, jobb oldalon kattintsunk a Gradle ikonra. A megnyíló ablak tetején válasszuk ismét a Gradle ikon, 
majd írjuk be a Task ablakba a _build_ parancsot. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/Image%203.png "diagram")

A következő kimenetet kapjuk: 

```text
:compileJava
:processResources
:classes
:jar
:assemble
:compileTestJava
:processTestResources
:testClasses
:test
:check
:build
```
 
Nézzük mi is történt.  

Feladat megnevezése | Leírás  
:---:|:---: 
:compileJava | Lefordulnak a src/main/java alatt található forrásfájlok  
:processResources | A resourceok bemásolódnak a termék resources mappájába  
:classes | Összeáll a termék class és resources mappája  
:jar | Összáll a jar fájl  
:assemble | Összeáll az összes archive, pl jar és az egyéb, hozzáadott típusok is  
:compileTestJava | Lefordulnak a teszt forrásfájlok  
:processTestResources | Bemásolódnak a teszt resourceok a test resources mappába  
:testClasses | Összeáll a teszt class és resources mappája  
:test | Lefutnak a unit tesztek  
:check | Lefutnak az ellenörző taskok  
:build | Végrehajtódik a teljes építés  

Hozzunk létre egy Main.java osztályt, majd indítsuk el újra a buildet. Az alábbi képen látható a kimenet.
A build mappán belül megtaláljuk a Main osztályunkat lefordítva, valamint a libs alkönyvtárban a projectünkből épült jar fájlt is. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/Image%204.png "diagram")

Ha szeretnénk a build mappánkat kitakarítani, megtehetjük az alábbi parancsal: 

```groovy
gradle clean
```

Ez minden gradle által létrehozott fájlt töröl. 

### **Függőségkezelés:**

Fejlesztés során jellemzően külső könyvtárakat is használunk. Ezek kezelését jelentősen megkönnyíti a Gradle. 
Tegyük fel, sms visszaigazoláshoz szeretnénk random stringet előállítani. Tudjuk, hogy az Apache által publikált lang3 
csomat tartalmaz egy könnyen használható util osztályt, mellyel ez könnyedén megvalósítható. 
Keressük meg a függőséget Maven repositoryban.

![picture alt](https://github.com/zlaval/blog/blob/master/img/Image%205.png "diagram")

Bemásoljuk a repository Gradle füle alatt található bejegyzést a build.gradle fájlunkban lévő dependencies blokkba és már használhatjuk 
is a csomagot. 
    
```groovy
dependencies {
 compile group: 'org.apache.commons', name: 'commons-lang3', version: '3.5'
}
```    

A dependencies blokkon belül található könyvtárak automatikusan bekerülnek a projectbe.
A group, name és version egyedien azonosítja a letöltendő függőséget. A compile pedig megadja a hatáskörét. 
A compile scope-pal megadott függőségekre fordításkor és futtatáskor is szükség van. A testCompile hatáskörrel definiáltak a 
tesztek fordításánál kellenek, de az éles kód fordításához nem. Természetesen sok beépített és pluginként hozzáadható scope érhető el. 
Érdemes átböngészni a dokumentációt. Ha mindent jól csináltunk, megjelent a fejlesztőkörnyezetünkben a külső könyvtár.
 
![picture alt](https://github.com/zlaval/blog/blob/master/img/Image%206.png "diagram")
 
Már használtajuk is: 

```java
package com.zlrx.javadevzed.gradlebasics;
 
import org.apache.commons.lang3.RandomStringUtils;
 
public class Main {
    public static void main(String[] args) {
       String randomString = RandomStringUtils.randomAlphabetic(8);
       System.out.println(randomString);
    }
}
```

Bárkivel megosztjuk a szoftverünket, elég csak a tiszta forráskódot odaadni, a Gradle gondoskodik a többiről. 
Később megnézzük az egyedi taskok létrehozását és a project felépítés kezelését is. 

Forráskód [GitHubon](https://github.com/zlaval/GradleBasic). 

Hasznos linkek: [Gradle dokumentáció](https://gradle.org/docs) [Maven dokumentáció](http://maven.apache.org/guides/) [Groovyról részletesebben](http://groovy-lang.org/documentation.html)
