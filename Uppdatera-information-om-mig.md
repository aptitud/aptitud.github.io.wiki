# Uppdatera information om mig
Informationen om varje medarbetare som visas styrs från enda fil som heter [fellows.json](https://github.com/aptitud/AptiWeb2.0/blob/gh-pages/fellows.json). Du kan enkelt (eller ... ja... ganska enkelt) uppdatera den här, direkt på github. 

## Uppdatera fellows.json
1. Gå till filen ovan och klicka på edit (en liten penna till höger ovanför kodfönstret).
2. Nu kan du uppdatera informationen om dig i filen
3. Notera att detta är ett slags programmeringsspråk som heter JSON (JavaScript Object Notation) så det är viktigt att få med alla komman och semikolon. Säkrast är att kopiera från någon tidigare. 
4. När du är klar scrollar du längst ner på sidan i browsern, till "Commit changes" och skriver en liten beskrivning av vad du just gjorde, t.ex. "Lade till länk till min blog"
5. Klicka på "Commit changes" och ca 1 min senare är dina ändringar live på www.aptitud.se

## Basinformation
Det är bara 3 enklas saker du **måste** ange eller så kommer du se konstig ut på sidan:
* **name** - ditt namn. Notera att det används för att bygga ihop din email adress så stava rätt. Själv klart kan du använda ÅÄÖ och så. T.ex. Magnus Hübner kommer att bli magnus.hubner@ vårt företagsnamn .se och Håkan Alexander blir hakan.alexander. 
* **img** - namnet på din bildfil. Använd de 3 första bokstäverna i ditt för och efternamn. Marcus Hammarberg blir marham.jpg. Se till att ta en bild eller du får ha "the dreaded troll" som ansikte... How's that for peer pressure :P 
* **desc** - en kort klatchig beskrivning om dig. Inte för lång dock. Typ 50 ord

Det är allt du behöver göra. Det är över nu. Eller ...?

## Tjänster och kontakter
Förutom sakerna ovan kan du lägga till ett antal tjänster där folk kan hitta dig, läsa mer om dig eller förundras över dina vackra bilder. Du *måste* inte lägga till dessa men det ger så klart en bättre bild av hela dig. 

Här är en lista av de saker som du kan lägga till:
* **phone** - ditt telefon nummer. Inga space eller sånt, bara 07xx-1234567
* **blog** - URL till din blog. T.ex. http://thecuriousdeveloper.com 

## Övriga
Eftersom vi alla är olika och håller till på olika ställen finns också möjlighet att fritt lägga till länkar till vilken tjänst som helst (nästan). Vi supportar [följande tjänster](http://fortawesome.github.io/Font-Awesome/icons/#brand).

Eftersom detta är friare så är det lite klurigare att lägga till men jag ska hålla dig i handen. Var inte orolig. Dessa tjänster finns i en lista (eller array) som heter services. Om den är helt tom ser den ut så här
```javascript
"services" : []
```

Inom [ och ] listar du alla de tjänster som du vill visa. Varje tjänst måste ha ett namn och en url definierad. Så här ser en tjänst ut:
```javascript
{ "name" : "linkedin",       "url" : "https://se.linkedin.com/in/marcushammarberg" }
```

Det som du anger som "name" är viktigt. Det måste vara exakt som det är angivet på http://fortawesome.github.io/Font-Awesome/icons/#brand för vi använder det namnet för att hitta ikonen för tjänsten. 

Här är ett helt exempel för en uppmärksamhetstörstande konsult
```javascript
"services" : [
        { "name" : "twitter",        "url" : "http://twitter.com/marcusoftnet" },
        { "name" : "github",         "url" : "http://github.com/marcusoftnet" },
        { "name" : "linkedin",       "url" : "https://se.linkedin.com/in/marcushammarberg" },
        { "name" : "stack-overflow", "url" : "http://stackoverflow.com/users/314670/marcus-hammarberg" },
        { "name" : "slideshare",     "url" : "http://slideshare.net/marcusoftnet/" }
]
```
**Notera** det lilla kommat i slutet av de första raderna. Det visar att det kommer mera och det kommat måste vara med. Det behöver *inte* vara med för sista raden. Igen är det enklast att kopiera hela listan från någon.

### Lägga till en ny tjänst
Så vill om jag lägga ut en länk till min Facebook gör jag följande:

1. Gå till http://fortawesome.github.io/Font-Awesome/icons/#brand
1. Sök efter "Facebook" på sidan och inse att det är "facebook" med bara små bokstäver och inget annat. För Facebook, det kan vara annorlunda för andra tjänster
1. Lägg till (se ovan) en ny rad, längst ner, bland dina tjänster som ser ut så här ```{ "name" : "facebook",     "url" : "https://www.facebook.com/marcusoft.net/" }```
1. Glöm inte att lägga till det lilla kommat i slutet på raden **innan** din Facebook-rad, eftersom det nu "kommer mera"

## Ett fullt exempel
Här är ett fullt exempel på som du kan utgå ifrån
```javascript
{
    "img": "marham.jpg",
    "name": "Marcus Hammarberg",
    "desc": "Coach med agilt/lean fokus och stark koppling till det praktiska. .NET / JavaScript utvecklare i botten. Motto: Få agile att fungera i praktiken! Gift, 3 barn, bor i Indonesien. Känd från TV",
    "blog": "http://www.marcusoft.net",   
    "phone": "0768-1234567",
    "services" : [
        { "name" : "twitter",        "url" : "http://twitter.com/marcusoftnet" },
        { "name" : "github",         "url" : "http://github.com/marcusoftnet" },
        { "name" : "linkedin",       "url" : "https://se.linkedin.com/in/marcushammarberg" },
        { "name" : "stack-overflow", "url" : "http://stackoverflow.com/users/314670/marcus-hammarberg" },
        { "name" : "slideshare",     "url" : "http://slideshare.net/marcusoftnet/" }
    ]
}
```