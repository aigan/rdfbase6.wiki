Se `language` för lista på språk.

``?language :code ?term.`` tvåbokstavs-koden för respektive språk.

``?text :is_of_language ?language.`` anger språk för en text eller annan nod

``?login_account :setting_language ?language.`` anger gränssnittets språk för inloggad agent.

**Value nodes** eller **Literal resources** är resources som representerar en specifik literal. (Mer specifikt är det inte literaln i sig som representeras utan snarare den literal som en viss arc pekar på, vilken kan uppdateras med nya versioner utan att förändra dess value-node.)

## Exempel: Bed & Breakfast (i N3)

    1009 scof lodging;
        name [ "Bett & Frühstück"; is_of_language [ code "de" ]];
        name "B & B";
        name [ "Rum & Frukost"; is_of_language swedish ];
        name [ "Bed & Breakfast"; is_of_language english ];
        name [ "Bed & Breakfast"; is_of_language swedish; weight "1" ].

I detta exempel har vi valt att använda det engelska namnet även på svenska, men ändå känna igen den svenska översättningen. (Noden för tyska har ingen label så vi representerar den med des code-property.)

## loc

**loc** är en metod för text-literals som väljer ut en literal baserat på språk-preferens och tillgängliga alternativ och retunerar en textsträng (snarare än ett literal-objekt). För att exempelvis få tag på lodging med aktuellt språk: 

    C.lodging.name.loc

Urvalet baseras på vilka språk som aktiverats för den aktuella webbplatsen, vilket språk besökaren valt (bland annat baserat på browser-inställningen), konfigurerad prioritering av språk när förstaval inte finns eller när webbläsaren inte skickat med en egen prioritering, samt viktningen av de literals som finns.

## desig

**desig** är en metod som är implementerad överallt och returnerar en lämplig text-representation av aktuell nod. Den väljer ut sträng från name, name_short, label, id eller något annat som är specifikt implementerat för den aktuella klassen. Så i de flesta fall kan du skriva

    C.lodging.desig

istället för ``C.lodging.name.loc``. 

Det finns ett antal varianter av desig anpassade för olika ändamål:

* as_html
* desig
* longdesig
* shortdesig
* sysdesig
* syskey


## translatable

Textsträngar har sina översättningar i databasen under ``translatable``. Här är ett exempel för strängen "About":

    [
      is translatable;
      translation_label "About";
      has_translation [ "Om"; is_of_language swedish ];
      has_translation [ "About"; is_of_language english ];
    ].

## webpage

Även block av html (pageparts) kan översättas. Detta är en del av RB CMS för att hantera innehåll på webbplatser. Pageparts kan vara knutna till specifik sida (exempelvis ``/index#news``) eller tillgängliga för valfri webbsida (exempelvis ``#news``). Huvudblocket av text kan även ligga direkt på webbsidans nod (exempelvis ``/index``).

Exempel på pagepart till inloggninssida:

    [
      is webpage;
      code "/login";
      has_member
      [
        is website_text;
        code "/login#pre";
        has_html_content [ "...htmlkod..."; is_of_language swedish ];
        has_html_content [ "...htmlkod..."; is_of_language english ];
      ]
    ].

Exempel på webbsida med enstaka pagepart och titel:

    [
      is webpage, website_text;
      code "/info/services";
      name ["Abbonemang; is_of_language swedish ];
      name ["Packages"; is_of_language english ];
      has_html_content ["...htmlkod..."; is_of_language swedish ];
      has_html_content ["...htmlkod..."; is_of_language english ];
    ].
