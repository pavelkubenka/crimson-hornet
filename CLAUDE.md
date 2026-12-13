# Crimson Hornet

8bitová vertikální střílečka (danmaku) v prohlížeči. Celá hra je jediný soubor `index.html`
(HTML + JS modul, bez knihoven a bez build kroku). Web: GitHub Pages z repozitáře
`pavelkubenka/crimson-hornet`, větev `main`.

## Pravidla spolupráce

- Komunikace s uživatelem **česky**, komentáře v kódu také česky.
- Po každé dokončené změně **commit a push do `main`** (GitHub Pages se nasadí samo).
  Commit zprávy česky, stručně popisují změnu z pohledu hráče.
- Historie má zůstat čistá: žádné ladicí commity.
- Na „proveď kritickou revizi“: vypsat nálezy seřazené podle závažnosti a **zeptat se**, zda je opravit. Neopravovat bez souhlasu.
- Hraje se na Windows v Chrome (klávesnice, gamepad) i na Androidu v Chrome (dotyk). Změny musí fungovat na obojím.
- **Experimenty** („udělej experiment, možná se vrátíme“) dělat v samostatné větvi, ne v `main`.
  Do `main` je sloučit až po souhlasu uživatele, jinak větev smazat.

## Neměnná omezení

- **Retro 8bitová grafika.** Svět se kreslí do malého bufferu `LOW` (W/PX × H/PX, výchozí `PX = 3`, tj. 160×240)
  a zvětšuje se na `MAIN` bez vyhlazování. Nové herní objekty a efekty patří do `LOW`, ne do plného rozlišení.
  V plném rozlišení se kreslí jen HUD a texty.
- **Existuje jen tato 8bitová verze.** Jiné verze hry nevytvářet, neukládat ani nezmiňovat.
- **Všechny texty ve hře jsou anglicky** a všude je retro font **Press Start 2P** (`PIX`), včetně návodu,
  pauzy, zadání jména a načítací obrazovky. Jiné písmo nepoužívat. Font nemá znaky jako ▲▼↑↓·;
  šipky kreslí `pixTri()` z kostiček. Font je široký (znak ≈ velikost písma), texty držet krátké
  a velkými písmeny, aby se vešly do šířky 480.
- **Vzhled letadel:** měkké „předrenderované 3D“ stínování z `relief()` uživatel chce zachovat.
  Experiment s kreslenou ilustrací (tuš na obrysech, stínování v plochách) odmítl.
  Odmítl i zcela nové modely nepřátel ve stylu Junyi Inoueho (dieselpunk, ošoupaný nátěr, měděný boss);
  stávající podoba nepřátel zůstává.

## Orientace v kódu (`index.html`)

- Plátno 480×720, pevný krok simulace 60 Hz (`tick`). Klávesa G přepíná `PX` mezi 3 a 2.
- Při načtení se procedurálně generuje grafika: pozadí `buildBG()` a sprity `reliefSprite(w, h, parts, S, o)`
  (tvary `SP`, `POLY`, `RR`, `ELL`, `mir`, `camo`, `grime`, `GLASS` …). Všechna letadla včetně hráče
  (`SHIP`) i bosse jdou přes `relief()`.
- Průběh mise: `buildScript()` s `at(t, fn)` a `from(n, t, fn)`. `from` spustí událost až od n-tého kola (`loop >= n-1`).
  Boss přichází v `BOSS_T`.
- Nepřátelé: spawn funkce `spawnXxx`, chování v `updateEnemies()`, kreslení v `drawEnemy()` a `drawEnemyShadow()`,
  zničení v `kill()`. Velcí nepřátelé (behemoth, hive) při příletu bosse odlétají.
- Skóre a životy: `addScore()`, hranice života navíc jsou v `EXTENDS` (3, 8, 15, 24, 35, 48 mil., pak po 15 mil.),
  maximum `LIVES_MAX`. Hranice odpovídají typickému skóre hráče na konci misí. Až bude známé skóre z konce 4. mise, dorovnat je.
- Paluba pevnosti (`DECK`, `DECK_FRONT`, `DECK_BACK`, `deck`, `updateDeck()`, `drawDeck()`): pozadí při příletu
  a souboji s hlavním bossem. Vjíždí, až je u horního okraje obrazovky otevřené moře (`stageT >= SEA0 - H + 300`, zároveň s nápisem WARNING; proto je `BOSS_T` 7600), po konci souboje (`clearT`) odjede a kolo pokračuje nad mořem.
- Texty: `txt(s, x, y, size, col, align, font = PIX)` kreslí do `MAIN`. Obrazovky `drawTitle()`, `drawEntry()`,
  `drawBoard()`, game over a pauza v `render()`.
- Hudba a zvuky: WebAudio, `AU`, `SFX`, `musicTick()` a `musicMode()` ('normal' / 'intro' / 'boss' / 'victory').
  Přepnutí skladby čeká na dobu taktu. Úvod a fanfáru bosse uživatel schválil, neměnit je bez požádání.
- Ztráta grafického kontextu: `gfxCheck()` a `gfxReload()` na konci modulu. Pády GPU procesu Chrome
  (ovladač nebo karta, Windows LiveKernelEvent 141) smažou plátna a hra se pak znovu načte.
  Obnova bez ztráty rozehrané hry byla zvažovaná, uživatel ji zatím nechce.
- Úložiště: `localStorage` `crimson_hornet_hi` a tabulka skóre (`BOARD_KEY`), `sessionStorage` `crimson_hornet_gfx`.
  Tabulku vrací do výchozího stavu (`DEFAULT_BOARD`) dvojí stisk F9 nebo Delete (stejnou klávesou do 3 s)
  na úvodní obrazovce nebo po konci hry (`boardResetKey()`, `drawResetMsg()`); v návodu je jako poslední řádek, jen u klávesnice.
  Delete je tam kvůli notebookům, kde F9 bez Fn ovládá jas nebo hlasitost.

## Testování

- Lokálně: `python -m http.server 8765` v kořeni projektu (ve vestavěném prohlížeči konfigurace `hra`
  v `.claude/launch.json`, ta se necommituje). Po úpravě načíst s jiným `?v=N`, jinak prohlížeč drží starou verzi.
- Testovací háček `window.__game` zpřístupňuje `state`, `enemies`, `score`, `addScore`, `P`, `boss`, `stageT`,
  `setT(t)`, `loop` (lze nastavit), `bullets`, `paused`, `music` atd. Přes něj lze skočit do libovolného času mise nebo kola.
- Hra se při ztrátě fokusu okna (`blur`) sama pozastaví, což se při spouštění JS z nástrojů děje pořád.
  V testu to potlačí `addEventListener('blur', e => e.stopImmediatePropagation(), true)`.
- Když je panel vestavěného prohlížeče skrytý, `requestAnimationFrame` neběží a hra stojí. Pak testovat přes
  `/.claude/raf.html` (necommituje se): hru otevře v iframe a smyčku pohání časovačem; háček je `f.contentWindow.__game`.
- Do pole `bullets` nevkládat ručně vyrobené objekty: chybí jim sprite a herní smyčka spadne.
- Zvuk se v automatickém testu ověřit nedá, to musí posoudit uživatel.
