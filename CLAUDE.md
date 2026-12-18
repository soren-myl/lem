# lem.dk

Statisk side på GitHub Pages (domænet står i `CNAME`). Alt ligger i `index.html`: HTML, CSS i `<style>` øverst og JavaScript i `<script>` nederst. Der er ingen build: det, der ligger på `main`, er live på lem.dk.

Data (ture, næste tur, ideer, wall of fame) ligger ikke i repoet. Siden henter og gemmer dem i et Google Sheet via et Apps Script (`APPS_SCRIPT_URL` og funktionen `api()` i scriptet).

## Hvem ændrer hvad

- **'Næste tur'** passes af en af vennerne via fork og pull request. Søren godkender og merger.
- **Alt andet** er Sørens. `coefficient/` (koefficient-prognosen) opdateres automatisk af Claude flere gange om ugen. Rør det ikke.

Hvis du arbejder på 'Næste tur', så hold dig til sektionen herunder. Hvis en ændring kræver noget uden for den (fx navigation, fælles CSS-klasser som `.btn-sm`, `.fi`, `.overlay`, eller `api()`), så skriv det tydeligt i pull requestens beskrivelse.

## 'Næste tur' i index.html

Find delene på deres kommentarer og navne. Linjenumre flytter sig.

Sektionen har to faser. Først stemmer de 6 (`NT_VOTERS`) med 👍 på forslag i tre grupper: fly ud, fly hjem og overnatning. Når nogen trykker "Lås valget", viser sektionen en statusside med de valgte forslag og turinfo. "Lås op" går tilbage til afstemningen.

- **CSS:** blokken fra `.next-trip-wrap` til `.nt-empty` i `<style>`. Klasserne starter med `nt-`, `idea-`, `vote-` og `confirmed-`.
- **HTML:** `<!-- NÆSTE TUR -->` (`#secNext`). `#ntApp` bygges af JavaScript (afstemning eller statusside). Ønsker og ideer (`#ideasList`, `#addIdeaSection`) står under.
- **Vinduer:** `<!-- CONFIRMED TRIP EDIT MODAL -->` er turinfo (`#confirmedOverlay`, felterne `cfDest`, `cfDate`, `cfMatch`, `cfOther`, `cfNotes`). `<!-- NÆSTE TUR: NYT FORSLAG -->` (`#ntPropOverlay`) og `<!-- NÆSTE TUR: LÅS VALGET -->` (`#ntLockOverlay`).
- **JavaScript:** afsnittet `// NÆSTE TUR` frem til `// WALL OF FAME`. Konstanterne `NT_VOTERS`, `NT_OWN_FLIGHT` (Ribe flyver fra Billund) og `NT_GROUPS` står øverst. `renderNextTrip` henter data (`ntLoad`) og tegner (`renderNtApp` → `ntVotingHtml` eller `ntStatusHtml`). Handlinger: `ntToggleVote`, `ntSaveProposal`, `ntDeleteProposal`, `ntSaveLock`, `ntUnlock`, `saveConfirmed`. Ideerne: `renderIdeas`, `addIdea`, `voteIdea`, `deleteIdea`.
- **Menupunktet:** `#nav-next` i headeren og `#mnav-next` i mobilmenuen. Sektionen vises med `showSection('next')`.
- **Hvem er du:** navnet gemmes i browseren (`localStorage` nøglen `lemVoter`). Der er ingen login.

### Data

- Fanen `nexttrip` er nøgle/værdi-par: `destination`, `date`, `match`, `otherflights`, `notes` (turinfo), `locked` (navnet på den, der låste; tom = ikke låst) og `win_ud`, `win_hjem`, `win_overnatning` (id på det valgte forslag). Læses med `api({method:'GET',sheet:'nexttrip'})` og gemmes med `api({action:'setNext',key,value})`. De gamle nøgler `transport` og `hotel` bruges ikke længere.
- Fanen `proposals` har `id`, `group` (`ud` / `hjem` / `overnatning`), `title`, `link`, `times` (tider for fly, datoer for overnatning), `price` (pris i alt), `persons` (antal, prisen dækker), `author`. Pris pr. person = `price / persons`.
- Fanen `votes` har `id`, `proposalId`, `voter`. Én række er én 👍. At fjerne en 👍 er `delete` på rækkens id.
- Sheets kan lave tider, datoer og tal om. Tekstfelter gemmes derfor med `'` foran (`ntAsText`) og læses med `ntTxt`.
- Fanen `ideas` har rækker med `id`, `title`, `type` (`destination` / `event` / `time`), `detail`, `votes`, `author`. Bruges med `action:'add'`, `'delete'` og `'vote'`.

At ændre forslag, stemmer eller turinfo er en ændring i Sheet'et, ikke i koden: brug knapperne på siden eller Sheet'et direkte. Et nyt felt i turinfo kræver en ny nøgle i `NT_INFO_FIELDS`, et nyt input i turinfo-vinduet og visning i `ntStatusHtml`. Apps Script'et ligger ikke i repoet. Det opretter selv nye faner, men kender kun kolonnerne for de faner, Søren har sat op: tjek med ham før en ny kolonne.

## Arbejdsgang

1. Fork `soren-myl/lem`, lav ændringen på en branch i din fork.
2. Test ved at åbne `index.html` lokalt i en browser. Den henter rigtige data fra Sheet'et, så "Gem plan", nye ideer og stemmer skriver til de rigtige data.
3. Send en pull request til `soren-myl/lem` med en kort beskrivelse og gerne et skærmbillede.

Siden er på dansk. Hold samme stil: Bebas Neue til overskrifter, DM Sans til tekst og farverne fra `:root` (`--pitch`, `--lime`, `--chalk` osv.), også så ost-temaet (`body.cheese`) stadig virker.
