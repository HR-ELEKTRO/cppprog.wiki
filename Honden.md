# Extra voorbeelden bij het dictaat Objectgeoriënteerd Programmeren in C++

Op deze pagina vind je enkele extra voorbeelden over overerving en polymorfisme. Deze voorbeelden zijn bedoeld om je een beter begrip te geven van deze lastige onderwerpen. Deze voorbeelden zijn echter niet praktisch toepasbaar. Als je op zoek bent naar meer praktische voorbeelden uit de Elektrotechniek, zie dan [paragraaf 4.7](Dictaat_OPinCpp_ebook.pdf#section.4.7) en [paragraaf 4.8](Dictaat_OPinCpp_ebook.pdf#section.4.8) van het dictaat. 

## [Voorbeeld 1](../blob/master/progs/Honden1.cpp)

Laten we eerst een eenvoudige UDT (User-defined Data Type) `Hond` definiëren:

![Beagle.svg](Beagle.svg)

```C++
class Hond {
public:
    explicit Hond(string_view n);
    ~Hond();
    void set_naam(string_view n);
    void blaf() const;
private:
    string naam;
};
```

De memberfuncties worden als volgt gedefinieerd: 

```C++
Hond::Hond(string_view n): naam {n} {
    println("Hoera {} is geboren!", naam);
}

Hond::~Hond() {
    println("Helaas, {} is gestorven.", naam);
}

void Hond::set_naam(string_view n) {
    naam = n;
}

void Hond::blaf() const {
    println("Blaf blaf");
}
```

Je kunt nu als volgt een object van de class `Hond` aanmaken: 

```C++
    Hond h1 {"Fikkie"};
```

Op het moment dat deze hond wordt aangemaakt verschijnt de volgende uitvoer:

```
Hoera, Fikkie is geboren!
```

Deze hond kun je als volgt laten blaffen: 

```C++
    h1.blaf();
```

Uitvoer: 

```
Blaf blaf
```

Je kunt de naam van deze hond als volgt veranderen: 

```c++
    h1.set_naam("Kees");
```

Het is ook mogelijk om een 'constante' hond aan te maken. 

```C++
    const Hond h2 {"Leika"};
```

Uitvoer: 

```
Hoera, Leika is geboren!
```

Deze hond kun je ook laten blaffen: 

```C++
    h2.blaf();
```

Uitvoer:

```
Blaf blaf
```

Als je echter de naam van deze hond wil veranderen dan geeft de compiler de volgende foutmelding: 

```C++
    h2.set_naam("Lex");
//  error: passing 'const Hond' as 'this' argument discards qualifiers
```

Als de honden worden verwijderd verschijnt de volgende uitvoer: 

```
Helaas, Leika is gestorven.
Helaas, Kees is gestorven.
```

Vragen: 

- Wat is de betekenis van de memberfunctie `Hond` , hoe wordt deze speciale memberfunctie genoemd en wanneer wordt deze speciale memberfunctie aangeroepen? Antwoord: zie [dictaat paragraaf 2.4](Dictaat_OPinCpp_ebook.pdf#section.2.4).

- Wat is de reden voor het gebruik van, en de betekenis van, `explicit` voor de constructor van `Hond`?  Antwoord: zie [dictaat paragraaf 2.6](Dictaat_OPinCpp_ebook.pdf#section.2.6)  en [paragraaf 19.2](Dictaat_OPinCpp_ebook.pdf#section.19.2).

- Waarom is als parameter van de constructor het type `string_view` gebruikt in plaats van `string` of `const string&`? Antwoord: zie [dictaat paragraaf 15.16](Dictaat_OPinCpp_ebook.pdf#section.15.16).

- Wat is de betekenis van de memberfunctie `~Hond` , hoe wordt deze speciale memberfunctie genoemd en wanneer wordt deze speciale memberfunctie aangeroepen? Antwoord: zie [dictaat paragraaf 5.3](Dictaat_OPinCpp_ebook.pdf#section.5.3).

- Waarom is het datamember `naam` private gedefinieerd. Antwoord: zie [dictaat paragraaf 2.2](Dictaat_OPinCpp_ebook.pdf#section.2.2).

- Waarom is het type `string` gebruikt en geen character array (zoals je in C gewend was). Antwoord: zie [dictaat paragraaf 1.10](Dictaat_OPinCpp_ebook.pdf#section.1.10).

- Kun je de memberfunctie `setNaam` ook als volgt definiëren?     

  ```C++
  void Hond::setNaam(string n) {
     naam = n;
  }
  ```

  Welk effect heeft dit bij het uitvoeren van het programma? Antwoord: zie [dictaat paragraaf 2.16](Dictaat_OPinCpp_ebook.pdf#section.2.16).

- Kun je de memberfunctie `setNaam` ook als volgt definiëren?     

  ```C++
  void Hond::setNaam(const string& n) {
     naam = n;
  }
  ```

  Welk effect heeft dit bij het uitvoeren van het programma? zie [dictaat paragraaf 15.16](Dictaat_OPinCpp_ebook.pdf#section.15.16).


- Kun je de memberfunctie `setNaam` ook als volgt definiëren? Antwoord: nee, deze syntax is alleen toegestaan bij een constructor, zie [dictaat paragraaf 2.4](Dictaat_OPinCpp_ebook.pdf#section.2.4).

  ```C++
  void Hond::setNaam(const string& n): naam {n} {
  }
  ```

- Hoe weet de compiler dat je `h1` wel de message `setNaam` kunt sturen maar `h2` niet? Antwoord: zie [dictaat paragraaf 2.9](Dictaat_OPinCpp_ebook.pdf#section.2.9).

- Wat is de betekenis van `const` achter de declaratie van de memberfunctie `blaf`? Antwoord: zie [dictaat paragraaf 2.9](Dictaat_OPinCpp_ebook.pdf#section.2.9).

## [Voorbeeld 2](../blob/master/progs/Honden2.cpp) 

We gaan het programma uitbreiden. Er komt een nieuwe soort hond bij: de teckel. Een `Teckel` is een `Hond` dus je kunt overerving, zie [dictaat hoofdstuk 4](Dictaat_OPinCpp_ebook.pdf#chapter.4), toepassen: 

```C++
class Teckel: public Hond {
public:
    explicit Teckel(string_view n);
    ~Teckel();
    void blaf() const;
};
```

De constructor kan niet als volgt gedefinieerd worden: 

```C++
Teckel::Teckel(const string& n): naam {n} {
//  error: class 'Teckel' does not have any field named 'naam'
    println("Er is een Teckel geboren!)";
}
```

De foutmelding is nog iets uitgebreider. De oorzaak van de fout is dat de membervariabele `naam` private is. Dus alleen de memberfuncties van `Hond` kunnen deze variabele veranderen. Je kunt echter vanuit de initialisatielijst van een afgeleide class de constructor van de base class aanroepen:

```C++
Teckel::Teckel(const string& n): Hond {n} {
    println("Er is een Teckel geboren!");
}
```

De destructor en de functie `blaf` kunnen als volgt gedefinieerd worden: 

```C++
Teckel::~Teckel() {
    println("Er is een Teckel gestorven.");
}

void Teckel::blaf() const {
    println("Kef kef");
}
```

Je kunt nu een gewone hond aanmaken en laten blaffen: 

```C++
    Hond h1 {"Fikkie"};
    h1.blaf();
```

Uitvoer: 

```
Hoera, Fikkie is geboren!
Blaf blaf
```

Je kunt ook een teckel aanmaken en laten blaffen: 

```C++
    Teckel h2 {"Biefie"};
    h2.blaf();
```

Uitvoer: 

```
Hoera, Biefie is geboren!
Er is een Teckel geboren!
Kef kef
```

Je ziet duidelijk dat de constructor van `Hond` vanuit de constructor van `Teckel` wordt aangeroepen.  Zie [dictaat paragraaf 4.5](Dictaat_OPinCpp_ebook.pdf#section.4.5).

Omdat een `Teckel` een `Hond` is kun je een `Hond&` naar een `Teckel` laten refereren. We noemen z'n reference polymorf omdat hij naar objecten van verschillende typen kan refereren. 

```C++
    Teckel h3 {"Harry"};
    Hond& hr {h3};
```

Als je deze hond laat blaffen m.b.v. de reference, dan krijg je echter niet het gewenste resultaat:

```C++
    hr.blaf();
```

Uitvoer: 

```
Hoera, Harry is geboren!
Er is een Teckel geboren!
Blaf blaf
```

Deze `Hond&` die refereert naar de teckel `Harry` blaft dus **niet** zoals een teckel behoort te blaffen! 

Omdat een `Teckel` een `Hond` is kun je een `Hond*` naar een `Teckel` laten wijzen. We noemen z'n pointer polymorf omdat hij naar objecten van verschillende typen kan wijzen. 

```C++
    Hond* hp {new Teckel("dynamic_Harry")};
```

Als je deze hond laat blaffen m.b.v. de pointer, dan krijg je echter niet het gewenste resultaat:

```C++
    hp->blaf(); // dit is een verkorte notatie voor (*hp).blaf();
```

Uitvoer: 

```
Hoera, dynamic_Harry is geboren!
Er is een Teckel geboren!
Blaf blaf
```

Deze `Hond*` die wijst naar de teckel `dynamic_Harry` blaft dus **niet** zoals een teckel behoort te blaffen! 

Ook als je de teckel `dynamic_Harry` verwijdert, krijg je niet het gewenste resultaat: 

```C++
    delete hp;
```

Uitvoer: 

```
Helaas, dynamic_Harry is gestorven.
```

Je ziet dat nu alleen de destructor van `Hond` wordt aangeroepen terwijl je zou verwachten dat eerst de destructor van `Teckel` wordt aangeroepen. 

Het tot slot verwijderen van `h2` en `h1` geeft de volgende uitvoer: 

```
Er is een Teckel gestorven.
Helaas, Biefie is gestorven.
Er is een Teckel gestorven.
Helaas, Fikkie is gestorven.
```

Je ziet dat vanuit de destructor van de derived class `Teckel` automatisch de destructor van de base class `Hond` wordt aangeroepen. Zie [dictaat paragraaf 5.4](Dictaat_OPinCpp_ebook.pdf#section.5.4).

## [Voorbeeld 3](../blob/master/progs/Honden3.cpp)

In het voorgaande voorbeeld heb je gezien dat als je de **gewone** memberfunctie `blaf` aanroept via een `Hond&` of `Hond*` dat dan altijd de functie `Hond::blaf` wordt aangeroepen. Ook als de reference of pointer naar een `Teckel` refereert of wijst! De compiler vertaalt de aanroep gewoon naar een "jump to subroutine" in machine code. En de aanroep komt dus altijd bij dezelfde code uit. Dit wordt *compile-time binding* of ook wel *static binding* genoemd. Dat is natuurlijk niet de bedoeling: een teckel moet altijd blaffen als een teckel. 

De oplossing ligt in het gebruik van een **virtuele** functie. Als een functie virtueel is dan wordt bij het aanroepen van deze functie tijdens het uitvoeren van het programma een "message" naar de receiver gestuurd. Dit wordt *run-time binding* of ook wel *dynamic binding* of *late binding* genoemd, zie [dictaat paragraaf 4.3](Dictaat_OPinCpp_ebook.pdf#section.4.3). 

De class `Hond` moet nu dus als volgt gedeclareerd worden: 

```C++
class Hond {
public:
    explicit Hond(string_view n);
    virtual ~Hond();
    void set_naam(string_view n);
    virtual void blaf() const;
private:
    string naam;
};
```

De definitie van de memberfuncties veranderd **niet**. (Het keyword `virtual` kan alleen in class declaraties worden gebruikt.) 

De class `Teckel` kan dan als volgt gedeclareerd worden: 

```C++
class Teckel: public Hond {
public:
    explicit Teckel(string_view n);
    ~Teckel() override;
    void blaf() const override;
};```

Het gebruik van het keyword `virtual` is hier niet nodig (mag wel). Als een memberfunctie eenmaal `virtual` is dan blijft hij `virtual`. Het opnieuw definiëren van een virtual memberfunctie wordt **overridding** genoemd. Dit mag je aangeven met het keyword `override` (hoeft niet), zie [dictaat paragraaf 18.3](Dictaat_OPinCpp_ebook.pdf#section.18.3).

Omdat een `Teckel` (nog steeds) een `Hond` is kun je een `Hond&` weer naar een `Teckel` laten refereren.

```C++
    Teckel h3 {"Harry"};
    Hond& hr {h3};
```

Als je deze hond, m.b.v. de reference, laat blaffen krijg je nu wel het gewenste resultaat: 

```C++
    hr.blaf();
```

Uitvoer: 

```
Hoera, Harry is geboren!
Er is een Teckel geboren!
Kef kef
```

Deze teckel blaft dus zoals een teckel behoort te blaffen! 

Omdat een `Teckel` (nog steeds) een `Hond` is kun je een `Hond*` weer naar een `Teckel` laten wijzen.

```C++
    Hond* hp {new Teckel("dynamic_Harry")};
```

Als je deze hond, m.b.v. de pointer, laat blaffen krijg je nu wel het gewenste resultaat: 

```C++
    hp->blaf(); // dit is een verkorte notatie voor (*hp).blaf();
```

Uitvoer: 

```
Hoera, dynamic_Harry is geboren!
Er is een Teckel geboren!
Kef kef
```

Deze teckel blaft dus zoals een teckel behoort te blaffen! 

Ook als je de teckel `dynamic_Harry` verwijdert, krijg je nu het gewenste resultaat: 

```C++
    delete hp;
```

Uitvoer: 

```
Er is een Teckel gestorven.
Helaas, dynamic_Harry is gestorven.
```

Je ziet dat nu keurig de destructor van `Teckel` wordt aangeroepen (die automatisch de destructor van `Hond` aanroept). 

Conclusies: 

- De destructor van een base class moet altijd `virtual` zijn, zie [dictaat paragraaf 5.5](Dictaat_OPinCpp_ebook.pdf#section.5.5). 
- Alleen memberfuncties die in de base class `virtual` zijn gedeclareerd kun je in een afgeleide class opnieuw definiëren (*overridden*). Een gewone memberfunctie kun je ook wel opnieuw definiëren (dat heet dan *overloaden*) maar dat moet je **niet** doen omdat polymorfisme alleen maar werkt bij `virtual` memberfuncties, zie [dictaat paragraaf 18.1](Dictaat_OPinCpp_ebook.pdf#section.18.1).

## [Voorbeeld 4](../blob/master/progs/Honden4.cpp)

Als je een virtuele memberfunctie override dan moeten de naam, de types van de parameters en het al dan niet `const` zijn, exact hetzelfde zijn. Als er een verschil is dan krijg je er 'gewoon' een nieuwe memberfunctie bij. Als je de class `Teckel` bijvoorbeeld als volgt definieert:

```C++
class Teckel: public Hond {
public:
    explicit Teckel(string_view n);
    ~Teckel() override;
    void blaft() const; // OOPS foutje
};
```

Dan heeft een `Teckel` een memberfunctie `blaf()` overgeërft van de basisklasse `Hond` en een nieuwe in `Teckel` gedefinieerde memberfunctie `blaft()` (met een extra `t`). 

Als je een object `h1` van deze klasse `Teckel` aanmaakt en dit object laat blaffen door de memberfunctie `blaf()` aan te roepen:

```C++
    Teckel h1 {"Biefie"};
    h1.blaf();
```

Dan is de uitvoer als volgt: 

```
Hoera, Biefie is geboren!
Er is een Teckel geboren!
Blaf blaf
```

Het zou natuurlijk kunnen dat dit exact de bedoeling was van de programmeur van `Teckel`. Maar het ligt meer voor de hand dat de programmeur de memberfunctie `blaf()` uit de basisklasse `Hond` wilde overridden en per ongeluk `blaft` in plaats van `blaf` heeft ingetypt. Als je een functie wil overridden dan kun je dit dus beter *expliciet* aangeven door het woord `override` achter de functie te plaatsen.

```C++
class Teckel: public Hond {
public:
    explicit Teckel(string_view n);
    ~Teckel() override;
    void blaft() const override; // OOPS foutje
};
```

De compiler geeft nu een foutmelding:

```
error: 'void Teckel::blaft() const' marked 'override', but does not override
```

Conclusie: 

- Als je een functie wilt overridden, dan is het verstandig om het woordje `override` achter de functie te plaatsen zodat de compiler controleert of je wel echt aan het overridden bent, zie [dictaat paragraaf 18.3](Dictaat_OPinCpp_ebook.pdf#section.18.3). 

## [Voorbeeld 5](../blob/master/progs/Honden5.cpp) 

Als een uitbreiding op het bovenstaande voorbeeld kun je het type `Sint_bernard` definiëren. Een `Sint_bernard` **is een** `Hond` en een `Sint_bernard` **heeft een** `Whisky_vat`. 

![Sint-bernard.png](Sint-bernard.png)

```C++
class Whisky_vat {
public:
    explicit Whisky_vat(int b);
    ~Whisky_vat();
    bool geef_borrel();
private:
    int aantal_borrels;
};

class Sint_bernard: public Hond {
public:
    Sint_bernard(string_view n, int b);
    ~Sint_bernard() override;
    void blaf() const override;
    void help();
private:
    Whisky_vat vat;
};

Whisky_vat::Whisky_vat(int b): aantal_borrels(b) {
    cout << "Vat met " << aantal_borrels << " borrels aangemaakt.\n";
}

Whisky_vat::Whisky_vat(int b): aantal_borrels {b} {
    println("Vat met {} borrels aangemaakt.", aantal_borrels);
}

Whisky_vat::~Whisky_vat() {
    println("Vat met {} borrels opgeruimd.", aantal_borrels);
}

bool Whisky_vat::geef_borrel() {
    if (aantal_borrels > 0) {
        --aantal_borrels;
        println("Ik kom je helpen, drink deze borrel maar op!");
        return true;
    }
    println("Ik kan je niet helpen, mijn Whisky is op.");
    return false;
}

Sint_bernard::Sint_bernard(string_view n, int b): Hond {n}, vat {b} {
    println("Er is een Sint_bernard geboren!");
}

Sint_bernard::~Sint_bernard() {
    println("Er is een Sint_bernard gestorven.");
}

void Sint_bernard::blaf() const {
    println("WOEF, WOEF");
}

void Sint_bernard::help() {
    vat.geef_borrel();
    blaf();
}
```

Deze class kun je als volgt gebruiken: 

```C++
    Sint_bernard h1 {"Boris", 10};
    h1.blaf();
    h1.help();
```

Uitvoer:

```
Hoera, Boris is geboren!
Vat met 10 borrels aangemaakt.
Er is een Sint_bernard geboren!
WOEF, WOEF
Ik kom je helpen, drink deze borrel maar op!
WOEF, WOEF
```

Uitvoer als `h1` verwijderd wordt: 

```
Er is een Sint_bernard gestorven.
Vat met 9 borrels opgeruimd.
Helaas, Boris is gestorven.
```

Je kunt Boris als volgt proberen te klonen (kopiëren): 

```C++
    Hond h2 {h1};
```

Als je deze kopie laat blaffen geeft dit een onverwacht resultaat: 

```C++
    h2.blaf();
```

Uitvoer: 

```
Blaf blaf
```

Als je er even over nadenkt is dat ook niet zo vreemd. Een `Sint_bernard` past niet in de geheugenruimte van een `Hond` (hij heeft namelijk een `Whisky_vat` als extra datamember). Een gewone variabele kan dus nooit polymorf zijn! (Dit probleem wordt het **slicing problem** genoemd, zie [dictaat paragraaf 18.6](Dictaat_OPinCpp_ebook.pdf#section.18.6).) 

In het vorige voorbeeld hebben we gezien dat een pointer wel polymorf kan zijn. Een reference kan ook polymorf zijn: 

```C++
    Hond& h3 {h1};
```

`h3` is nu geen kopie van `h1` maar alleen maar een andere naam voor `h1`. Als je `h3` laat blaffen geeft dit het verwachte resultaat: 

```C++
    h3.blaf();
```

Uitvoer: 

```
WOEF WOEF
```

## [Voorbeeld 6](../blob/master/progs/Honden6.cpp)

In het vorige voorbeeld heb je gezien dat het gebruik van objecten van een base class tot problemen leidt (slicing problem). Deze problemen kun je voorkomen door de Base class **abstract** te maken, zie [dictaat paragraaf 4.4](Dictaat_OPinCpp_ebook.pdf#section.4.4). Dat doe je door 1 of meerdere functies wel te declareren maar niet te definiëren. Je moet dan wel aangeven dat de definitie niet gewoon vergeten is maar dat je die bewust hebt weggelaten door =0 achter de memberfunctie te plaatsen. Z'n memberfunctie wordt een abstracte of ook wel **pure virtual** memberfunctie genoemd. Als je een concrete afgeleide class wilt declareren dan moet je in die class alle abstracte functies uit de base class overridden. 

Je kunt de basis class `Hond` als volgt abstract maken: 

```C++
class Hond {
public:
    explicit Hond(string_view n);
    virtual ~Hond();
    void set_naam(string_view n);
    virtual void blaf() const =0;
private:
    string naam;
};
```

De definitie van `Hond::blaf` is nu ook **niet** meer nodig. 

Als je nu probeert om een object van de class Hond aan te maken krijg je tijdens het compileren fouten: 

```C++
    Sint_bernard h1 {"Boris", 10};
    Hond h2 {h1};
//  error: cannot declare variable 'h2' to be of abstract type 'Hond'
//  note: because the following virtual functions are pure within 'Hond':
//  note: 'virtual void Hond::blaf() const'
```

Je kunt nog steeds pointers en references van het type Hond definiëren: 

```C++
    Hond& h3 {h1};
    h3.blaf();
```

Uitvoer: 

```
WOEF WOEF
```

Conclusies: 

- Maak base classes abstract door één of meer van de virtual memberfuncties *pure virtual* te maken. Dit voorkomt het slicing problem, zie [dictaat paragraaf 18.6](Dictaat_OPinCpp_ebook.pdf#section.18.6). 
- Een pointer naar een object en een reference naar een object kan polymorf zijn een gewoon objecten niet! 

## [Voorbeeld 7](../blob/master/progs/Honden7.cpp)

In dit voorbeeld laat ik je zien hoe je polymorfisme kan gebruiken. Ik definieer dat een roedel honden bestaat uit een groep honden die van verschillende soorten kunnen zijn, zie eventueel [dictaat paragraaf 18.7](Dictaat_OPinCpp_ebook.pdf#section.18.7). 

```C++
class Roedel {
public:
    void voeg_toe(Hond& h);
    void blaf_allemaal() const;
private:
    vector<Hond*> honden;
};
```

Vragen: 

- Waarom sla ik pointers naar honden (`Hond*`) op en niet gewoon honden (`Hond`)? 
- Waarom sla ik pointers naar honden (`Hond*`) op en niet references naar honden (`Hond&`)? 

```C++
void Roedel::voeg_toe(Hond& h) {
    honden.push_back(&h);
}

void Roedel::blaf_allemaal() const {
    for (auto hp: honden) {
        hp->blaf();
    }
}
```

Vraag: 

- Wat is de uitvoer van de laatste regel van het volgende programmadeel:     

  ```C++
      Sint_bernard h1{"Boris", 10};
      Teckel h2{"Fikkie"};
      Teckel h3{"Harry"};
  
      Roedel r;
      r.voeg_toe(h1);
      r.voeg_toe(h2);
      r.voeg_toe(h3);
  
      r.blaf_allemaal();
  ```

## [Voorbeeld 8](../blob/master/progs/Honden8.cpp)

In [voorbeeld 5](../blob/master/progs/Honden5.cpp) heb je een `Sint_bernard` gezien die altijd een `Whisky_vat` om zijn nek heeft. In dit voorbeeld maken we een ` Sint_bernard` die *0 of 1* `Wisky_vat` om zijn nek heeft. 

```C++
class Sint_bernard: public Hond {
public:
    explicit Sint_bernard(string_view n); /* aanmaken van een Sint_bernard zonder Whisky_vat */
    Sint_bernard(string_view n, int b); /* aanmaken van een Sint_bernard met Whisky_vat gevuld met b borrels*/
    Sint_bernard(const Sint_bernard& s);
    ~Sint_bernard() override;
    Sint_bernard& operator=(const Sint_bernard& r);
    void blaf() const override;
    void help();
private:
    Whisky_vat* vat_ptr;
};

Sint_bernard::Sint_bernard(string_view n): Hond {n}, vat_ptr {nullptr} {
    println("Er is een Sint_bernard geboren!");
}

Sint_bernard::Sint_bernard(string_view n, int b): Hond {n}, vat_ptr {new Whisky_vat(b)} {
    println("Er is een Sint_bernard geboren!");
}

Sint_bernard::Sint_bernard(const Sint_bernard& s): Hond {s}, vat_ptr {nullptr} {
    if (s.vat_ptr != nullptr) {
        vat_ptr = new Whisky_vat(*(s.vat_ptr));
    }
    println("Er is een Sint_bernard gekopieerd!");
}

Sint_bernard::~Sint_bernard() {
    println("Er is een Sint_bernard bijna dood.");
    if (vat_ptr != 0) {
        while (vat_ptr->geef_borrel()) 
            /* drink alle borrels op */;
    }
    delete vat_ptr;
    println("Er is een Sint_bernard gestorven.");
}

Sint_bernard& Sint_bernard::operator=(const Sint_bernard& r) {
    Sint_bernard t(r);
    Hond::operator=(t);
    std::swap(vat_ptr, t.vat_ptr);
    return *this;
}

void Sint_bernard::blaf() const {
    println("WOEF, WOEF");
}

void Sint_bernard::help() {
    if (vat_ptr != 0) {
        vat_ptr->geef_borrel();
    }
    blaf();
}
```

Vragen: 

- Waarom is het nodig om zelf een *copy constructor* te definiëren? Antwoord: zie [dictaat paragraaf 19.5](Dictaat_OPinCpp_ebook.pdf#section.19.5).

- Waarom kan de copy constructor niet als volgt gedeclareerd worden? Antwoord: zie [dictaat paragraaf 19.3](Dictaat_OPinCpp_ebook.pdf#section.19.3).

  ```C++
  Sint_bernard(Sint_bernard s);
  ```

- Waarom is het nodig om zelf een `operator=` te definiëren? Antwoord: zie [dictaat paragraaf 19.5](Dictaat_OPinCpp_ebook.pdf#section.19.5).

- Waarom kan de `operator=` ook als volgt gedeclareerd worden? Antwoord: zie [dictaat paragraaf 19.4](Dictaat_OPinCpp_ebook.pdf#section.19.4).

  ```C++
  Sint_bernard& Sint_bernard::operator=(Sint_bernard r) {
      Hond::operator=(r);
      std::swap(vatPtr, r.vatPtr);
      return *this;
  }
  ```

- Wat is nut van `Sint_bernard&` return type en return `*this` bij de `Sint_bernard::operator=`? Antwoord: zie [dictaat paragraaf 19.4](Dictaat_OPinCpp_ebook.pdf#section.19.4).

- Wat is het nut van de regel:

  ```
  Hond::operator=(t);
  ```

- Wat is de uitvoer van het onderstaande testprogramma? 

- Wat is de uitvoer van het onderstaande testprogramma als class `Sint_bernard` geen zelfgedefinieerde copy constructor en `operator=` heeft? 

```C++
int main() {
    Sint_bernard h1 {"Boris", 10};
    h1.help();
    Sint_bernard h2 {"Blauwe_knoop"};
    h2.help();
//  Maak een kopietje van h1
    Sint_bernard h3 {h1};
    for (int i {0}; i < 5; ++i) {
        h3.help() /* help 5 keer */;
    }
    h1.help();
//  Doe een toekenning
    h3 = h2;
    h3.blaf();
    h3.help();
}
```

## [Voorbeeld 9](../blob/master/progs/Honden9.cpp)

In het vorige voorbeeld hebben we een zogenoemde 'nacked' pointer gebruikt en daar hebben we vervolgens met `new` een `Wisky_vat` aan toegekend. We moeten er dan zelf aan denken om `delete` aan te roepen als de destructor van `Sint_bernard`. Het is beter om een zogenoemde *smart pointer* te gebruiken in plaats van een nacked pointer, zie [dictaat paragraaf 5.2](Dictaat_OPinCpp_ebook.pdf#section.5.2). In dit geval kunnen we een `unique_pointer` gebruiken. Het is dan niet meer nodig om er aan te denken om `delete` aan te roepen, dat doet de smart pointer namelijk zelf. Als we gebruik maken van de functie `make_unique`, dan is het ook niet meer nodig om zelf `new` aan te roepen, zie eventueel [dictaat paragraaf 5.6](Dictaat_OPinCpp_ebook.pdf#section.5.6).

```C++
class Sint_bernard: public Hond {
public:
    explicit Sint_bernard(string_view n); /* aanmaken van een Sint_bernard zonder Whisky_vat */
    Sint_bernard(string_view n, int b); /* aanmaken van een Sint_bernard met Whisky_vat gevuld met b borrels*/
    Sint_bernard(const Sint_bernard& s);
    ~Sint_bernard() override;
    Sint_bernard& operator=(const Sint_bernard& r);
    void blaf() const override;
    void help();
private:
    unique_ptr<Whisky_vat> vat_ptr;
};

Sint_bernard::Sint_bernard(string_view n): Hond {n}, vat_ptr {nullptr} {
    println("Er is een Sint_bernard geboren!");
}

Sint_bernard::Sint_bernard(string_view n, int b): Hond {n}, vat_ptr {make_unique<Whisky_vat>(b)} {
    println("Er is een Sint_bernard geboren!");
}

Sint_bernard::Sint_bernard(const Sint_bernard& s): Hond {s}, vat_ptr {nullptr} {
    if (s.vat_ptr != nullptr) {
        vat_ptr = make_unique<Whisky_vat>(*(s.vat_ptr));
    }
    println("Er is een Sint_bernard gekopieerd!");
}

Sint_bernard::~Sint_bernard() {
    println("Er is een Sint_bernard bijna dood.");
    if (vat_ptr != 0) {
        while (vat_ptr->geef_borrel()) 
            /* drink alle borrels op */;
    }
    println("Er is een Sint_bernard gestorven.");
}

Sint_bernard& Sint_bernard::operator=(const Sint_bernard& r) {
    Sint_bernard t(r);
    Hond::operator=(t);
    std::swap(vat_ptr, t.vat_ptr);
    return *this;
}

void Sint_bernard::blaf() const {
    println("WOEF, WOEF");
}

void Sint_bernard::help() {
    if (vat_ptr != 0) {
        vat_ptr->geef_borrel();
    }
    blaf();
}
```

Vragen: 

* De uitvoer van [Honden9.cpp](../blob/master/progs/Honden9.cpp) wijkt een heel klein beetje af van de uitvoer van [Honden8.cpp](../blob/master/progs/Honden8.cpp). Het moment waarop de uitvoer `Vat met 0 borrels opgeruimd.` verschijnt, verschilt. Verklaar dit verschil.

Als je nu vergeet om de class `Sint_bernard` een zelfgedefinieerde copy constructor en `operator=` te geven, dan krijg je tijdens het compileren een foutmelding. Dit is dus nog een reden om een smart pointer te prefereren boven een nacked pointer.

## Source code van alle voorbeelden. 

Alle source codes kun je hier downloaden: 

- Voorbeeld 1: [Honden1.cpp](../blob/master/progs/Honden1.cpp) 
- Voorbeeld 2: [Honden2.cpp](../blob/master/progs/Honden2.cpp) 
- Voorbeeld 3: [Honden3.cpp](../blob/master/progs/Honden3.cpp) 
- Voorbeeld 4: [Honden4.cpp](../blob/master/progs/Honden4.cpp) 
- Voorbeeld 5: [Honden5.cpp](../blob/master/progs/Honden5.cpp) 
- Voorbeeld 6: [Honden6.cpp](../blob/master/progs/Honden6.cpp) 
- Voorbeeld 7: [Honden7.cpp](../blob/master/progs/Honden7.cpp) 
- Voorbeeld 8: [Honden8.cpp](../blob/master/progs/Honden8.cpp) 
- Voorbeeld 9: [Honden9.cpp](../blob/master/progs/Honden9.cpp) 