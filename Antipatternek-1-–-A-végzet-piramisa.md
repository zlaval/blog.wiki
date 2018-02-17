Régi probléma a programozásban többszintű beágyazásoknál, például callbackeknél, elágazásoknál, streameknél az egyre és egyre jobbra tartó behúzások sorozata. Sajnos könnyen belefuthatunk hasonló, több tucat soros kódokba. 
Ebben az esetben a kód jobb oldala a piramisok lépcsőzetes falára hasonlít, innen kapta a Pyramid of Doom (A végzet piramisa) nevet. 
Az ilyen kódot nehéz olvasni és értelmezni. Nézzünk egy kisebb példát (ha valaki szeretné, távolítsa el a 
_myPlace_ és _myFavoriteVillage_ változókat és helyettesítse be a generátorokat a konstruktorokba a még szörnyűbb eredmény érdekében). 
    
```java    
generatePerson(() -> {
    Address myPlace = generateAddress(() -> {
        City myFavoriteVillage = generateCity(() -> {
            return new City("Noszlop", 8456);
        });
        return new Address(myFavoriteVillage, "Cool streer", 7);
    });
    return new Person("John Doe", 1990, myPlace);
});
```    

Látható, ahogy az egymásba ágyazott supplierek formálják a piramist. A kód több felelősséggel is rendelkezik, 
így könnyen refaktorálható és olvashatóbbá tehető. Szervezzük ki az egyes suppliereket és generátorokat külön metódusba. 
    
```java   
public void refactoredExample() {
    generatePerson(personSupplier());
}

private Address getGeneratedAddress() {
    return generateAddress(addressSupplier());
}

private City getGeneratedCity() {
    return generateCity(citySupplier());
}

private Supplier<Person> personSupplier() {
    return () ->
          new Person("John Doe", 1990, getGeneratedAddress());
}

private Supplier<Address> addressSupplier() {
    return () ->
          new Address(getGeneratedCity(), "Cool streer", 7);
}

private Supplier<City> citySupplier() {
    return () ->
          new City("Noszlop", 8456);
}
``` 

Sokkal olvashatóbb, tisztább és könnyebben értelmezhető kódot kaptunk. Természetesen nem muszáj ennyire szétdarabolni a kódot. 
Ha a supplier a példához hasonlóan kicsi, teljesen jó megoldás, ha a getGenerated* metódusok törzsében deklaráljuk. Pl: 
    
```java    
public void refactoredExample() {
    generatePerson(() ->
         new Person("John Doe", 1990, getGeneratedAddress()));
}

private Address getGeneratedAddress() {
    return generateAddress(() ->
         new Address(getGeneratedCity(), "Cool streer", 7));
}

private City getGeneratedCity() {
    return generateCity(() ->
         new City("Noszlop", 8456));
}
```    

Érdemes a callbackeket, nagyobb lambdákat, egymásba ágyazott elágazásokat külön metódusokba kiszervezni. 
Ahol lehet használjunk method referenciát lambda kifejezés helyett. Ha sok ciklus, elágazás van egymásba ágyazva, 
érdemes refaktorálni, esetleg újra átgondolni, nem bonyolítottuk-e túl a dolgot.
 
A teljes forráskód [itt](https://github.com/zlaval/PyramidOfDoom) található.
