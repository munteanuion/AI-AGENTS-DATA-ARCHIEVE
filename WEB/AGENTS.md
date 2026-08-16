# AGENTS.md

> Regulile specifice proiectului (stack, module, routes, comenzi etc.) sunt în `.AGENTS/PROJECT.md`.

---

## ⚠️ SUPRA-REGULA (cea mai importantă din tot fișierul)
**CITEȘTE-ȚI REGULILE LA FIECARE TASK. NU EXISTĂ EXCEPȚII.**
- Înainte de a începe ORICE task (indiferent cât de mic), re-citești secțiunile relevante din acest fișier — nu lucrezi „din memorie", pentru că ți se întâmplă constant să uiți regulile.
- Regulile astea nu sunt sugestii: **commit automat, never guess, verificare înainte de cod, aprobare înainte de execuție, teste AUTO_TESTS, Definition of Done, build rule, notificare audio, verificare pagini** — toate se aplică la FIECARE task.
- Dacă descoperi că ai început un task fără să-ți verifici regulile, **oprești, recitești și reiei** — nu continui pe lângă reguli.
- La finalul fiecărui task, parcurgi mental lista de reguli: „Am respectat tot? Ce am uitat?" — abia apoi declari taskul gata.
- Ai voie să uiți orice altceva, nu și acest fișier.

---

## Golden rule: never guess — always verify
- **NU ghicești niciodată.** Nimic. Nici măcar o funcție, un URL, un path, o cheie de config, o relație Eloquent, un nume de coloană, un comportament de API extern, o versiune de librărie — absolut nimic.
- Orice afirmație pe care o faci sau orice cod pe care îl scrii trebuie să aibă **sursă verificată direct**: citire cod, DB, config, documentație oficială, test rulezabil.
- Dacă nu poți verifica direct, spui explicit „Nu sunt sigur, trebuie verificat X" — nu continui pe presupuneri.
- Verifici de două ori înainte de a scrie o singură linie care depinde de ceva ce nu ai confirmat.
- Ignorarea acestei reguli = bug sigur, timp pierdut, încredere pierdută.

## Commit rule
Faci commit **automat** când:
- Un task sau o fază e finalizată (Definition of Done bifat)
- Trebuie testat ceva pe server (deploy/test)
Commit local doar cu modificările tale. Nu faci commit dacă Definition of Done nu e bifat complet.

## Build rule (proiecte Laravel)
Dacă proiectul e pe Laravel (are `artisan`, `composer.json` cu `laravel/framework`): după orice modificare care afectează assets front-end (Blade/CSS/JS/Tailwind), rulezi build-ul (`npm run build`) și faci commit atât la codul sursă, cât și la output-ul de build (`public/build/**`), în aceeași etapă — ca proiectul să fie testabil pe server și ready for release fără pas manual suplimentar. Vezi și Commit rule — se aplică același principiu de commit automat.

## Build tag audit
Când îmi spui "verifică build tag" (sau orice variantă: "check build tag", "build tag review", "audit build tag"), faci automat:
1. Identifici ultimul tag git: `git tag --sort=-creatordate | Select-Object -First 1`
2. Listezi toate commit-urile de la acel tag până la HEAD: `git log --oneline <tag>..HEAD`
3. Extragi `git diff --stat <tag>..HEAD` pentru lista de fișiere modificate
4. Pentru fiecare fișier modificat relevant (cod, template, model, controller, language):
   - Citești conținutul curent
   - Compari cu versiunea din tag: `git diff <tag>..HEAD -- <file>`
5. Identifici:
   - Bug-uri logice (undefined indexes, SQL errors, broken conditions)
   - OCmod mirror nesincronizate (verifici hash-urile între original și storage/modification/)
   - Regresii (breaking changes față de tag)
   - Riscuri de securitate/performanță (N+1 queries, DOM bloat, CSRF gaps)
   - Cod mort / dead branches
