# lem.dk

Statisk side på GitHub Pages (domænet står i `CNAME`). Alt ligger i `index.html`: HTML, CSS i `<style>` øverst og JavaScript i `<script>` nederst. Der er ingen build: det, der ligger på `main`, er live på lem.dk.

Data (ture, næste tur, ideer, wall of fame) ligger ikke i repoet. Siden henter og gemmer dem i et Google Sheet via et Apps Script (`APPS_SCRIPT_URL` og funktionen `api()` i scriptet).

## Hvem ændrer hvad

- **'Næste tur'** passes af en af vennerne via fork og pull request. Søren godkender og merger.
- **Alt andet** er Sørens. `coefficient/` (koefficient-prognosen) opdateres automatisk af Claude flere gange om ugen. Rør det ikke.

Hvis du arbejder på 'Næste tur', så hold dig til sektionen herunder. Hvis en ændring kræver noget uden for den (fx navigation, fælles CSS-klasser som `.btn-sm`, `.fi`, `.overlay`, eller `api()`), så skriv det tydeligt i pull requestens beskrivelse.

## 'Næste tur' i index.html

Find delene på deres kommentarer og navne. Linjenumre flytter sig.

- **CSS:** blokken fra `.next-trip-wrap` til `.confirmed-val` i `<style>`. Klasserne starter med `nt-`, `idea-`, `vote-` og `confirmed-`.
- **HTML:** `<!-- NÆSTE TUR -->` (`#secNext`) med den bekræftede plan (`#confirmedPanel`) og ønsker og ideer (`#ideasList`, `#addIdeaSection`).
- **Redigér-vinduet:** `<!-- CONFIRMED TRIP EDIT MODAL -->` (`#confirmedOverlay`, felterne `cfDest`, `cfDate`, `cfMatch`, `cfTransport`, `cfHotel`, `cfNotes`).
- **JavaScript:** afsnittet `// NÆSTE TUR` frem til `// WALL OF FAME`: `renderNextTrip`, `renderIdeas`, `addIdea`, `voteIdea`, `deleteIdea`, `openConfirmedEdit`, `saveConfirmed`.
- **Menupunktet:** `#nav-next` i headeren og `#mnav-next` i mobilmenuen. Sektionen vises med `showSection('next')`.

### Data

- Fanen `nexttrip` i Sheet'et er nøgle/værdi-par: `destination`, `date`, `match`, `transport`, `hotel`, `notes`. Læses med `api({method:'GET',sheet:'nexttrip'})` og gemmes med `api({action:'setNext',key,value})`.
- Fanen `ideas` har rækker med `id`, `title`, `type` (`destination` / `event` / `time`), `detail`, `votes`, `author`. Bruges med `action:'add'`, `'delete'` og `'vote'`.

At ændre selve planen eller ideerne er en ændring i Sheet'et, ikke i koden: brug "Rediger plan" på siden eller Sheet'et direkte. Et nyt felt i planen kræver både en ny nøgle i `saveConfirmed` og `renderNextTrip` og et nyt input i redigér-vinduet. Apps Script'et ligger ikke i repoet: tjek med Søren, om det gemmer nye nøgler, før du bygger på det.

## Arbejdsgang

1. Fork `soren-myl/lem`, lav ændringen på en branch i din fork.
2. Test ved at åbne `index.html` lokalt i en browser. Den henter rigtige data fra Sheet'et, så "Gem plan", nye ideer og stemmer skriver til de rigtige data.
3. Send en pull request til `soren-myl/lem` med en kort beskrivelse og gerne et skærmbillede.

Siden er på dansk. Hold samme stil: Bebas Neue til overskrifter, DM Sans til tekst og farverne fra `:root` (`--pitch`, `--lime`, `--chalk` osv.), også så ost-temaet (`body.cheese`) stadig virker.
