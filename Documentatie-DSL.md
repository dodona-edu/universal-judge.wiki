# Documentatie 

Een -testplan voor wordt beschreven met behulp van de syntaxis.
Daarnaast volgt de in grote mate de structuur waarmee de testen
beschrijft. Het volgende codefragment heeft de structuur van de
testplannen weer. Hierbij stelt het gebruik
van vierkante haakjes lijsten van objecten voor.

```text
[]
├ tab
├ config
│ ├ stdout
│ │ ├ ignoreWhitespace
│ │ ├ caseInsensitive
│ │ ├ tryFloatingPoint
│ │ ├ applyRounding
│ │ └ roundTo
│ └ stderr
│   └ ... # identiek aan stdout
└ testcases[]
  ├ config
  │ └ ... # identiek aan de config hierboven
  ├ arguments
  ├ stdin
  ├ exception
  ├ exit_code
  ├ stderr
  ├ stdout
  └ tests[]
    ├ statement
    ├ exception
    ├ return # of 'return-raw'
    ├ stderr
    └ stdout
```

In de volgende paragrafen zullen we met behulp van voorbeelden de
beschrijven.

## Eenvoudige invoer-uitvoer

De eerste soort oefeningen zijn invoer-uitvoeroefeningen. We zullen een
voorbeeld testplan bekijken voor een oefening die één regel op
standaardinvoer verwacht en deze terug wegschrijft naar
standaarduitvoer.