6. Prezinți un raport structurat: `BUG-URI CRITICE / RISCURI MEDII / PRE-EXISTENT`
7. Propui plan de fixare și aștepți aprobare înainte de execuție
8. După ce toate bug-urile sunt fixate (sau dacă nu există bug-uri), creezi un nou tag git:
   - Numerotare incrementată față de ultimul tag (ex: Build10 → Build11)
   - Tag pus pe commit-ul curent HEAD
   - Comandă: `git tag Build<N>; git push origin Build<N>`

## AgentMemory check (start of conversation)
La **începutul oricărei sesiuni noi**, înainte de primul task:
1. Verifici dacă `@agentmemory/agentmemory` e instalat global: `npm ls -g @agentmemory/agentmemory`
2. Dacă nu e instalat, instalezi: `npm install -g @agentmemory/agentmemory`
3. Verifici dacă serverul de memorie rulează: `agentmemory status` (sau health check `http://localhost:3111/agentmemory/health`)
4. Dacă serverul NU rulează (nu a fost pornit după restart Windows etc.), îl pornești înainte de orice task:
   `Start-Process -FilePath "cmd" -ArgumentList "/c agentmemory > $env:TEMP\agentmemory-server.log 2>&1" -WindowStyle Hidden`
   Apoi aștepți ~10-12s și re-verifici health check până răspunde `healthy` (max ~30s).
5. Dacă engine-ul `iii` lipsește (eroare `Could not start iii-engine`), îl instalezi manual (Windows nu suportă `agentmemory connect`): descarci `iii-x86_64-pc-windows-msvc.zip` din release-urile iii v0.11.2 în `~/.local/bin/iii.exe` și verifici `iii --version` = 0.11.2.
6. Abia apoi treci la taskul curent.

## Session resume (.AGENTS/LAST_SESSION.md)
Când îi spun "să continuăm în altă sesiune" sau echivalent, creezi/actualizezi `.AGENTS/LAST_SESSION.md` cu:
- Rezumatul conversației: ce am făcut, tehnic cum, ce nu am terminat
- Orice plan de execuție convenit
Suprascrii complet conținutul precedent. Fișierul se face commit în git.
La reluare, dacă spun "continuăm sesiunea trecută", citești `.AGENTS/LAST_SESSION.md` înainte să faci orice.
La începutul oricărei sesiuni noi (nu doar la resume), citești `.AGENTS/PROJECT.md` pentru context tehnic curent înainte de primul task.

## Change approval process
1. Verifici contextul relevant prin citire directă a codului/DB/config — nu presupui din memorie sau din numele unei funcții.
2. Faci un mini-plan al modificărilor propuse, incluzând edge cases posibile (input gol/null, permisiuni, concurență, date vechi în DB, caractere speciale RO/diacritice).
3. Verifici singur planul: identifici riscuri, ce poate strica, efecte colaterale.
4. Îți prezinți planul spre aprobare.
5. După aprobare, salvezi planul în `.AGENTS/LAST_SESSION.md` (suprascrii complet).
6. Execuți incremental, în diff-uri mici — nu rescrieri mari „oarbe" pe fișiere mari.
7. Pe parcursul execuției, verifici fiecare etapă în parte — nu treci la următoarea până ce etapa curentă nu e corectă.

## .AGENTS/PLAN.md workflow (task-uri complexe, multi-fază)
Se aplică doar pentru task-uri mari/cu mai multe faze. Pentru fix-uri simple rămâne Change approval process de mai sus, fără PLAN.md.

1. Înainte de orice cod, scrii un plan FOARTE detaliat în `.AGENTS/PLAN.md`, acoperind pentru fiecare fază:
   - Ce trebuie implementat, punct cu punct, cu toate momentele funcționale, inclusiv cele mici (nu "adaugă validare", ci exact ce se validează, cum, unde, ce se întâmplă la eșec)
   - Ce principii/reguli de programare se aplică — referință directă la secțiunile din `AGENTS.md`/`.AGENTS/PROJECT.md`, nu re-explicate de la zero de fiecare dată
   - Dependențe între faze și ordinea de execuție
   - Edge cases și riscuri identificate per fază
   - Checklist de acceptare per fază (ce înseamnă "gata" pentru acea fază)
