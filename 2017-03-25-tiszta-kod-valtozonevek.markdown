Tiszta kód az alapja a könnyen érthető, módosítható és fenntartható forráskódnak. 
Ehhez a változónevek helyes megválasztása nagyon fontos. Gyakran találkozni olyan nevekkel,
melyek semmit nem árulnak el a változó szerepéről. Az ilyen kódot nehéz olvasni és nehéz értelmezni is, 
ezért fontos a beszédes nevek használata. 
    
```java 
int a; //number of senior students
```      

A kód olvasójának semmit nem árul el a változó neve, míg meg nem nézi a kommentet (a végzős diáákok száma).
 Ha rendes változónevet választunk, feleslegessé válik a komment. 
    
```java   
int numberOfSeniorStudents;
```       

Nézzünk egy példát: 
    
```java    
for (Student s : findFromDb()) {
    if (s.getGrade() == 4) {
        a++;
    }
}
```      

Nem könnyű kitalálni mi történik a kódban, pedig csak pár sor. 
Mi található a listában? Miért vizsáljuk a grade értékét négyr? Miért növeljük az 'a' változót? 
Nézzük meg ugyanezt a kódot beszédes változónevekkel. 
    
```java    
private static final int GRADUATE_YEAR = 4;

[...]

for (Student student : findAllStudentFromDb()) {
    if (student.getGrade() == GRADUATE_YEAR) {
        numberOfSeniorStudents++;
    }
}
```      

Így már könnyen kitalálható, a metódus a végzős diákok számát kalkulálja ki.
 
Az előző példában látható: 
    
```java    
s.getGrade() == 4
```       

A '4' itt egy úgynevezett mágikus szám. 
Nem ismerjük a funkcióját, nem tudjuk mire-, és miért ezt a számot használják.
A hasonló kódban elrejtett számokat érdemes kirefakrotálni konstansként olyan névvel, amely elárulja mire való.
  
Ne használjunk olyan rövidítéseket, melyek nem tartoznak a domain tudáshoz. 
    
```java   
int accntNmbr;
```      

Nem biztos hogy a kód olvasója egyből tudja mit rejt a változó. 
Használjunk könnyen kiejthető neveket a rövidítések helyett. 
    
```java  
int accountNumber;
```      

Ne használjunk előtagokat a változók neveihez. 
    
```java   
int m_birthDay;
``` 

Régebben így jelölték az osztályváltozókat (member variable). 
Manapság minden kódszerkesztő külön színnel tudja megjeleníteni az egyes változótípusokat, így feleslegessé vált az eféle előtag. 
A változónevek könnyebben kereshetővé válnak, ha nem ugyanazt a prefixet használjuk. 

([Hungarian notation](https://hu.wikipedia.org/wiki/Magyar_jel%C3%B6l%C3%A9s)) 

Típusos nyelveknél szintén felesleges a típust a változó után írni, hisz látható milyen típusról van szó. 
    
```java    
List<Student> studentList;
```     

Egyszerűbb és tisztább a következő: 
    
```java 
List<Student> students;
```     

Figyeljünk a könnyen összetéveszthető számok és betűk használatára literáloknál és változóneveknél. 
    
```java  
long number = 100l;
```       

Sokaknak fel sem tűnt, 100 (száz) a number változó értéke és nem 1001 (ezeregy). Ilyen esetben a nagybetűs változat segíthet. 
    
```java   
long number = 100L;
```      

Változónévként használva: 
    
```java   
int lO = 100;
int sum = 10+lO;
```     

Nyugodtan használjuk a szakkifejezéseket akár változóneveknél, metódusoknál vagy osztályoknál is. 
Ezeket mindenki ismerni fogja. Pl: _CarFactory_ osztályról rögtön tudjuk, 
a Factory tervezési mintát valósítja meg és különböző típusú autó objektumokkal tér vissza.
Egy adott fogalomra ugyanazt a kifejezést használjuk. Pl egy autó ne legyen egyszer car egyszer automobile,
vagy a db lekérdező metódus neve ne legyen egyszer _findByXXX_ , utána _loadByXXX_ vagy _selectByXXX_. 
Ne használjunk hasonló neveket, mert könnyű őket összetéveszteni. 

```text
accountAddressNumberManager
accountAddressNameManager
```

Próbáljunk törekedni a minél beszédesebb kódra és olyan változónevekre, amelyek jól körülírják, mit tárol a változó. 
Ne sajnáljuk az időt a név kitalálására, később mindenki hálás lesz érte. 

A forráskód letölthető [innen](https://github.com/zlaval/CleanCode).
