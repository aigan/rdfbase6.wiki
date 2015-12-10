# node API

    /lib/rb6.js exporterar en implementation av ttget

Exempel på metod för att slå upp en persons id:

    var rb6 = require('./rb6');
    module.exports.get_person = function(fullname, fn) {
    rb6.ttget("find(is=C.person,name=nameVariabel).as_json",
              {nameVariabel:fullname})
        .on('end',function(){
            fn(this.json.data[0]);
        });
    }
# JSON API

Skicka HTTP GET/POST direkt till RB-servern med lämplig authentication.

Exempel för att få alla properties för noden 4273:

    http://rb.mydomain.com:7789/ajax/1/4273/?access_token=secret

Path är `/ajax/1/<command>` där "1" ar api-versionen.

## /ajax/1/`<id>`

Retunerar alla properties för noden `<id>`. Detta är en genväg för /ajax/1/`<id>`/props.

## /ajax/1/`<id>`/revprops

Retunerar alla reverse properties för noden `<id>`.

## /ajax/1/`<id>`/get/`<pred>`

Retunerar alla properties för propertien `<pred>` för noden `<id>`

## /ajax/1/`<id>`/revget/`<pred>`

Retunerar alla properties för reverse-propertien `<pred>` för noden `<id>`

## /ajax/1/ttget

Använder TT för att exekvera ett uttryck och retunerar resultatet.

De främsta tillgängliga funktionerna är:
* rb
* find
* get
* create
* query_desig
* C
* timeobj
* literal
* to_json
* from_json

Extra variabler kan sättas genom parametern params som är en json-strän.

Uttrycket skickas i parametern expr.

Exempel:

    http://rb.mydomain.com:7789/ajax/1/ttget/?
        access_token=secret&
        expr=get(4273).as_json

#ttget exempel för arc-detaljer

    http://rb.mydomain.com:7789/ajax/1/ttget/?access_token=secret&expr=
    get(4273).arc_list.as_json([
        'pred.label',
        'value.as_json_value',
        'created',
        'created_by.id'])

arc_list ger en lista med arcs som kan ha egna arcs utöver annan metadata, som beskrivs i RDF::Base::Arc.

Metoden as_json_value retunerar id för noder och strängar för literals.


#ttget exempel jämfört med neo4j cypher

Cypher är ett frågespråk för neo4j. Här är några exempel på hur du kan
omforma en cypher-fråga till motsvarande ttget.

Exemplen är tagna från en applikation för ärendehantering och logidatabas.


1.

cypher:

    MATCH (l:IssueLabel) RETURN l ORDER BY l.name

ttget:

    C.rg7t1_issue_label.rev_is.sorted.as_json(['id','name','rg7t1_color'])

2. 

cypher:

    MATCH (l:IssueLabel) WHERE l.name =~ '(?i).*" + q + ".*' RETURN count(*) AS cnt

ttget:

    find(is=C.rg7t1_issue_label,name_clean_like=q).size

3.

cypher:

    MATCH (l:IssueLabel) WHERE l.name =~ '(?i).*" + q + ".*' RETURN l 
          ORDER BY l.name SKIP " + (page * 40) + " LIMIT 40

ttget:

    find(is=C.rg7t1_issue_label,name_clean_like=q).sorted
        .set_page_size(40).from_page(page).as_json(['id','name','rg7t1_color'])

4.

cypher:

    CREATE (:IssueLabel {name:'" + ob.label + "', color:'" + ob.color + "'})

ttget:

    create(is=C.rg7t1_issue_label, name=label, rg7t1_color=color).as_json

5.

cypher:

    MATCH (l:IssueLabel) WHERE id(l) = " + ob.id + " SET l.name = '" + ob.label + "', l.color = '" + ob.color + "'

ttget:

    get(id).update(name=label,rg7t1_color=color).as_json

6.

cypher:

    MATCH (l:IssueLabel)-[r]-() WHERE id(l) = " + lId + " DELETE r

ttget:

    get(id).remove


## Fler exempel på databasfrågor

Få tag på noden med namnet "Avisita Travel":

    get( name = "Avisita Travel" )

Få en sorterad lista med alla vars namn börjar med "Jonas":

    find( name_begins = "Jonas" ).sorted

Hitta boenden med fler än 10 rum:

    find( total_no_rooms_gt = 10 )

Hitta boenden i Gnosjö:

    get(name ='Gnosjö', is=C.city).rev_in_region(is = C.lodging)

Hitta boenden i Gnosjö eller Värnamo:

    find(name =['Gnosjö','Värnamo'], is=C.city)
        .rev_in_region(is = C.lodging).flatten

Alternativt, slå samman resultaten från två sökningar:

    get(name ='Gnosjö', is=C.city).rev_in_region(is = C.lodging).merge( 
        get(name ='Värnamo', is=C.city).rev_in_region(is = C.lodging)  
    )

Hitta bokningskunder utan telefonnummer:

    find(is = C.booking_client, telephone_exist = 0)

Lista bekräftade logibokningar, men ta inte med underärenden om huvudärendet fortfarande är aktivt och ligger i samma kö. Sortera på i första hand ankomstdatum och i andra hand på signaturen för vår referens

    get(30428670).revlist('is')
        .find('not'={rev_has_member={is=queue,due_exist=1}})
        .sorted(['arrival.desig','our_reference.name_short'])

Detaljer är gömda i dokumentationen för Node, Resource, List, med mera.