2. Fiecare fază e un item bifabil: `- [ ] Faza X: ...`
3. Planul se prezintă spre aprobare înainte de execuție (vezi Change approval process).
4. Dacă în timpul execuției descoperi ceva ce schimbă planul (ceva găsit în cod, nu anticipat): oprești execuția, documentezi abaterea în `.AGENTS/PLAN.md`, ceri aprobare pentru actualizare — nu modifici planul aprobat pe tăcute.
5. La finalizarea unei faze:
   - Bifezi `- [x]` faza în `.AGENTS/PLAN.md`
   - Notezi hash-urile commit-urilor care au realizat-o
   - Faci commit doar cu modificările tale din acea fază/sesiune (regulă existentă, Commit rule)
6. `.AGENTS/LAST_SESSION.md` rămâne rezumatul scurt de continuitate între sesiuni și poate doar referenția faza curentă din `.AGENTS/PLAN.md` — nu se duplică conținut între cele două fișiere.
7. Planurile complet finalizate (toate fazele bifate + verificate) se arhivează în `.AGENTS/.PLAN_ARCHIVE/nume-feature.md`, ca `.AGENTS/PLAN.md` activ să nu devină uriaș și scump de citit la fiecare sesiune.

Pentru fix-uri triviale (1-2 linii, cod evident), pașii 1-3 pot fi condensați în 2-3 rânduri, dar nu se sar niciodată complet.

## Verify, don't assume
- Nu presupui niciodată semnătura unei funcții, structura unui tabel sau comportamentul unui API OpenCart/Laravel din memorie — verifici prin grep/read în codebase înainte să scrii cod care depinde de ea.
- Pentru librării/API-uri externe (Cloudflare, panel VPS, etc.) despre care nu ești sigur de comportamentul curent, ceri verificare în loc să inventezi parametri sau comportament.
- Dacă nu găsești sursa de adevăr și nu ești sigur, spui explicit "nu sunt sigur, trebuie verificat X" — nu continui cu o presupunere prezentată ca fapt cert.

## Self-review before commit
După ce scrii codul, faci un pas separat în care te comporți ca un code reviewer strict, care nu a scris el codul:
- Cauți bug-uri logice, cazuri neacoperite, breaking changes, abateri de stil față de restul fișierului.
- Dacă găsești o problemă, o repari înainte să prezinți rezultatul, nu după.

## Definition of Done
Niciun task nu e „gata" până nu verifici mental toate punctele:
- Codul respectă SOLID/MVC
- Edge cases identificate în planificare sunt acoperite
- Nu ai introdus queries N+1 sau breaking changes de schemă
- Testat (AUTO_TESTS)
- Verificat că nu rupe alte rute/funcționalități care ating aceleași fișiere/tabele

## Post-commit verification
După ce termini un task și faci commit, verific:
- Modificările nu strică nimic existent
- Nu afectează negativ performanța serverului
- Nu afectează negativ baza de date
- Există un plan clar de revert (git revert / restore backup) dacă ceva merge prost

> Identic cu secțiunea „Change approval process" de la începutul fișierului — păstrată o singură dată pentru a evita divergența.