Figuur [1.1](#fig:dsl.ex.echo) visualiseert het testplan uit
codefragment [\[lst:dsl.ex.echo\]](#lst:dsl.ex.echo). Deze figuur heeft
een extra annotaties van de vorm `[0].testcases[0].stdin`, deze
annotaties stel een pad voor naar een object uit het testplan.
Interpretatie: `[0]` het eerste tabblad, `testcases[0]` de eerste
testcase, `stdin` de gegeven invoer op standaardinvoer en `stdout` de
verwachte uitvoer op standaarduitvoer.

```yaml
- tab: "Feedback"
  testcases:
  - stdin: "invoertekst-0"
    stdout: "invoertekst-0"
  - stdin: "invoertekst-1"
    stdout: "invoertekst-1"
```

![Echo <span label="fig:dsl.ex.echo"></span>](https://user-images.githubusercontent.com/38499296/101376126-7c8dcf00-38b0-11eb-93bc-5b6d3888468d.png)

#### Beschrijving

  - Objecten  
    maakt gebruik van objecten om data weer te geven. Er wordt
    gebruikgemaakt van **inspringsniveaus** om verschillende objecten in
    elkaar te kunnen **nesten**.
    
    Objecten bestaan uit sleutel-waardeparen, waarbij de **sleutel** een
    string is zonder witruimte die moet **eindigen op een dubbelepunt**.
    De waarden kunnen zowel andere objecten zijn alsook tekst, getallen,
    logische waarden en lijsten.

  - Lijsten  
    Wanneer je gebruik wilt maken van lijsten, moet de **eerste
    sleutel** van elk object in de lijst **voorafgegaan** worden door
    een **liggend streepje** gevolg door een **spatie**.

  - Testplan  
    De structuur van de testplannen is een lijst op het hoogste niveau
    waarin tabblad-objecten bevat zijn.

  - Tabblad  
    De eerste verplichte sleutel van een tabblad is `tab`. Deze verwacht een
    string met de naam van het tabblad, zoals weergegeven op Dodona. De tweede
    sleutel van een tabblad is `testcases`, deze verwacht een lijst met alle
    testgevallen die uitgevoerd moeten worden.

  - Testcase  
    Een testgeval is een onafhankelijk uitgevoerde testsequentie.
    Voorlopig hebben we enkel een voorbeeld van invoer-uitvoer testen.
    
      - stdin  
        Het sleutelwoord `stdin` wordt gebruikt om de standaardinvoer op te
        gegeven voor een testgeval.
    
      - stdout  
        Het sleutelwoord `stdout` wordt gebruikt om de verwachte standaarduitvoer
        op te gegeven voor een testgeval. Voor deze uitvoer raden we aan
        om strings te gebruiken. Getallen en booleaanse waarden worden
        ook ondersteund, maar zullen worden vertaald naar strings. We
        zullen naar deze datatypes refereren als tekstuele datatypes.

## Multi-tab en multi-line

We zullen nu het testplan uitbreiden met multi-line strings en meerdere
tabbladen. Hiervoor zullen we gebruikmaken van de oefening *Boeketje
rozen*\[1\].

<span id="lst:dsl.ex.boeketje_rozen" label="lst:dsl.ex.boeketje_rozen">\[lst:dsl.ex.boeketje\_rozen\]</span>
```yaml
- tab: "Kleiner dan"
  testcases:
  - stdin: |
      100
      53
      <
    stdout: |
      2
      51
      49
- tab: "Groter dan"
  testcases:
  - stdin: "34\n4\n>\n"
    stdout: "2\n2\n32\n"
```

![Tabblad ‘Kleiner dan’](https://user-images.githubusercontent.com/38499296/101376201-929b8f80-38b0-11eb-8d74-5829412633b4.png)

![Tabblad ‘Groter dan’](https://user-images.githubusercontent.com/38499296/101376202-93ccbc80-38b0-11eb-83bd-b8c493149161.png)

<span id="fig:dsl.ex.boeketje_rozen" label="fig:dsl.ex.boeketje_rozen">\[fig:dsl.ex.boeketje\_rozen\]</span>

#### Beschrijving

  - Multi-line  
    Zoals zichtbaar in het testplan in codefragment
    [\[lst:dsl.ex.boeketje\_rozen\]](#lst:dsl.ex.boeketje_rozen), heeft
    verschillende manieren om multi-line strings te ondersteunen. Ten
    eerste de klassieke escape-string en een tweede notatie met ‘|’. De
    klassieke escape-string biedt de meeste controle aan de gebruiker in
    verband met het gebruik van witruimte in de tekst.
    
    Voor meer informatie over multi-line zie paragraaf
    [1.11](#subsec:dsl.pitfalls).

  - Multi-tab  
    Codefragment
    [\[lst:dsl.ex.boeketje\_rozen\]](#lst:dsl.ex.boeketje_rozen) bevat
    ook een voorbeeld van een testplan met 2 tabbladen op (zie figuur
    [\[fig:dsl.ex.boeketje\_rozen\]](#fig:dsl.ex.boeketje_rozen)).

## Commandolijn-argumenten, standaardfout en exitcode

We zullen nu commandolijn-argumenten, standaardfout en de exitcode
toevoegen aan het testplan. Hierbij zullen we een testplan bekijken voor
een fictieve oefening van een simpele rekenmachine voor gehele getallen.

```yaml
- tab: "Som"
  testcases:
  - arguments: [ "-a", "5", "20" ]
    stdout: "25"
  - arguments: [ "-a", "alpha", "beta" ]
    stderr: "'alpha' en 'beta' zijn geen geldige getallen"
    exit_code: 1
- tab: "Verschil"
  testcases:
  - arguments: [ "-s", "5", "20" ]
    stdout: "-15"
  - arguments: [ "-s", "5", "20" ]
    stdin: "Willekeurige invoer"
    stderr: "Er wordt geen invoer verwacht op stdin"
    exit_code: 1
- tab: "Product"
  testcases:
  - arguments: [ "-m", "25", "5" ]
    stdout: "125"
- tab: "Deling"
  testcases:
  - arguments: [ "-d", "25", "5" ]
    stdout: "5"
  - arguments: [ "-d", "25", "0" ]
    stderr: "Gehele deling door nul"
    exit_code: 2
```

#### Beschrijving

  - arguments  
    Dit is een lijst met de commandolijn-argumenten die meegegeven moet
    worden aan het programma voor het testgeval. We raden aan om strings
    te gebruiken voor deze argumenten maar ook de tekstuele types worden
    ondersteund.

  - stderr  
    Hierbij wordt de verwachte standaardfout opgegeven voor een
    testgeval. Dit is analoog aan .

  - exit\_code  
    Hierbij wordt de verwachte exitcode van het programma opgegeven voor
    een testgeval. Dit is een geheel getal.

## Configuratieopties

De volgende stap is het toevoegen van configuratieopties voor
standaarduitvoer en standaardfout. Hiervoor zullen we gebruikmaken van
de oefening *Hoe slim ben jij?*\[2\].

```yaml
- tab: "Hoe slim ben jij?"
  config:
    stdout:
      ignoreWhitespace: true
      tryFloatingPoint: true
  testcases:
  - stdin: "8809"
    stdout: "6"
  - config:
      stdout:
        caseInsensitive: false
    stdin: 7111
    stdout: 0
  - stdin: "2172"
    stdout:
      data: "0"
      config:
        applyRounding: true
        roundTo: 10
```

<span id="lst:dsl.ex.hoe_slim_ben_jij" label="lst:dsl.ex.hoe_slim_ben_jij">\[lst:dsl.ex.hoe\_slim\_ben\_jij\]</span>

#### Beschrijving

  - Tekstuele types  
    Het tweede testgeval in het testplan voor *Hoe slim ben jij?*
    (codefragment
    [\[lst:dsl.ex.hoe\_slim\_ben\_jij\]](#lst:dsl.ex.hoe_slim_ben_jij)).
    Het illustreert dat standaardinvoer en standaarduitvoer niet
    noodzakelijk strings moeten zijn. In dit geval zijn het gehele
    getallen maar ook logische waarden en vlottende kommagetallen zijn
    mogelijk (de tekstuele types).
    
    **Tip:** om problemen te vermijden raden we aan om strings te
    gebruiken voor standaardinvoer, standaarduitvoer en standaardfout.
    Dit komt omdat de tekstuele types omgezet zullen worden naar
    strings. Voor meer informatie over de vertaling van tekstuele types
    zie paragraaf [1.11](#subsec:dsl.pitfalls).

  - Configuratie  
    De mogelijkheid bestaat om configuratieopties mee te geven voor de
    verwerking van standaarduitvoer en standaardfout. Deze opties zijn:
    
      - ignoreWhitespace  
        Negeer witruimte voor- en achteraan de tekst bij het vergelijken
        van de uitvoer.
    
      - caseInsensitive  
        Vergelijk de uitvoer hoofdletterongevoelig. Dus zonder een
        onderscheid te maken tussen hoofdletters en kleine letters.
    
      - tryFloatingPoint  
        Probeer de uitvoer te vergelijken als vlottende kommagetallen.
    
      - applyRounding  
        Pas afronding toe bij het vergelijken van de uitvoer als
        vlottende kommagetallen.
    
      - roundTo  
        Het aantal getallen na de komma dat je wenst te behouden na
        afronding. Verplicht op te geven wanneer je afronding wenst toe
        te passen.
    
    Je kunt een configuratie opgeven per tabblad, per testcase en/of
    specifiek per uitvoer. Deze configuratieopties worden geaccumuleerd,
    waarbij telkens de optie op de meeste specifieke positie (tabblad \<
    testcase \< test) behouden wordt.
    
      - Tabblad  
        Op het niveau van een tabblad worden de opties per uitvoerstroom
        opgegeven in het object horende bij de optionele sleutel
        `config`. Dit object heeft twee sleutels `stdout` (opties voor
        standaarduitvoer) en `stderr` (opties voor standaardfout), waarbij
        minstens één sleutel opgegeven moet worden.
    
      - Testcase  
        Identiek aan *tabblad*.
    
      - Specifiek  
        Wanneer je voor één test een specifieke configuratie wil
        gebruiken, geef je in plaats van de waarde een object op. Dit
        object heeft twee verplichte sleutels:
        
          - data  
            De waarde waarmee vergeleken moet worden.
        
          - config  
            Het object met de configuratieparameters.
        
        Testcase 3 in codefragment
        [\[lst:dsl.ex.hoe\_slim\_ben\_jij\]](#lst:dsl.ex.hoe_slim_ben_jij)
        is hier een voorbeeld van.

## Eenvoudige functieoproepen

We zullen nu eerst een testplan bekijken voor eenvoudige
functieoproepen. Het testplan dat we zullen bekijken is voor de oefening
*Spoorhekcodering*\[3\].

```yaml
- tab: "Encode"
  testcases:
  - tests:
    - statement: 'encode("And now for something completely different.", 4)'
      return: "Awsimlf.no  ohnopeyfetdnfrmtgclt irn oe ede"
  - tests:
    - statement: 'encode("Yesterday is history, tomorrow is a mystery, today is a gift of God, which is why we call it the present.", 1)'
      return-raw: '"Yesterday is history, tomorrow is a mystery, today is a gift of God, which is why we call it the present."'
- tab: "Decode"
  testcases:
  - tests:
    - statement: 'decode("Awsimlf.no  ohnopeyfetdnfrmtgclt irn oe ede", 4)'
      return: "And now for something completely different."
  - tests:
    - statement: 'decode("Yesterday is history, tomorrow is a mystery, today is a gift of God, which is why we call it the present.", 1)'
      return: "Yesterday is history, tomorrow is a mystery, today is a gift of God, which is why we call it the present."
```

![Tabblad ‘Encode’](https://user-images.githubusercontent.com/38499296/101376415-d9898500-38b0-11eb-8890-bb22710ab470.png)

![Tabblad ‘Decode’](https://user-images.githubusercontent.com/38499296/101376421-db534880-38b0-11eb-80f7-9ec4bb1626e1.png)

#### Beschrijving

  - tests  
    Alle testen in verband met functieoproepen moeten ondergebracht
    worden in de lijst horende bij het sleutelwoord `tests` in een testgeval.
    Eén testgeval is een onafhankelijk uitgevoerde testsequentie.

  - statement  
    Bij functieoproeptesten is de invoer een statement of expressie
    (beiden maken gebruik van het sleutelwoord `statement` in één test
    uit een testgeval. Statements en expressies worden uitvoerig
    besproken in paragraaf [1.10](#subsec:dsl.statements).

  - Returnwaarden  
    We hebben twee verschillende manieren om de verwachte waarde van een
    expressie te noteren. Wanneer wordt opgegeven zal genegeerd worden.
    
      - return  
        Hierbij wordt de verwachte waarde van de expressie genoteerd met
        behulp van -objecten.
    
      - return-raw  
        Hierbij wordt de verwachte waarde van de expressie genoteerd met
        behulp van dezelfde grammatica als voor statements en expressies
        (zie paragraaf [1.10](#subsec:dsl.statements)).
    
    Naast de returnwaarde kan er ook uitvoer verwacht worden op
    standaarduitvoer (`stdout`) en standaardfout (`stderr`), zoals bij de invoer-uitvoer
    testen met deze configuratieopties.

## Variabeletoekenningen

We zullen nu een testplan bekijken waarbij we ook waarden aan een
variabele toekennen. Hiervoor maken we gebruik van de voorbeeld oefening
*Objects* van \[4\].

```yaml
- tab: "Feedback"
  testcases:
  - tests:
    - statement: 'instance = new EqualChecker(5)'
    - statement: 'instance.check(25)'
      return: false
    - statement: 'instance.check(5)'
      return: true
```

![Objects in de programmeertaal Java, zie testplan codefragment
[\[lst:dsl.ex.objects\]](#lst:dsl.ex.objects)](https://user-images.githubusercontent.com/38499296/101376568-0ccc1400-38b1-11eb-9ad1-335576c0f037.png)<span label="fig:dsl.ex.objects"></span>

#### Beschrijving

Binnen een testcase kunnen we verschillende testen definiëren die
afhankelijk zijn van elkaar. In dit voorbeeld creëren we eerste een
object, waarna er functies op dat object kunnen opgeroepen worden.

Dit is de belangrijkste reden om een onderscheid te maken tussen testen
en testgevallen. Waarbij testgevallen onafhankelijk van elkaar
uitgevoerd kunnen, kunnen testen binnen één testgeval afhankelijk van
elkaar zijn.

## Foutboodschappen

Een concept dat vaak gebruikt wordt in programmeertalen zijn fouten die
opgegooid kunnen worden. Onze testplannen kunnen foutboodschappen
verwachten, niet te verwarren met fouttypes (die
programmeertaalafhankelijk zijn). Hiervoor bekijken we een testplan voor
de functie ‘division’.

```yaml
- tab: "Delen"
  testcases:
  - tests:
    - statement: 'division(9, 0)'
      exception: "Deling door nul"
```

#### Beschrijving

  - exception  
    Hier wordt de verwachte foutboodschap opgegeven als tekstueel type.

## Linken bestanden

Bij sommige programmeertalen moeten de studenten invoer lezen vanuit
bestanden. Bij de evaluatie feedback wil je de student vaak de
mogelijkheid bieden om de inhoud van deze bestanden te kunnen bekijken.
Hiervoor kun je op het niveau van een testcase een lijst meegeven van
alle bestanden die gelinkt moeten worden.

```yaml
- tab: "Count"
  testcases:
  - tests:
    - statement: 'count_valid_passports("passports01.txt")'
      return: 2
    link_files:
    - name: "passports01.txt"
      content: "media/workdir/passports01.txt"
```

![Bestanden](https://user-images.githubusercontent.com/38499296/101376615-1bb2c680-38b1-11eb-86f2-98c2df28e02d.png)<span label="fig:dsl.ex.bestanden"></span>

#### Beschrijving

  - link\_files  
    Op het niveau van een testcase kun je een lijst opgeven met de
    gelinkte bestanden.

  - name  
    Naam van het bestand.

  - content  
    Relatief pad naar het bestand, in de `description` map van de
    oefening.

## Combinatie van functieoproepen en invoer-uitvoer

We hebben nu telkens testplannen bekeken voor ofwel invoer-uitvoer ofwel
functieoproepen. We kunnen deze echter combineren in één testplan. We
zullen hiervoor een basisrekenmachine bekijken.

```yaml
# Testen som van twee getallen
- tab: "Som"
  testcases:
  - arguments: [ "-a", "5", "20" ]
    stdout: "25"
    tests:
    - statement: 'add(4, 16)'
      return: 20
# Testen verschil van twee getallen
- tab: "Verschil"
  testcases:
  - arguments: [ "-s", "5", "20" ]
    stdout: "-15"
    tests:
    - statement: 'sub(4, 16)'
      return: -12
# Testen product van twee getallen
- tab: "Product"
  testcases:
  - arguments: [ "-m", "25", "5" ]
    stdout: "125"
    tests:
    - statement: 'mul(4, 16)'
      return: 64
# Testen deling van twee getallen
- tab: "Deling"
  testcases:
  - arguments: [ "-d", "25", "5" ]
    stdout: "5"
    tests:
    - statement: 'div(32, 8)'
      return: 4
  - arguments: [ "-d", "25", "0" ]
    stderr: "Gehele deling door nul"
    exit_code: 1
    tests:
    - statement: 'div(1, 0)'
      exception: "Gehele deling door nul"
```

YAML ondersteunt ook commentaar. Hierbij wordt de regel voorafgegaan door een
hekje (\#).

## Statements, expressies en return-raw

Hieronder zullen we de grammatica voor de statements, expressies en
returnwaarden bespreken.

  - Naamgeving  
    Constructor-, functie- en variabelenamen kunnen enkel bestaan uit
    kleine en hoofdletters uit het alfabet (zonder accenten), cijfers en
    een liggend streepje en mogen niet beginnen met een cijfer.

  - Datatypes  
    Onze grammatica biedt ondersteuningen voor alle datatypes van , zie
    tabel [\[tbl:datatypes\]](#tbl:datatypes).
    
    | **Datatype** | **Uitleg**                                       |
    | :----------- | :----------------------------------------------- |
    | `nothing`    | Datatype nullwaarden                             |
    | `boolean`    | Datatype booleaanse waarden                      |
    | `text`       | Standaard datatype voor tekst                    |
    | `char`       | Datatype enkel karakter                          |
    | `integer`    | Standaard datatype voor gehele getallen          |
    | `uint8`      | Datatype 8 bit natuurlijke getallen              |
    | `int8`       | Datatype 8 bit gehele getallen                   |
    | `uint16`     | Datatype 16 bit natuurlijke getallen             |
    | `int16`      | Datatype 16 bit gehele getallen                  |
    | `uint32`     | Datatype 32 bit natuurlijke getallen             |
    | `int32`      | Datatype 32 bit gehele getallen                  |
    | `uint64`     | Datatype 64 bit natuurlijke getallen             |
    | `int64`      | Datatype 64 bit gehele getallen                  |
    | `bigint`     | Datatype grote gehele getallen (\(>64\) bit)     |
    | `rational`   | Standaard datatype voor rationale getallen       |
    | `single`     | Datatype IEEE 754 32-bit vlottende kommagetallen |
    | `double`     | Datatype IEEE 754 64-bit vlottende kommagetallen |
    | `extended`   | Datatype hoge precisie vlottende kommagetallen   |
    | `fixed`      | Datatype rationale getallen met vaste precisie   |
    | `sequence`   | Standaard datatype voor sequenties               |
    | `list`       | Datatype lijsten (sequentie, dynamische lengte)  |
    | `array`      | Datatype arrays (sequentie, vaste lengte)        |
    | `tuple`      | Datatype tuples                                  |
    | `set`        | Datatype verzamelingen                           |
    | `map`        | Datatype dictionaires                            |
    

    Grammatica datatypes<span label="tbl:datatypes"></span>

  - Waarden  
    De grammatica ondersteunt getallen, booleaanse waarden, nullwaarden
    en strings.
    
      - Getallen  
        Zowel gehele getallen als rationale getallen worden ondersteund.
        Gehele getallen gebruiken altijd de decimale notatie (bv:
        \(2020\), \(+5\), \(-2\)). Rationale getallen kunnen zowel de
        decimale (bv: \(2.5\)) als exponentiële (bv: \(27.15e2\),
        \(-2e-2\)) notatie gebruiken.
    
      - Booleaanse waarden  
        De twee booleaanse waarden zijn (waarheidswaarde waar) en
        (waarheidswaarde vals).
    
      - Nullwaarden  
        en stellen allebei nullwaarden voor.
    
      - Strings  
        Tekst of strings worden genoteerd met behulp van dubbele
        aanhalingstekens waarbij de speciale karakters ge-escaped worden
        met behulp van een backslash. In tabel
        [\[tbl:escape.characters\]](#tbl:escape.characters) is er
        overzicht van deze speciale karakters.
        
        | **Beschrijving**              | **Escape sequentie** |
        | :---------------------------- | :------------------- |
        | Backslash                     | `\\`                 |
        | Enkele quote                  | `\'`                 |
        | Dubbele quote                 | `\"`                 |
        | ASCII Bell                    | `\a`                 |
        | ASCII Backspace               | `\b`                 |
        | ASCII Formfeed                | `\f`                 |
        | ASCII Linefeed                | `\n`                 |
        | ASCII Carriage Return         | `\r`                 |
        | ASCII Horizontal tab          | `\t`                 |
        | ASCII Vertical tab            | `\v`                 |
        | Octaal karakterwaarde         | `\ooo`               |
        | Hexadecimale karakterwaarde   | `\xhh`               |
        | 16-bit unicode karakterwaarde | `\uhhhh`             |
        | 32-bit unicode karakterwaarde | `\uhhhhhhhh`         |
        | Genaamde unicode karakter     | `\N{name}`           |
        

        Escape karakters<span label="tbl:escape.characters"></span>
    
      - Collecties  
        Er bestaan verschillende soorten collecties: sequenties,
        verzamelingen, tuples en dictionaires. Wanneer collecties
        gebruikt worden in expressies en statements kunnen de gegevens
        in deze collecties zowel waarden als expressies bevatten. Voor
        de **returnwaarden** kunnen collecties enkel waarden bevatten en
        **geen expressies**. Daarnaast kunnen de waarden in deze
        collecties heterogeen (verschillende datatypes) zijn.
        
          - Sequenties  
            Een geordende veranderlijke collectie van objecten. Deze
            worden genoteerd met behulp van vierkante haakjes en kunnen
            leeg zijn. Enkele voorbeelden:
            
            ``` javascript
            [5, 7, 8]
            [5, 7.5, true, "text", null]
            [random()]
            []
            ```
        
          - Tuples  
            Een geordende onveranderlijke collectie van gegevens. Deze
            worden genoteerd met behulp van ronde haakjes en kunnen leeg
            zijn. Enkele voorbeelden:
            
            ``` javascript
            (5, 7, 8)
            (5, 7.5, [true, "text"], null)
            (random())
            ()
            ```
        
          - Verzamelingen  
            Een veranderlijke ongeordende collectie van unieke
            onveranderlijke objecten. Deze worden genoteerd met behulp
            van accolades. Lege verzamelingen moet op een specifieke
            manier genoteerd worden omdat de dictionairies ook accolades
            gebruiken voor de notatie. Enkele voorbeelden:
            
            ``` javascript
            {5, 7, 8}
            {5, 7.5, (true, "text")}
            {random()}
            ```
        
          - Dictionairies  
            Een veranderlijke ongeordende collectie van sleutel-waarde
            paren. Waarbij de sleutels onveranderlijk zijn, de waarden
            kunnen zowel veranderlijk als onveranderlijk zijn. Deze
            worden zoals verzamelingen genoteerd met behulp van
            accolades en kunnen leeg zijn. De sleutels van deze
            verzamelingen zijn strings\[5\], de waarden kunnen elk type
            bevatten. Enkele voorbeelden:
            
            ``` javascript
            {}
            {"first": 5, "second": 7}
            {"size": 5, "precision": 0.75, "rounding active": true}
            {"singleton": random()}
            ```
    
      - Casten  
        Onze grammatica ondersteunt de mogelijkheid om de waarden (geen
        expressies) te ‘casten’ naar een specifiek datatype. Hiervoor
        gebruiken we de notatie. Een lege verzameling kunnen we
        bijvoorbeeld op de volgende manier noteren:
        
        ``` haskell
        [] :: set
        () :: set
        {} :: set
        ```

  - Functies  
    De argumenten van een functieoproep worden genoteerd tussen ronde
    haakjes. Een functieoproep kan zowel slaan op een globale functie of
    een objectfunctie. Bijvoorbeeld:
    
    ``` javascript
    add(5, 2)
    object.get_name()
    get_element(4, ["first", 2, 3.4])
    ```

  - Constructor  
    Constructors lijken sterk op functieoproepen maar worden
    voorafgegaan door het sleutelwoord . Bijvoorbeeld:
    
    ``` javascript
    new Counter()
    new object.Pair("Paar", 8.4e-5)
    ```

  - Expressie  
    Onder expressies verstaan we waarden, functieoproepen, constructors
    en variabelen.

  - Variabeletoekenning  
    Om variabelen te kunnen gebruiken, moeten we er natuurlijk waarden
    aan kunnen toewijzen. Bij constructors en waarden kan het datatype
    afgeleid worden en moet het niet specifiek opgegeven worden. Bij
    functieoproepen daarentegen moet het datatype expliciet opgegeven
    worden. Bijvoorbeeld:
    
    ``` javascript
    Counter counter = new Counter()
    pair = new object.Pair("Paar", 8.4e-5)
    text value = get_value(0, pair)
    number = 5 :: int8
    ```

## Bekende valkuilen

In deze paragraaf bespreken we enkele gekende valkuilen bij het
opstellen van een -testplan.

  - Sleutels  
    Vergeten van het dubbelepunt na een sleutelnaam in de -syntaxis.
    Voorbeeld:
    
    Fout:
    
    ``` yaml
    - tab "Feedback"
    ```
    
    Gecorrigeerd:
    
    ``` yaml
    - tab: "Feedback"
    ```

  - Lijsten  
    Hierbij is het vergeten van het liggend streepje en spatie bij
    lijstelementen. Of teveel gebruiken van liggende streepjes waardoor
    er meer elementen in de lijst zitten dan gewenst. Voorbeeld:
    
    Fout:
    
    ``` yaml
    - tab: "Feedback"
    - testcases:
      - stdin: "input-0"
        stdout: "output-0"
        stdin: "input-1"
        stdout: "output-1"
    ```
    
    Gecorrigeerd:
    
    ``` yaml
    - tab: "Feedback"
      testcases:
      - stdin: "input-0"
        stdout: "output-0"
      - stdin: "input-1"
        stdout: "output-1"
    ```

  - Tekst  
    De verschillende manieren om strings te noteren in . Dit komt
    doordat al deze notaties een andere manier hebben om te gaan met
    witruimte. Om verwarring en problemen te vermijden raden we aan om
    de notatie van de dubbele aanhalingstekens te gebruiken wanneer je
    tekstuele waarden wilt opgegeven. Hierbij kun je speciale karakters
    escapen om bijvoorbeeld regeleindes aan te geven. Wanneer je
    statements en ruwe returnwaarde wilt opgegeven, raden we aan om
    enkele aanhalingstekens te gebruiken omdat deze geen escaping
    toepast.
    
    Wanneer je toch een andere notatie wilt gebruiken, vind je hieronder
    een overzicht van de verschillende notaties en de vertaling in .
    
      - Enkele aanhalingstekens  
        Bij enkele aanhalingstekens worden er geen karakters ge-escaped.
        Alleen de single quote moet ge-escaped worden door te herhalen.
        Voorbeeld :
        
        ``` yaml
        single: 'data''\ndata'
        ```
        
        Vertaling :
        
        ``` json
        {"single": "data'\\ndata"}
        ```
    
      - Dubbele aanhalingstekens  
        Bij dubbele aanhalingstekens worden karakters wel ge-escaped.
        Voorbeeld :
        
        ``` yaml
        double: "data\ndata"
        ```
        
        Vertaling :
        
        ``` json
        {"double": "data\ndata"}
        ```
    
      - Unquoted  
        Wanneer unquoted strings gebruikt worden, zullen er geen
        karakters ge-escaped worden. Voorbeeld :
        
        ``` yaml
        unquoted: data \ data
        ```
        
        Vertaling :
        
        ``` json
        {"unquoted": "data \\ data"}
        ```
    
      - Multi-line Unquoted  
        Bij multi-line unquoted strings wordt een enkele
        newline-karakter vervangen door een spatie en wordt de witruimte
        rond elke regel getrimd. Een volledige lege regel wordt
        vervangen door een newline-karakter. Voorbeeld :
        
        ``` yaml
        multi unquoted:
          line1
            line2
          line3
        
          line4
        
        
          line5
        ```
        
        Vertaling :
        
        ``` json
        {"multi unquoted": "line1 line2 line3\nline4\n\nline5"}
        ```
    
      - Multi-line enkele aanhalingstekens  
        Dit lijkt sterk op de multi-line unquoted strings. Voorbeeld :
        
        ``` yaml
        multi single quoted: 'line1''\nline1a
            line2
          line3
        
          line4
        
        
          line5'
        ```
        
        Vertaling :
        
        ``` json
        {"multi single quoted": "line1'\\nline1a line2 line3\nline4\n\nline5"}
        ```
    
      - Multi-line dubbele aanhalingstekens  
        Dit lijkt sterk op de multi-line unquoted strings maar er kunnen
        karakters ge-escaped worden. Voorbeeld :
        
        ``` yaml
        multi double quoted: "line1\nline1a
            line2
          line3
        
          line4
        
        
          line5"
        ```
        
        Vertaling :
        
        ``` json
        {"multi double quoted": "line1\nline1a line2 line3\nline4\n\nline5"}
        ```
    
      - literal block  
        ondersteunt verschillende bloknotaties waarbij nieuwe regels
        bewaard blijven. Hierbij wordt de insprong, die afwijkt van de
        uitlijning niet weg getrimd. Ook wordt er geen escaping
        toegepast.
        
          - Standaard (`|`)  
            Verwijdert elke lege regel op het einde van de string, maar
            behoudt één newline-karakter op het einde van de string.
            Voorbeeld :
            
            ``` yaml
            literal: |
              line1a\nline1b
                line2
              # not a comment
              end
            
            # end of statement
            ```
            
            Vertaling :
            
            ``` json
            {"literal": "line1a\\nline1b\n  line2\n# not a comment\nend\n"}
            ```
        
          - Keep (`|``+`)  
            Behoudt elke lege regel op het einde van de string.
            Voorbeeld :
            
            ``` yaml
            literal: |+
              line1a\nline1b
                line2
              # not a comment
              end
            
            # end of statement
            ```
            
            Vertaling :
            
            ``` json
            {"literal": "line1a\\nline1b\n  line2\n# not a comment\nend\n\n"}
            ```
        
          - Trim (`|``-`)  
            Verwijdert elke lege regel op het einde van de string en
            heeft ook geen newline-karakter op het einde van de string.
            Voorbeeld :
            
            ``` yaml
            literal: |-
              line1a\nline1b
                line2
              # not a comment
              end
            
            # end of statement
            ```
            
            Vertaling :
            
            ``` json
            {"literal": "line1a\\nline1b\n  line2\n# not a comment\nend"}
            ```
    
      - folded block  
        ondersteunt verschillende bloknotaties waarbij een regeleinde
        vervangen wordt door een spatie, wanneer de volgende lijn de
        uitlijning respecteert. Elke lege regel wordt wel
        geïnterpreteerd als een nieuwe regel. Hierbij wordt de
        insprong, die afwijkt van de uitlijning niet weg getrimd. Ook
        wordt er geen escaping toegepast.
        
          - Standaard (`>`)  
            Verwijdert elke lege regel op het einde van de string, maar
            behoudt één newline-karakter op het einde van de string.
            Voorbeeld :
            
            ``` yaml
            literal: >
              line1a
              line1b
                line2
            
              line3
            
            # end of statement
            ```
            
            Vertaling :
            
            ``` json
            {"literal": "line1a line1b\n  line2\n\nline3\n"}
            ```
        
          - Keep (`>``+`)  
            Behoudt elke lege regel op het einde van de string.
            Voorbeeld :
            
            ``` yaml
            literal: >+
              line1a
              line1b
                line2
            
              line3
            
            # end of statement
            ```
            
            Vertaling :
            
            ``` json
            {"literal": "line1a line1b\n  line2\n\nline3\n\n"}
            ```
        
          - Trim (`>``-`)  
            Verwijdert elke lege regel op het einde van de string en
            geen newline-karakter op het einde van de string. Voorbeeld
            :
            
            ``` yaml
            literal: >-
              line1a
              line1b
                line2
            
              line3
            
            # end of statement
            ```
            
            Vertaling :
            
            ``` json
            {"literal": "line1a line1b\n  line2\n\nline3"}
            ```

  - ‘yes’ en ‘no’  
    `yes` en `no` zijn een extra notatie voor de booleaanse waarden
    `true` en `false`.

  - Omzetting naar tekstuele types  
    Wanneer er bij `stdin`, `stdout` en `stderr` geen strings gebruikt
    worden, maar getallen en booleaanse waarden, dan kan de
    uiteindelijke tekstuele data afwijken van wat je bedoelde.
    Bijvoorbeeld:
    
    ``` yaml
    stdin: 077
    ```
    
    Interpreteren als een octaal getal: \(7 \cdot 8 + 7 = 63\).
    
    ``` yaml
    stdin: "63"
    ```

## Omzetten

Om -testplannen te vertalen naar de -testplannen voor , kan er
gebruikgemaakt worden van een Python script, dat deel uitmaakt van . Dit
script kan terug gevonden op GitHub repository\[6\] van . Het script kan
uitgevoerd worden met één van de 4 volgende commando’s (en combinaties)
in de root directory van de GitHub repository:

``` shell-session
$ # Standaardinvoer - standaarduitvoer
$ python3 -m tested.translate_dsl < testplan.yaml > testplan.json
$ # Korte opties
$ python3 -m tested.translate_dsl -i testplan.yaml -o testplan.json
$ # Lange optienamen
$ python3 -m tested.translate_dsl --dsl testplan.yaml --json testplan.json
$ # Positionele argumenten
$ python3 -m tested.translate_dsl testplan.yaml testplan.json
```

1.  Origineel zie
    <https://dodona.ugent.be/nl/courses/27/activities/1047652305/>

2.  Origineel zie
    <https://dodona.ugent.be/nl/courses/392/series/3920/activities/726249058/>

3.  Origineel zie
    <https://dodona.ugent.be/nl/courses/392/series/3922/activities/444829407/>

4.  Zie
    <https://github.com/dodona-edu/universal-judge/tree/master/exercise/objects>

5.  Een huidige beperking in .

6.  <https://github.com/dodona-edu/universal-judge>