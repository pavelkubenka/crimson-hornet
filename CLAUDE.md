# Crimson Hornet

8bitová vertikální střílečka (danmaku) v prohlížeči. Celá hra je jediný soubor `index.html`
(HTML + JS modul, bez knihoven a bez build kroku). Web: GitHub Pages z repozitáře
`pavelkubenka/crimson-hornet`, větev `main`.

## Pravidla spolupráce

- Komunikace **česky**, komentáře v kódu také česky.
- Po každé dokončené změně **commit a push do `main`** (GitHub Pages se nasadí samo).
  Commit zprávy česky, stručně popisují změnu z pohledu hráče.
- Historie má zůstat čistá: žádné ladicí commity, nic z `local/`.
- Na „proveď kritickou revizi“: vypsat nálezy seřazené podle závažnosti a **zeptat se**, zda je opravit. Neopravovat bez souhlasu.
- Hraje se na Windows v Chrome (klávesnice, gamepad) i na Androidu v Chrome (dotyk). Změny musí fungovat na obojím.

## Neměnná omezení

- **Retro 8bitová grafika.** Svět se kreslí do malého bufferu `LOW` (W/PX × H/PX, výchozí `PX = 3`, tj. 160×240)
  a zvětšuje se na `MAIN` bez vyhlazování. Nové herní objekty a efekty patří do `LOW`, ne do plného rozlišení.
  V plném rozlišení se kreslí jen HUD a texty.
- Složka `local/` je soukromá (gitignored). Nic z ní necommitovat a nezmiňovat ji v repozitáři.

## Orientace v kódu (`index.html`)

- Plátno 480×720, pevný krok simulace 60 Hz (`tick`). Klávesa G přepíná `PX` mezi 3 a 2.
- Při načtení se procedurálně generuje grafika: pozadí `buildBG()` a sprity `reliefSprite(w, h, parts, S, o)`
  (tvary `SP`, `POLY`, `RR`, `ELL`, `mir`, `camo`, `grime`, `GLASS` …).
- Průběh mise: `buildScript()` s `at(t, fn)` a `from(n, t, fn)`. `from` spustí událost až od n-tého kola (`loop >= n-1`).
  Boss přichází v `BOSS_T`.
- Nepřátelé: spawn funkce `spawnXxx`, chování v `updateEnemies()`, kreslení v `drawEnemy()` a `drawEnemyShadow()`,
  zničení v `kill()`. Velcí nepřátelé (behemoth, hive) při příletu bosse odlétají.
- Skóre a životy: `addScore()`, hranice života navíc jsou v `EXTENDS` (3, 8, 15, 24, 35, 48 mil., pak po 15 mil.),
  maximum `LIVES_MAX`. Hranice odpovídají typickému skóre hráče na konci misí. Až bude známé skóre z konce 4. mise, dorovnat je.
- Hudba a zvuky: WebAudio, `AU`, `SFX`, `musicTick()` a `musicMode()` ('normal' / 'intro' / 'boss' / 'victory').
  Přepnutí skladby čeká na dobu taktu. Úvod a fanfáru bosse uživatel schválil, neměnit je bez požádání.
- Ztráta grafického kontextu: `gfxCheck()` a `gfxReload()` na konci modulu. Pády GPU procesu Chrome
  (ovladač nebo karta, Windows LiveKernelEvent 141) smažou plátna a hra se pak znovu načte.
  Obnova bez ztráty rozehrané hry byla zvažovaná, uživatel ji zatím nechce.
- Úložiště: `localStorage` `crimson_hornet_hi` a tabulka skóre (`BOARD_KEY`), `sessionStorage` `crimson_hornet_gfx`.

## Testování

- Hru otevřít v prohlížeči (stačí soubor nebo GitHub Pages). Testovací háček `window.__game` zpřístupňuje
  `state`, `enemies`, `score`, `addScore`, `P`, `boss`, `stageT`, `setT(t)`, `loop` (lze nastavit), `music` atd.
  Přes něj lze skočit do libovolného času mise nebo kola.
- Zvuk se v automatickém testu ověřit nedá, to musí posoudit uživatel.
