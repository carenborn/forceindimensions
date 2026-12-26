# Force in dimensions

*En bro försvinner. En flicka ropar från andra sidan. Hur tar du dig över när själva världen har vikt sig?*

**Force in dimensions** är ett mörkt fantasyäventyr för en spelare. Utforska tio banor i tredje person, lös pussel och möt väktarna som står mellan dig och vägen hem. Spelet körs direkt i webbläsaren och har svensk text.

## Spela

Öppna spelets publicerade GitHub Pages-sida på en dator och välj **Börja vandringen**. Du kan också ladda ner [index.html](./index.html) och öppna filen i en modern webbläsare med WebGL.

Alla tio banor är tillgängliga från start via **Välj bana**. Ett manuellt banval ersätter din senaste sparpunkt. Välj **Fortsätt vandringen** om du vill fortsätta där du slutade.

## Två perspektiv, en värld

Du spelar som Einar, brobyggaren som lade varje sten i bron till sin hemby. Den kväll solen svartnar hör han sin dotter Signe ropa. Sedan försvinner bron.

Vandringen börjar med en gren, en eldstad och en grotta dold bakom torra vinblad. Bortom den första avgrunden väntar en siare som kan lära Einar att vika världen.

- **3D · Djupvärlden** — Se dig omkring, undersök föremål och möt fiender med svärdet.
- **2D · Skuggplanet** — I sidovy kan klippor som ligger långt ifrån varandra i djupet bilda en sammanhängande väg. Hitta rätt plats innan du växlar tillbaka.
- **Strider mellan dimensionerna** — Senare i äventyret får du en trollstav som skjuter lila magiska klot. Undvik projektiler, slåss mot flygande monster och följ bossarna mellan perspektiven.

Varje bana avslutas med en boss. När bossen faller behöver du fortfarande ta diamanten. På vägen mot finalen öppnar den en röd portal till nästa värld.

## Kontroller

Spelet anpassar hjälptexterna efter den styrmetod du använder. Tabellen visar standardinställningarna med Xbox-knappnamn för handkontrollen.

| Handling | Tangentbord och mus | Handkontroll |
| --- | --- | --- |
| Förflytta dig i 3D | W, A, S, D | Vänster spak |
| Gå i sidled i 2D | A, D | Vänster spak åt vänster eller höger |
| Se dig omkring i 3D | Mus | Höger spak |
| Spring | Håll Shift | Håll LB |
| Hoppa | Mellanslag | A |
| Interagera eller prata | E | X |
| Svinga, hugga eller skjuta | Vänsterklick eller F | RT |
| Växla mellan 3D och 2D | Q | Y |
| Visa ledtråd | H | Styrkors upp |
| Pausa | Esc | Start |
| Slå av eller på musiken | M | Via ljudinställningarna |
| Växla fullskärm | F11 | Via grafikinställningarna |

Håll inne attackknappen för att skjuta flera klot med trollstaven. Under **Inställningar** kan du ändra tangentbindningar, känslighet, grafik och ljud.

## Tips inför vandringen

- Lägg märke till i vilken ordning du tänder sigillen. Följden kan ändras mellan spelomgångar.
- Om en väg verkar sluta vid ett stup kan det hjälpa att se den från sidan.
- Dialogerna ligger kvar tills du rör dig. Interagera med karaktären igen om du vill läsa om samtalet.

## Sparningar och prestanda

Spelet sparar automatiskt vid vägskäl och avklarade moment. Framsteg och inställningar lagras lokalt i webbläsaren. De följer inte med mellan datorer, webbläsarprofiler eller olika webbadresser med skilda domäner. Om du rensar webbplatsens data försvinner även sparningen.

Vid låg bildfrekvens kan du sänka **Renderingsskala** eller stänga av **Dynamiska skuggor** under **Inställningar → Grafik**.

## Publicera på GitHub Pages

Webbversionen består av en enda fil på cirka 22 MB. Bilder, texturer, musik och ljudeffekter är inbäddade i HTML-filen. Inga paket, byggsteg eller någon separat spelserver behövs.

1. Lägg `index.html` i rotmappen på den gren du vill publicera.
2. Öppna **Settings → Pages** i GitHub-repot.
3. Välj **Deploy from a branch** under **Build and deployment**.
4. Välj grenen som innehåller spelet, exempelvis `main`, och mappen `/ (root)`. Klicka på **Save**.
5. När publiceringen är klar öppnar du spelet med **Visit site**. Lägg gärna till adressen under **About → Website** i repot så att besökare enkelt hittar spelet.

Första laddningen kan ta en stund eftersom hela äventyret hämtas på en gång.
