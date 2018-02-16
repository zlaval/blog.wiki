A fejlesztéshez [IntelliJ IDE Ulitamate](https://www.jetbrains.com/idea/download/) verzióját használjuk, mely 90 napig ingyenesen használható. 
A project létrehozása hasonló a [Spring Boot: Egyszerű webalkalmazás](https://github.com/zlaval/blog/wiki/Spring-Boot,-egyszer%C5%B1-webalkalmaz%C3%A1s-l%C3%A9trehoz%C3%A1sa) 
bejegyzésben megismerthez, azzal a különbséggel, hogy most egy többmodulos rendszert alkotunk. 
Az egyes modulok külön futtatható jarok lesznek és illeszkednek az 
[előző részben](https://github.com/zlaval/blog/wiki/Microservicek-1.-r%C3%A9sz-%E2%80%93-Bevezet%C3%A9s-%C3%A9s-architekt%C3%BAra) 
megismert architektúrára. 

Hozzunk létre egy új projectet. Válasszuk a _Spring Initializr_ típust. A következő képernyőt töltsük ki az ábrán láthatóhoz hasonlóan.

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro2-1.png "diagram") 

A követő képernyőn ne válasszunk ki semmilyen függőséget. 

![picture alt](https://github.com/zlaval/blog/blob/master/img/micro2-2.png "diagram") 

El is készült a project. Állítsuk össze a _gradle.build_ fájlt az alábbiak szerint: 
    
```groovy
buildscript {
    ext {
        springBootVersion = '1.5.2.RELEASE'
    }
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:${springBootVersion}")
    }
}

allprojects {
    apply plugin: 'idea'
}

subprojects {
    apply plugin: 'java'
    apply plugin: 'org.springframework.boot'

    targetCompatibility = 1.8
    sourceCompatibility = 1.8

    repositories {
        mavenCentral()
    }

    dependencyManagement {
        imports {
            mavenBom "org.springframework.cloud:spring-cloud-dependencies:Camden.SR6"
        }
    }

}
 ```   

A _buildscript_ blokk az építés folyamán szükséges függőségeket tartalmazza. 
Nekünk a Spring Boot Gradle pluginra van szükségünk, mely tartalmazza a Boot buildhez szükséges taskokat. 

Az _allprojects_ blokk tartalma minden modulra alkalmazva lesz, míg a _subprojects_ tartalma csak az alprojektekre. 
A mavenBomban megadott spring-cloud-dependencies egy Bill of Material függőség, mely kötegelve tartalmazza az 
összes Spring Cloud függőséget amire szükségünk lehet, így nem kell egyesével importálni. 

Elkészült a főprojekt. Az src mappát nyugodtan törölhetjük, nem lesz ár szükség. 
A következő bejegyzésben elkészítjük a konfigurációs-, és az euréka szervert. 

A forrás elérhető [GitHubon](https://github.com/zlaval/CarCreatorMicroservice/tree/v0.2)