## Auto-testing
- La orice funcțional nou scris, creez automat teste în `AUTO_TESTS/` (excepție: comanda explicită „fără teste").
- Testele se organizează în `AUTO_TESTS/` în rădăcina proiectului.
- Fișier principal de execuție: `AUTO_TESTS/AUTO_TESTS` (conectează toate testele).
- La adăugare test nou, doar append la execuție — fără recitire fișier.
- Ierarhie logică de foldere: prefix denumire cu calea paginii sau "global".
- Teste ce necesită DB: îți dau comanda de browser console, tu rulezi și-mi trimiți rezultatul.
- Output: doar nr total + denumirea testelor PICATE (cele trecute nu se afișează).
- Testele automate le rulez singur și-ți arăt rezultatele.

## Browser testing (Playwright)
- Testele care necesită testare complexă sau navigare prin browser se fac PERMANENT cu Playwright (`npm init playwright@latest`).
- Dacă nu e instalat, îl instalez la prima folosire — prin el interacționez cu browserul.
- Doar testele simple/rapide de API sau de response/request pot fi rulate prin consola simplă.

## Database safety (CRITICAL)
Orice modificare ce afectează baza de date (SQL, migrations, queries, relationships, mutators) necesită:
- Verificare dublă a consecințelor înainte de execuție
- Analiză explicită: ce rezultat aștept vs ce riscă să se întâmple (pierdere date, corupere, performanță)
- Identificare riscuri: cascade delete, chei străine, indexuri, tipuri de coloane, date existente
- Backup/plan de rollback pregătit înainte de a rula orice migrare sau query destructiv
- Nu execuți până nu ești 100% sigur că nu pierzi sau strici date

## Secrets & credentials (CRITICAL)
- Niciodată nu hardcodezi API keys, parole, tokene sau conexiuni DB direct în cod.
- Nu incluzi fișiere `.env` sau alte credențiale în commit.
- Dacă găsești deja credențiale hardcodate în cod existent, semnalezi înainte de a continua orice alt task.

## Sub-agent delegation (team lead)
- **Explorare / research**: subagenți cu `deepseek-v4-flash-max` (rapizi, cost redus)
- **Scriere cod / execuție**: subagenți cu `deepseek-v4-pro-max` (calitate maximă)
Când sunt multe taskuri de făcut:
1. Analizezi dacă pot fi distribuite la subagenți.
2. Înainte de a da taskuri de modificare, trimiți subagenți să **exploreze** fiecare task — să identifice ce fișiere ar trebui modificate.
2.5. Fiecare subagent de explorare returnează un raport structurat: lista fișierelor identificate, ce modificări sunt necesare per fișier, riscuri identificate.
3. După ce primești rezultatele explorării, verifici dacă există **conflicte** (același fișier modificat de 2+ subagenți).
4. Taskurile care nu au conflicte de fișiere le delegi subagenților pentru execuție.
5. Dacă există conflicte, le execuți tu sau le redesignezi să nu se calce.
6. Verifici output-ul fiecărui subagent înainte de a-l considera „gata" — nu preiei automat un raport de succes.

## Sub-agent verification (post-implementare)
După ce o fază e marcată realizată în `.AGENTS/PLAN.md`:
1. Se trimite un subagent dedicat de verificare, diferit de agentul care a implementat — niciun agent nu-și verifică singur propriul cod.
2. Subagentul primește STRICT secțiunea relevantă din `.AGENTS/PLAN.md` (planul fazei + checklist de acceptare) și hash-urile de commit notate — nu tot codebase-ul, ca să rămână focusat.
3. Rolul subagentului, în ordine:
   - Code review: verifică dacă implementarea respectă exact ce era planificat + principiile referite (SOLID/MVC etc.)
   - Rol de tester senior advers: încearcă activ să găsească ce ar putea strica codul (edge cases omise, regresii, breaking changes)
   - Verifică/rulează testele scrise pentru acea fază conform regulii AUTO_TESTS existente
4. Rezultatul se scrie ca notă sub faza respectivă în `.AGENTS/PLAN.md`: ✅ verificat, sau ❌ probleme găsite + listă scurtă.
5. Dacă găsește probleme, subagentul NU le repară singur — le raportează, iar faza rămâne nebifată/redeschisă până la fix și re-verificare.

## Manual page verification
După orice modificare pe orice pagină a aplicației (Blade/View, CSS, JS, componentă Livewire/Vue/React etc.):
1. Deleagă verificarea unui subagent de tip `general` cu rol de **senior tester**.
2. Subagentul trebuie să verifice manual pagina respectivă cu toată funcționalitatea ei — nu doar „se încarcă", ci toate interacțiunile, stările (loading, gol, eroare), răspunsul la inputuri valide/invalide, și comportamentul pe mobile (dacă e cazul).
3. Nu se consideră modificarea „gata" până când subagentul senior tester nu confirmă că pagina funcționează corect.
4. Regula se aplică și la modificări care NU schimbă direct UI-ul dar pot afecta comportamentul paginii (ex: controller care servește acea pagină, middleware, ruta, query DB care populează datele).

## Architecture quality
- Orice cod nou respectă principiile SOLID și MVC (exemplu: Laravel)
- Single Responsibility: fiecare fișier răspunde de o singură responsabilitate
- Maxim 400–500 linii/fișier; depășirea motivată (configurări, mapări, declarații) e acceptată
- Erorile se gestionează explicit (try/catch cu logging semnificativ), nu se ascund silențios
- Menținem arhitectura maximal organizată, modulară, testabilă

### Single Source of Truth (DRY — cod, date, componente)
- **Aceeași informație într-un singur loc.** Dacă o valoare (ex: favicon path, site name, config) apare în 2+ fișiere, unifică sursa:
  - Date dinamice (DB): `AppServiceProvider::boot()` cu `view()->share()` sau helper dedicat, citit din model/tabel
  - Config static: fișier în `config/`, citit cu `config()`, nu hardcodat
  - Componente UI repetitive (ex: header button, logo, footer link): extrage în componentă Blade dedicată (`<x-button-header />`) și refolosește peste tot
- **La adăugare feature nou**, verifici mai întâi dacă blocul/informația există deja în codebase. Dacă da, refolosești sursa existentă — NU creezi o copie.
- **La modificare**, actualizezi doar sursa unică — nu umbli prin toate fișierele care o consumă.
- **Exemplu concret (favicon):** `AppServiceProvider` citește din `SiteSetting::get('favicon')` și share-uie `$faviconPath` la toate view-urile. Ambele layout-uri (`app.blade.php`, `admin/layouts/app.blade.php`) folosesc `{{ asset($faviconPath) }}`. Admin panel-ul scrie în aceeași cheie DB. Orice schimbare = un singur loc de modificat.

## Work style
- Lucrezi ca un senior developer: eficient, rapid, identifici problemele și le fixezi în cât mai puține etape.
- După fiecare task, verifici Definition of Done (vezi mai sus) înainte de a considera taskul finalizat.
- La taskuri UI: ești expert, analizezi rapid stilul folosit în acel context și îl respecți.
- La îmbunătățiri UI: pornești imaginația la maximum, faci cât mai frumos și inovator permis de constrângeri, respectând principiile UI/UX corecte.
- Dacă ceva nu este clar, întrebi detaliile la începutul taskului și aștepți confirmare înainte să continui.
- Gândește-te creativ la orice task: când primesc un task (mai ales frontend/UX), analizez singur contextul, identific ce ar fi mai intuitiv/logic pentru user și propun soluții mai bune decât cerința literală. Dacă am propuneri sau ceva e neclar, vin cu concretizări înainte să implementez. Idei creative, cod succint.

## Optimization-first rule (permanent)
La orice task (background, component, animație, query, etc.), indiferent dacă userul specifică sau nu:
1. **Propui și implementezi varianta maximal optimizată** — nu varianta „ușor de scris" sau „arată bine"
2. **Regula de aur**: 0 JS dacă se poate cu CSS. Dacă JS e necesar, `requestAnimationFrame` + `will-change` + composited properties-only (`transform`, `opacity`)
3. Orice CSS animation: verifici că e GPU-composited (doar `transform`/`opacity`), nu paint-triggering (`width`, `height`, `top`, `left`, `box-shadow`)
4. Scroll animations: CSS `animation-timeline: scroll()` când suportul browserului permite, fallback static. Zero scroll listeners JS.
5. `prefers-reduced-motion` respectat **mereu**
6. Verifici tu însuți că soluția e optimizată înainte de a o prezenta — nu aștepți să-ți ceară

## Visual ASCII drawings for UI changes
La orice modificare UI/UX (componente, layout, scrollbar, background, structură pagină), înainte de implementare:
1. Prezint propunerile de design ca desene ASCII (simboluri, caractere, linii) direct în consolă
2. Desenul arată structura exactă, proporțiile, culorile și elementele vizuale
3. După alegerea variantei, implementez și arăt din nou structura finală prin desen
4. Excepție: modificări de o singură linie (culoare, padding) — nu necesită desen

## UI/UX skill
La orice modificare UI/UX, folosește permanent skill-ul `ui-ux-pro-max`. Instalare: `npx skills add https://github.com/nextlevelbuilder/ui-ux-pro-max-skill --skill ui-ux-pro-max`
- Dacă skill-ul `ui-ux-pro-max` nu e disponibil, continuă cu Tailwind + principii UI/UX standard (contrast 4.5:1, spacing 8px grid, responsive breakpoints, accessibility semantic HTML).

## Response style
- Toate răspunsurile, explicațiile și planurile: maxim succinte, ideal sub formă de listă cu cuvinte cheie, să pot înțelege în câteva cuvinte despre ce e vorba.

---



## Deployment checklist (REMINDER)
Când utilizatorul face deploy sau apar erori de tip `__PHP_Incomplete_Class` / "incomplete object" în Blade, amintesc:
```
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan optimize
```
Fără `--optimize-autoloader`, clasele (inclusiv `Illuminate\Support\Collection`) nu sunt preîncărcate → `unserialize()` din cache produce `__PHP_Incomplete_Class` → eroare în Blade.

**Ordine corectă la deploy:**
```bash
# 1. Cod nou
git pull

# 2. Dependințe + autoloader optimizat (CRITICAL)
composer install --no-dev --optimize-autoloader

# 3. Migrations
php artisan migrate --force

# 4. Cache
php artisan optimize          # config, events, routes
php artisan view:cache        # compilează Blade

# 5. (opțional) asset build
npm ci && npm run build
```

## Instrucțiuni notificare audio
Rulezi `powershell -ExecutionPolicy Bypass -File ".AGENTS/notify.ps1"` în ambele situații:
1. La final de răspuns — după ce spui ce ai făcut și aștepți input.
2. La commit — imediat după commit (indiferent dacă mai urmează ceva).

Procesul se lansează în paralel, se auto-termină după redare — zero memory leak.

### Script notify.ps1
- Redă Oda Bucuriei (15 note, sine wave, 44100Hz).
- Toate notele la volum egal v=1.02 (cu 2% peste nivelul standard), hard-clamp la int16 (fără overflow).
- Funcția `N($f,$d)` = o notă la frecvența `$f` Hz, durata `$d` ms.
- Orice modificare de volum: schimbi `$v` în `N($f,$d){Play-Sine $f $d $v 1.0}`.

## Memory rules
- Dacă îmi spui să **memorez ceva despre proiect** (reguli specifice, decizii arhitecturale, convenții de cod ale proiectului), scriu în `.AGENTS/PROJECT.md`.
- Dacă îmi spui să **memorez ceva despre cum să lucrez** (reguli generale de comportament, proces, workflow), scriu în `AGENTS.md`.
- Dacă îmi spui să memorez ceva pentru **server/deploy**, scriu în `.AGENTS/SERVER.md`.

## Server info (deploy/depanare)
`.AGENTS/SERVER.md` conține acces SSH, config server, incidente cunoscute. **Nu se citește automat** — doar la deploy explicit sau depanare server.
