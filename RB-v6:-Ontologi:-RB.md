Några noder har en label. Dessa är alltid unika. De kan användas för direkta referenser eller nycklar. Exempelvis har alla predikat unika labels. Du kan söka upp en nod via dess label i sökfältet.

Några noder har referenser till cyc eller wikipedia för att koppla samman dem med motsvarande koncept i andra ontologier. OpenCyc kan installeras lokalt eller navigeras via http://sw.opencyc.org/

Viktiga klasser och predikat bör ha en beskrivning som ligger i själva noden. Presentationssidan för noden läser normalt in alla arcs vilket kan ta lång tid första gången det sker, innan innehållet har cachats.

## Klasser (i urval)

* [resource](#resource)
* [class](#class)
* [predicate](#predicate)
* [literal](#literal)
* [rule](#rule)

## resource

Databasen består av resources och literals. Dessa tillsammans kallas för noder.

Arcs är en sorts resources. Denna is-relation lagras inte i databasen. (För skulle den det skulle den bli ytterligare en arc med en is-relation, rekursivt.)

Arcs består av subjekt, predikat och värde. Värdet kan vara resource eller literal. Arcs har även ett antal andra properties. Arcs pekar från subjekt till värde.

Properties för en resource är de arcs som har resourcen som subjekt. Dvs de arcs som pekar från resourcen. Properties inkluderar även de metoder som resroucen har så som objekt, ibland kallat dynamiska eller virtuella properties. En del properties lagras som metadata i databasen för arcs och nodes. Andra properties lagras i andra databaser och knyts till noder via metoder.

Literals är inte resources. RB har dock möjligheten att skapa en "Literal resource" eller "value node" som då skapar en resource som representerar en specifik literal, som då kan ha ytterligare properties.


## class

### Predikat

* scof : sub-class of. is-relationer härleds via rules huvudsakligen baserat på scof-properties
* class_form_url : Används för att visa individuell instans av klassen (rev_is)
* class_list_url : Används för att visa lista med alla/urval av klassens instanser
* class_handled_by_perl_module : anger vilken perl-klass instanser av klassen ärver metoder ifrån

### Objekt-hiearki

Här är den grundläggande objekt-hiearkin i vilka ovanstående ingår, som motsvaras av klasser i RB. Detta är de objekt som retuneras i databassökningar. Alla andra noders klass-hiearki definieras direkt i databasen och ärver från Resource eller Literal. 

Webbgränssnittet visar varje resource arv-hiearki. Starten är en dynamisk genererad klass under RDF::Base::Metaclass som sätts samman för varje resource baserat på dess (aktiva) is-relationer.

* Object
    * List
        * Arc::List
        * Pred::List
        * Search::Result
    * Node
        * Undef
        * Literal
        * Resource
            * Arc
            * Pred
            * Resource::Literal
            * Rule
            * User

## predicate

Ett predikat har alltid en label och en range. Range anger datatypen för motsvarande properties, som kan vara en typ av literal eller resource. domain anger vilka resources som kan använda predikatet i sina properties. Range_card_max specifcerar kardinalitet, dvs hur många properties med det specifika predikatet som varje resource kan ha.

### Predikat (i urval)

* domain 
* range
* range_card_max

### Predikat, globala (i urval)

Predikat bör knytas till en så snäv domän som möjligt. Av historiska skäl saknar många predikat en domän. Här är ett urval av universella predikat som kan användas överallt.

* is
* name
* description
* admin_comment
* has_cyc_id
* has_wikipedia_id
* watches
* seen_by
* unseen_by
* has_custom_data
* weight

### Dynamiska predikat, globala (i urval)

Några centrala dynamiska predikat, som alltså är implementerade som metoder, är globalt definierade så att de kan användas likvärdigt med vanliga predikat i databassökningar.

* id
* desig
* plain
* label
* created
* created_by
* size

## literal

RB har internt 4 datatyper: valtext, valbin, valdate och valfloat.

### valtext

Sparas i UTF8. Indexeras. Alla valtexts sparas även i en förenklad form i valclean som är anpassad för effektiv sökning. (Tror maxstorleken är ca 1GB)

Datatyper (i urval)

* text : vanligaste formatet
    * textbox : För block av text
        * acuumulative_text : specifikt för en logg eller lista av textblock
* term : för "korta" texter så som namn, id-strängar och liknande
* url
* password : bör normalt inte visas i klartext (lagras dock okrypterat)

### valbin

Sparas som binärsträng (som kan inkludera null-bytes). Indexeras inte. Maxstorlek ca 1 GB.

Används huvudsakligen av datatypen text_large.

### valdate

Indexeras. Inkluderar datum, tid och tidszon. Från 4713 BC till 294276 AD med mikrosekund-upplösning.

### valfloat

Indexeras. 15 decimaler.

Datatyper (i urval)

* bool
* float
* int

## rule

En implementation av syllogismer som sparas i databasen. Härledningar triggas när arcs tillkommer eller försvinner. Härledda arcs flaggas som "indirect". Arcs som skapats på andra sätt än genom härledning flaggas som "explicit". Om en speciell arc inte längre kan härledas raderas den såvida den inte är explicit.

Webbgränssnittets nod-vy kan visa härledda arcs genom länken "Indirekta". vänster kolumn visar antalet härledningssteg för indirekta arcs och "E" för direkta. Klicka på siffran för att få upp detaljer om den specifika arcen, där den förklarar hur den infererats.

De två viktigaste reglern är:

    { ?a :is ?b. ?b :scof ?c. } => { ?a :is ?c }
    { ?a :scof ?b. ?b :scof ?c } => { ?a :scof ?c }

Förrutom dessa syllogismer implementeras andra typer av härledningar programmatiskt i perl-klasser knytna till de specifika noderna via class_handled_by_perl_module.
