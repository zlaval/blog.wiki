Gyakran találkozni egységtesztekkel, melyek nem tesztelik megfelelően a programkódot. 
Akár véletlen hiba, akár tudatos - _coverage növelés_ -, az ilyen tesztek károsak, 
hisz a statisztika azt mutatja, a szoftver működőképes, közben lehetséges, hogy hemzseg a hibáktól. 
Erre a problémára próbálnak megoldást nyújtani a mutációs tesztek. A PIT egy mutációs teszt rendszer, 
mely a fordítás során létrejött byte kódból mutációkat generál. Ezekben bizonyos dolgokat megváltoztat 
(például kicserél bizonyos operátorokat, megváltoztat értékeket...), majd újra megfuttatja az egységteszteket. 
Amennyiben adott teszt a mutáció után is sikeres, akkor a teszt nem fedi le megfelelően a funkciót. 
_Megjegyzés: a tesztek összessége számít, nem tesztenként vizsgálja a megfelelőséget._

### Példa:

Az _isPositive_ metódus eldönti egy egész számról, pozitív-e (a példa kedvéért a _nulla értékre true-val_ tér vissza). 
    
```java   
public boolean isPositive(int number) {
    if (number >= 0) {
        return true;
    } else {
        return false;
    }
}
```     

Elkészítjük a tesztet a fenti metódushoz: 
    
```java    
@Test
public void testPositive() {
    boolean shouldBeTrue = testableClass.isPositive(1);
    assertTrue(shouldBeTrue);
    boolean shouldBeFalse = testableClass.isPositive(-1);
    assertFalse(shouldBeFalse);
}
 ```   

A teszt az _isPositive_ metódust _100%-ban lefedi,_ mégsem megfelelő. 
Nem teszteljük a szélsőséges eseteket, jelent esetben az _if_ feltételben az egyenlőséget. 
PIT tesztet futtatva azonnal fény derül a problémára. 
A _ConditionalsBoundaryMutator_ mutációval (mely az _if_ kifejezésben a _**> =**_ jelet _**>**_ jelre cseréli) 
a teszt továbbra is sikeres. Négy mutációból 3 _KILLED_ (ez azt jelenti, hogy a mutáció után a teszt sikertelen, 
tehát jó a teszt, nem verhető át) és 1 _SURVIVED_ , tehát sikeres a teszt az _isPositive_ hibás eredménye ellenére. 

```text
********************************************************************************
- Statistics
********************************************************************************
>> Generated 4 mutations Killed 3 (75%)
>> Ran 4 tests (1 tests per mutation)
********************************************************************************
- Mutators
********************************************************************************
> org.pitest.mutationtest.engine.gregor.mutators.ConditionalsBoundaryMutator
>> Generated 1 Killed 0 (0%)
> KILLED 0 SURVIVED 1 TIMED_OUT 0 NON_VIABLE 0
> MEMORY_ERROR 0 NOT_STARTED 0 STARTED 0 RUN_ERROR 0
> NO_COVERAGE 0
********************************************************************************
> org.pitest.mutationtest.engine.gregor.mutators.ReturnValsMutator
>> Generated 2 Killed 2 (100%)
> KILLED 2 SURVIVED 0 TIMED_OUT 0 NON_VIABLE 0
> MEMORY_ERROR 0 NOT_STARTED 0 STARTED 0 RUN_ERROR 0
> NO_COVERAGE 0
********************************************************************************
> org.pitest.mutationtest.engine.gregor.mutators.NegateConditionalsMutator
>> Generated 1 Killed 1 (100%)
> KILLED 1 SURVIVED 0 TIMED_OUT 0 NON_VIABLE 0
> MEMORY_ERROR 0 NOT_STARTED 0 STARTED 0 RUN_ERROR 0
> NO_COVERAGE 0
********************************************************************************

``` 

Ahhoz hogy a teszt megfelelően működjön, vizsgálnunk kell, mi történik ha az egyenlőség érvényesül. 
A javított teszt már megfelelő, mindhárom lehetőséget vizsgálja: 
    
```java  
@Test
public void testPositiveAllVariation() {
    boolean shouldBeTrue = testableClass.isPositive(1);
    assertTrue(shouldBeTrue);
    boolean shouldBeTrueAgain = testableClass.isPositive(0);
    assertTrue(shouldBeTrueAgain);
    boolean shouldBeFalse = testableClass.isPositive(-1);
    assertFalse(shouldBeFalse);
}
```  

Az PIT által jelenleg támogatott mutátorok [itt](http://pitest.org/quickstart/mutators/) találhatóak.
 
A PIT teszt futtatást integrálhatjuk akár [SonarQube](https://www.sonarqube.org/)-val. 
 
Készíthetünk riportokat a teszt eredményekről: 

![picture alt](https://github.com/zlaval/blog/blob/master/img/pit1.png "diagram")

![picture alt](https://github.com/zlaval/blog/blob/master/img/pit2.png "diagram") 

A forráskód megtalálható [GitHubon ](https://github.com/zlaval/PitTestDemo)

Futtatáshoz a következő parancsot használjuk: 
```text
mvn clean package org.pitest:pitest-maven:mutationCoverage [/code] 
```

A PIT dokumentációja elérhető a [hivatalos oldalon](http://pitest.org/).
