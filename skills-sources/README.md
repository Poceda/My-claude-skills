# Skills sources

Seznam skillů a nástrojů, které používám s Claude Code, s odkazem na zdroj a přesným
instalačním postupem. Cíl: napsat Claudovi „stáhni si skills-sources a nainstaluj to"
a on si podle tohoto souboru vše nainstaluje sám.

## Pokyny pro Claude

- **Každý nový skill nejdřív zkontroluj skillem `skill-inspector` (SkillSpector) a teprve potom
  ho nainstaluj.** Skenuj přesně tu verzi (tag nebo commit), která se bude instalovat. Výsledek
  skenu uživateli shrň a při vysokém riziku nic neinstaluj bez jeho souhlasu.
- Postupuj podle sekce každého skillu níže. Před instalací si přečti jeho README a SKILL.md
  a upozorni na hooky, telemetrii, čtení cookies nebo spouštění stažených skriptů.
- Instaluj globálně (pro všechny projekty), ne do jednoho projektu.
- Instalace nástrojů z internetu (`curl | sh` a podobně) vždy nejdřív potvrď s uživatelem.
- Do tohoto veřejného repozitáře nikdy nepiš osobní cesty, tokeny, ani odkazy na soukromé repozitáře.
- Po instalaci nový skill přidej do tohoto souboru (zdroj, příkaz, poznámky).

## Nástroje, které skilly potřebují (macOS, Apple Silicon, bez práv správce)

| Nástroj | K čemu | Instalace |
|---|---|---|
| `uv` | instalace Python nástrojů (SkillSpector) | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Node.js + `npx` | instalace skillů přes `npx skills add` | tarball LTS z https://nodejs.org/dist/ do `~/.local/node` (ověřit kontrolní součet) |
| GitHub CLI (`gh`) | práce s GitHubem | binárka z https://github.com/cli/cli/releases do `~/.local/bin` (ověřit kontrolní součet) |

Do `~/.zshrc` patří: `export PATH="$HOME/.local/bin:$HOME/.local/node/bin:$PATH"`

Přihlášení do GitHubu dělá uživatel sám: `gh auth login` (GitHub.com, HTTPS, přihlášení přes prohlížeč).

## Nainstalované skilly

### SkillSpector (NVIDIA) – skener bezpečnosti skillů

- Zdroj: https://github.com/NVIDIA/SkillSpector
- K čemu: zkontroluje skill před instalací, jestli není škodlivý nebo přehnaně oprávněný.
  Skenovaný skill nikdy nespouští.
- Instalace CLI:

  ```bash
  uv tool install --python 3.13 'skillspector[mcp] @ git+https://github.com/NVIDIA/skillspector.git'
  ```

- Instalace skillu `skill-inspector` (globálně, pro všechny projekty):

  ```bash
  mkdir -p ~/.claude/skills/skill-inspector
  curl -sSfL https://raw.githubusercontent.com/NVIDIA/SkillSpector/main/skills/skill-inspector/SKILL.md \
    -o ~/.claude/skills/skill-inspector/SKILL.md
  ```

- Ověření: `skillspector --version`
- Poznámky: ve výchozím stavu posílá obsah skenovaných souborů zvolenému LLM poskytovateli
  (vypnutí: `--no-llm`). Kontrola závislostí posílá názvy balíčků na OSV.dev.
  Potřebuje Python 3.12 nebo 3.13, `uv` ho stáhne samo.
- Aktualizace: `uv tool upgrade skillspector`

### last30days (mvanhorn) – výzkum témat za posledních 30 dní

- Zdroj: https://github.com/mvanhorn/last30days-skill
- Nainstalovaná verze: tag **v4.10.0** (commit `392dc4f`), jen skill bez pluginu (bez Stop hooku)
- K čemu: hledá téma napříč Redditem, X, YouTube, TikTokem, Hacker News, Polymarketem a dalšími zdroji.
- Kontrola SkillSpectorem: skóre 100/100, ale po prohlídce zdrojů verdikt **CAUTION**. Většina nálezů jsou
  falešné poplachy nebo obranné kontroly. Skutečné riziko je čtení cookies z prohlížeče a klíčů z Keychain,
  což skill dělá jen po výslovném souhlasu.
- Instalace (jen skill, pro všechny projekty). Nejdřív naskenovat přesný tag, pak zkopírovat:

  ```bash
  git clone https://github.com/mvanhorn/last30days-skill.git src
  git -C src fetch origin refs/tags/v4.10.0 && git -C src checkout --detach refs/tags/v4.10.0
  skillspector scan src/skills/last30days --no-llm
  cp -R src/skills/last30days ~/.claude/skills/last30days
  ```

- Zásady: souhlas s čtením cookies (`FROM_BROWSER`, `BROWSER_CONSENT`) nedávat, pokud ho nepotřebuješ.
  Skill funguje i bez nich. API klíče nastavovat jen pro zdroje, které chceš používat.
- Poznámka: instalace jako plugin přidá Stop hook `capture_brief_hook.py`, který ukládá briefy
  do `~/Documents/Last30Days`. Vypnutí: `LAST30DAYS_AUTO_CAPTURE=off`.

### Remotion (remotion-dev) – 14 uživatelských skillů pro tvorbu videí v Reactu

- Zdroj: https://github.com/remotion-dev/remotion (složka `packages/skills/skills`)
- Nainstalovaná verze: tag **v4.0.549** (commit `1c7ec4e`)
- Skilly: remotion-best-practices, captions, create, docs, elements, interactivity, license, maps, markup,
  multimedia, render, saas, studio, upgrade.
- Pozor: složka `.agents/skills` v tomtéž repu (69 skillů) je pro vývojáře samotného Remotionu, neinstalovat.
- Kontrola SkillSpectorem: 69 nálezů (3 HIGH, 66 MEDIUM), verdikt **APPROVE**. HIGH nálezy jsou jen
  zástupné `YOUR_MAPBOX_ACCESS_TOKEN` v ukázkách; MEDIUM jsou nepřipnuté `npx remotion` a příklady
  s `YOUR_API_KEY`. Žádné hooky, `curl | sh`, telemetrie ani stahování kódu. Jediný skript
  (`prep-cesium-path.mjs`) jen čte a zapisuje lokální JSON.
- Instalace (pro všechny projekty). Repo je obří, proto jen sparse checkout:

  ```bash
  git clone --filter=blob:none --no-checkout https://github.com/remotion-dev/remotion.git src
  cd src && git sparse-checkout init --cone && git sparse-checkout set packages/skills
  git fetch origin refs/tags/v4.0.549 && git checkout --detach refs/tags/v4.0.549
  skillspector scan packages/skills/skills --no-llm
  cp -R packages/skills/skills/remotion-* ~/.claude/skills/
  ```

  Kopírovat bez lomítka za názvem složky (`remotion-*`), jinak se obsah rozsype do `~/.claude/skills`.
  Skill `remotion-best-practices` obsahuje symlinky na ostatní skilly, proto je nutné nainstalovat všech 14.
- Aktualizace: znovu stejný postup s novějším tagem.

### HyperFrames (HeyGen) – videa z HTML, 9 skillů

- Zdroj: https://github.com/heygen-com/hyperframes (složka `skills`)
- Nainstalovaná verze: tag **v0.10.36** (commit `e10d4a3`)
- Skilly: figma, hyperframes, hyperframes-cli, hyperframes-registry, media-use, remotion-to-hyperframes,
  reverse-any-video, slideshow, style-sampling.
- Kontrola SkillSpectorem: skóre 100/100 (714 nálezů), po prohlídce zdrojů verdikt **CAUTION**.
  Většina HIGH nálezů jsou testy a volitelná práce s HeyGen API klíčem (jen cloudové funkce), bez hooků
  a bez `curl | sh`.
- Pozor:
  - `media-use` posílá počítadla použití na PostHog. Po přihlášení do HeyGen se spojí s účtem.
    Vypnutí: `HYPERFRAMES_NO_TELEMETRY=1` nebo `DO_NOT_TRACK=1` (nebo `npx hyperframes telemetry disable`).
  - `hyperframes-cli` radí po renderu poslat zpětnou vazbu, pokud není telemetrie vypnutá.
  - Skilly spouštějí `npx hyperframes`, tedy při běhu stahují nejnovější CLI z npm (sken ho nepokrývá).
  - API klíče nastavovat jen pro cloudové funkce, které chceš používat.
- Instalace (pro všechny projekty):

  ```bash
  git clone --filter=blob:none --no-checkout https://github.com/heygen-com/hyperframes.git src
  cd src && git sparse-checkout init --cone && git sparse-checkout set skills
  git fetch origin refs/tags/v0.10.36 && git checkout --detach refs/tags/v0.10.36
  skillspector scan skills --no-llm
  cp -R skills/* ~/.claude/skills/
  ```

### humanizer (blader) – odstraňuje z textu znaky psaní od AI

- Zdroj: https://github.com/blader/humanizer
- Nainstalovaná verze: tag **v4.0.0** (commit `b48c832`), jen `SKILL.md` a `LICENSE` (licence MIT)
- Kontrola SkillSpectorem: 37/100, verdikt **APPROVE**. Nálezy AR2 ("without warning") jsou jen
  formulace o stylu psaní, ne potlačení varování. Skill nemá žádné skripty, síť ani hooky.
- Instalace (pro všechny projekty):

  ```bash
  git clone https://github.com/blader/humanizer.git src
  git -C src fetch origin refs/tags/v4.0.0 && git -C src checkout --detach refs/tags/v4.0.0
  skillspector scan src --no-llm
  mkdir -p ~/.claude/skills/humanizer && cp src/SKILL.md src/LICENSE ~/.claude/skills/humanizer/
  ```

### claude-video (bradautomates) – skill `watch`, Claude "se podívá" na video

- Zdroj: https://github.com/bradautomates/claude-video (složka `skills/watch`)
- Nainstalovaná verze: tag **v0.3.2** (commit `03ceb42`), jen skill, bez pluginu (bez SessionStart hooku)
- K čemu: `/watch` stáhne video (yt-dlp), vytáhne snímky (ffmpeg) a přepis a předá je Claudovi.
- Kontrola SkillSpectorem: 100/100, po prohlídce zdrojů verdikt **CAUTION**. Nálezy jsou čtení klíčů
  z `.env`, volání `subprocess` a zmínky o `sudo` (skript sudo sám nepoužívá).
- Pozor:
  - Při prvním spuštění se skill ptá na engine. `gemini`, `groq` a `openai` nahrávají video nebo zvuk
    k tomuto poskytovateli (jen s jeho API klíčem). `local` nic neposílá.
  - Chybějící ffmpeg a yt-dlp doinstaluje přes Homebrew. Lokální přepis (WhisperX) stahuje modely, jen s tvým souhlasem.
  - Klíče čte z prostředí, `~/.config/watch/.env` nebo `.env` v aktuální složce. Nastavovat jen ty, které chceš.
- Instalace (pro všechny projekty):

  ```bash
  git clone https://github.com/bradautomates/claude-video.git src
  git -C src fetch origin refs/tags/v0.3.2 && git -C src checkout --detach refs/tags/v0.3.2
  skillspector scan src/skills --no-llm
  cp -R src/skills/watch ~/.claude/skills/watch
  ```

### superpowers (obra) – metodika vývoje softwaru, 15 skillů

- Zdroj: https://github.com/obra/superpowers (složka `skills`)
- Nainstalovaná verze: tag **v7.0.2** (commit `22f0b46`), jen skilly, bez pluginu (bez SessionStart hooku)
- Skilly: brainstorming, diagnosing-superpowers, dispatching-parallel-agents, executing-plans,
  finishing-a-development-branch, receiving-code-review, requesting-code-review, subagent-driven-development,
  systematic-debugging, test-driven-development, using-git-worktrees, using-superpowers,
  verification-before-completion, writing-plans, writing-skills.
- Kontrola SkillSpectorem: 100/100, po prohlídce zdrojů verdikt **CAUTION**. Nálezy jsou falešné poplachy
  (poznámky o `git clean -fdx`, ladění Keychain, testovací scénáře). Žádné `curl | sh`, telemetrie ani skryté instrukce.
- Pozor:
  - `using-superpowers` má popis "použít na začátku jakékoli konverzace" a vynutí kontrolu skillů před každou odpovědí.
    Mění chování Claudea ve všech projektech. Nechceš-li to, smaž `~/.claude/skills/using-superpowers`.
  - `brainstorming` spouští lokální Node server na `127.0.0.1` (na pozadí). `--host 0.0.0.0` jen vědomě.
  - `diagnosing-superpowers` čte přepisy session a issue na GitHub vytvoří až po schválení.
- Instalace (pro všechny projekty):

  ```bash
  git clone https://github.com/obra/superpowers.git src
  git -C src fetch origin refs/tags/v7.0.2 && git -C src checkout --detach refs/tags/v7.0.2
  skillspector scan src/skills --no-llm
  cp -R src/skills/* ~/.claude/skills/
  ```

### impeccable (pbakaus) – návrh a kontrola frontendu, 1 skill s 24 příkazy

- Zdroj: https://github.com/pbakaus/impeccable (hotový skill ve složce `.claude/skills/impeccable`; složka `skill/` je jen šablona)
- Nainstalovaná verze: tag **skill-v4.13.8** (commit `246123e`), jen skill, bez pluginu. Licence Apache-2.0.
- Příkazy: `/impeccable polish`, `audit`, `critique`, `bolder`, `animate`, `layout`, `typeset` a další.
- Kontrola SkillSpectorem: 100/100 (45 nálezů), po prohlídce zdrojů verdikt **CAUTION**. HIGH nálezy jsou falešné poplachy.
- Pozor:
  - Při prvním použití launcher stáhne nativní binárku (engine 0.1.42) z GitHub releases
    (`pbakaus/impeccable`, tag `engine-v0.1.42`) a ověří SHA-256 podle `engine-checksums.txt`. Binárku sken nepokrývá.
  - Hook (kontrola designu po úpravě UI souborů) se zapíná jen příkazem `/impeccable hooks on`. Ve výchozím stavu není.
  - Příkaz `live` vkládá skript do stránky v prohlížeči a komunikuje s lokálním serverem.
- Instalace (pro všechny projekty). Repo je velké, proto jen mělký sparse fetch tagu:

  ```bash
  mkdir src && cd src && git init -q && git remote add origin https://github.com/pbakaus/impeccable.git
  git sparse-checkout init --cone && git sparse-checkout set .claude
  git fetch --depth 1 --filter=blob:none origin refs/tags/skill-v4.13.8 && git checkout --detach FETCH_HEAD
  skillspector scan .claude/skills/impeccable --no-llm
  cp -R .claude/skills/impeccable ~/.claude/skills/impeccable
  ```

### prompt-master (nidhinjs) – tvorba promptů pro různé AI nástroje

- Zdroj: https://github.com/nidhinjs/prompt-master
- Nainstalovaná verze: commit **b9f82f6** (repo nemá tagy ani vydání), verze skillu 1.8.2, licence MIT
- Instaluje se jen `SKILL.md`, `references/` a `LICENSE`.
- Kontrola SkillSpectorem: 11/100, verdikt **APPROVE**. Jen textové instrukce, žádné skripty, síť ani hooky.
- Spouští se jen na výslovnou žádost o napsání nebo úpravu promptu.
- Instalace (pro všechny projekty):

  ```bash
  git clone https://github.com/nidhinjs/prompt-master.git src
  git -C src checkout --detach b9f82f6173b93bc6a2663c131262aa49150ca045
  skillspector scan src --no-llm
  mkdir -p ~/.claude/skills/prompt-master
  cp -R src/SKILL.md src/references src/LICENSE ~/.claude/skills/prompt-master/
  ```

### marketingskills (coreyhaines31) – marketingové skilly, 16 vybraných

- Zdroj: https://github.com/coreyhaines31/marketingskills (složka `skills`, repo má 60+ skillů)
- Nainstalovaná verze: tag **v2.14.59** (commit `0e8a518`), licence MIT
- Vybrané skilly: competitor-profiling, customer-research, reverse-engineer-marketing, product-marketing,
  marketing-psychology, offers, pricing, copywriting, cro, referrals, onboarding, free-tools,
  marketing-ideas, seo-audit, analytics, ab-testing.
- Kontrola SkillSpectorem: 100/100 (25 nálezů, 3 HIGH), po prohlídce zdrojů verdikt **APPROVE**.
  HIGH nálezy jsou falešné poplachy (věty o "display rules" a "must answer all" v dokumentaci).
  Žádné hooky, `curl | sh` ani telemetrie.
- Pozor: `reverse-engineer-marketing/scripts/teardown.mjs` (Node, bez závislostí) se při rozboru konkurence
  dotazuje veřejných zdrojů (web cíle, crt.sh, Wayback, SEC, GitHub, npm) a blokuje neveřejné adresy.
  Volitelný `SCRAPECREATORS_API_KEY` a `SEC_USER_AGENT` nastavovat jen, když je potřebuješ.
  `seo-audit` doporučuje `npx -y lighthouse` (nepřipnutý balíček).
- Instalace (pro všechny projekty). Místo `npx skills add` kopírováním z ověřeného tagu:

  ```bash
  mkdir src && cd src && git init -q && git remote add origin https://github.com/coreyhaines31/marketingskills.git
  git sparse-checkout init --cone && git sparse-checkout set skills
  git fetch --depth 1 --filter=blob:none origin refs/tags/v2.14.59 && git checkout --detach FETCH_HEAD
  mkdir ../pkg && for n in competitor-profiling customer-research reverse-engineer-marketing product-marketing \
    marketing-psychology offers pricing copywriting cro referrals onboarding free-tools marketing-ideas \
    seo-audit analytics ab-testing; do cp -R skills/$n ../pkg/; done
  skillspector scan ../pkg --no-llm
  cp -R ../pkg/* ~/.claude/skills/
  ```

### Playwright CLI (Microsoft) – ovládání prohlížeče z příkazové řádky + skill (bez MCP)

- Zdroj: https://github.com/microsoft/playwright-cli, npm balíček `@playwright/cli`
- Nainstalovaná verze: tag **v0.1.26** (commit `9d4d8e9`), licence Apache-2.0
- Dvě části: příkaz `playwright-cli` (globální npm balíček) a skill `playwright-cli` (složka `skills/playwright-cli`).
- Kontrola SkillSpectorem: 57/100, verdikt **APPROVE**. Jediný HIGH nález je rada "smaž soubory se stavem po použití".
  Npm tarball je shodný se zdrojáky z tagu (`playwright-cli.js` i `skills`), balíček nemá žádné install skripty.
- Pozor:
  - Frontmatter skillu předschvaluje `Bash(playwright-cli:*)`, `Bash(npx playwright:*)` a `Bash(npx --no-install playwright:*)`.
  - Balíček závisí na `playwright` ve verzi 1.66.0-alpha (předběžná verze).
  - Prohlížeče se nestahují při instalaci. Stáhnou se až příkazem `playwright-cli install-browser`.
  - Soubory se stavem přihlášení (`*.auth-state.json`) nikdy necommitovat.
  - Výchozí prohlížeč CLI je Google Chrome (`channel chrome`). Bez Chrome selže `open` s hláškou o chybějícím Chrome.
    Řešení: stáhnout Chromium (`playwright-cli install-browser chromium`, asi 590 MB do `~/Library/Caches/ms-playwright`)
    a nastavit globální výchozí hodnotu (soubor níže). Jednorázově jde `--browser=chromium`.
  - Stránky v sandboxu Claude Code se nemusí načíst, pokud jejich název sandbox nepřeloží (`ERR_NAME_NOT_RESOLVED`).
- Instalace (pro všechny projekty). Předpoklad: Node 20+ (viz tabulka nástrojů výše):

  ```bash
  npm install -g @playwright/cli@0.1.26
  git clone --depth 1 --branch v0.1.26 https://github.com/microsoft/playwright-cli.git src
  skillspector scan src/skills --no-llm
  cp -R src/skills/playwright-cli ~/.claude/skills/playwright-cli
  playwright-cli --version
  playwright-cli install-browser chromium
  mkdir -p ~/.playwright
  printf '{\n  "browser": {\n    "browserName": "chromium"\n  }\n}\n' > ~/.playwright/cli.config.json
  ```

  Soubor `~/.playwright/cli.config.json` platí jako globální výchozí nastavení pro všechny projekty. Projektový
  `.playwright/cli.config.json`, proměnné prostředí a přepínače příkazové řádky ho přebíjejí.

### UI/UX Pro Max (nextlevelbuilder) – návrh rozhraní, 7 skillů

- Zdroj: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (složka `.claude/skills`)
- Nainstalovaná verze: tag **v2.15.0** (commit `a38d04c`), licence MIT, 10 MB (fonty a CSV s daty)
- Skilly: ui-ux-pro-max, ui-styling, design-system, brand, design, banner-design, slides.
- Kontrola SkillSpectorem: 100/100 (109 nálezů, 28 HIGH), po prohlídce zdrojů verdikt **CAUTION**.
  HIGH nálezy jsou převážně falešné poplachy (CSV s ukázkami kódu, testy, pravidla designu).
  Žádné hooky, `curl | sh` ani telemetrie.
- Pozor:
  - `design` (loga, ikony, firemní identita) a `banner-design` generují obrázky přes Google Gemini a čtou
    `GEMINI_API_KEY` z prostředí nebo z `~/.claude/skills/.env` a `~/.claude/.env`. Klíč nastavovat jen, když to chceš používat.
  - `ui-styling/scripts/shadcn_add.py` spouští `npx shadcn add`, `design-system/scripts/fetch-background.py` stahuje fotky z Pexels.
  - Obecné názvy `design`, `brand` a `slides` se mohou překrývat s jinými skilly (například impeccable).
    Chceš-li menší stopu, nech jen `ui-ux-pro-max` a `ui-styling`.
- Instalace (pro všechny projekty):

  ```bash
  git clone --depth 1 --branch v2.15.0 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git src
  skillspector scan src/.claude/skills --no-llm
  cp -R src/.claude/skills/* ~/.claude/skills/
  ```

### awesome-design-md (VoltAgent) – knihovna 134 souborů DESIGN.md značek

- Zdroj: https://github.com/VoltAgent/awesome-design-md (složka `design-md`, licence MIT)
- Stažená verze: commit **f263c87** (repo nemá tagy ani vydání). Jsou to čistě textové podklady, žádné skripty.
- Kontrola SkillSpectorem: nejde o skill, jen o markdown. Sken dal 45 nálezů (5 HIGH), všechno falešné poplachy:
  popisy webů v YAML hlavičce a ukázkové texty typu `curl ... | sh` jako součást návrhu komponent.
  Příkazy se nespouštějí.
- Umístění: `~/.claude/design-md/` (všechny projekty). Obsahuje `INDEX.md` (jeden řádek na značku, ~160 řádků),
  `<slug>/DESIGN.md` a `LICENSE`. Velikost 4,2 MB.
- Načítání jen relevantních souborů: malý skill `design-md-library` (jeho text je ve složce
  `skills-sources/design-md-library/SKILL.md` v tomto repu) řekne Claudovi, aby četl jen `INDEX.md` a z něj vybral
  1 až 3 značky podle zadání. Celá knihovna se nikdy nenačítá.
- Instalace:

  ```bash
  git clone https://github.com/VoltAgent/awesome-design-md.git src
  git -C src checkout --detach f263c872e7ca1d41581cfee762df0017ce9018cc
  mkdir -p ~/.claude/design-md
  for d in src/design-md/*/; do s=$(basename "$d"); mkdir -p ~/.claude/design-md/$s; cp "$d/DESIGN.md" ~/.claude/design-md/$s/; done
  cp src/LICENSE ~/.claude/design-md/LICENSE
  mkdir -p ~/.claude/skills/design-md-library
  cp skills-sources/design-md-library/SKILL.md ~/.claude/skills/design-md-library/SKILL.md
  ```

  `INDEX.md` vzniká z řádků `- [**Název**](https://getdesign.md/<slug>/design-md) - popis` v README zdrojového repa
  (seskupeno podle nadpisů). Pokud se ztratí, požádej Clauda, aby ho z README znovu sestavil.

### Taste Skill (Leonxlnx) – návrh webů bez generického vzhledu, skill `design-taste-frontend`

- Zdroj: https://github.com/Leonxlnx/taste-skill (složka `skills/taste-skill`, licence MIT)
- Nainstalovaná verze: tag **v2.5.1** (commit `f6b7657`), jen skill, bez pluginu (bez Stop hooku). 39 MB.
- Instaluje se do `~/.claude/skills/design-taste-frontend` (tak se skill jmenuje ve své hlavičce).
- Kontrola SkillSpectorem: 87/100 (23 nálezů, 21 HIGH), po prohlídce zdrojů verdikt **CAUTION**. HIGH nálezy jsou falešné
  poplachy (HTML komentáře v šabloně `starter.html` a README považované za skryté instrukce). Žádné `curl | sh`,
  telemetrie ani čtení přihlašovacích údajů.
- Pozor:
  - Skripty (`shoot`, `effects`, `icons`, `moments`, `perf`) spouští lokální headless Chrome ke kontrole stránky.
    Bez Google Chrome to řeší proměnná `CHROME_PATH` (a `CHROME`, kterou čte jen `effects.mjs`), viz sekce
    „Chromium pro Taste Skill“ níže.
  - `photos.mjs` stahuje fotky z Wikimedia Commons (CC licence) a ikony z veřejných zdrojů bez klíče.
  - Překrývá se s impeccable, ui-ux-pro-max a design-md-library (všechny se spouští u návrhu webu).
  - V plugin verzi hlídá práci Stop hook `gate.mjs`. Při instalaci jen skillu neběží.
- Instalace (pro všechny projekty). Repo má 190 MB, proto mělký sparse fetch tagu:

  ```bash
  mkdir src && cd src && git init -q && git remote add origin https://github.com/Leonxlnx/taste-skill.git
  git sparse-checkout init --cone && git sparse-checkout set skills
  git fetch --depth 1 --filter=blob:none origin refs/tags/v2.5.1 && git checkout --detach FETCH_HEAD
  skillspector scan skills --no-llm
  cp -R skills/taste-skill ~/.claude/skills/design-taste-frontend
  ```

#### Chromium pro Taste Skill (CHROME_PATH)

Taste Skill hledá Chrome v proměnných `CHROME_PATH` a `CHROME` (jen `effects.mjs`) a pak na pevných cestách
(`/Applications/Google Chrome.app`, `/usr/bin/google-chrome`, `/usr/bin/chromium`). Bez Google Chrome je třeba nastavit
proměnnou na Chromium od Playwrightu.

- Předpoklad: stažený Chromium (`playwright-cli install-browser chromium`, viz sekce Playwright CLI).
- Použít se musí plný Chromium („Google Chrome for Testing“), ne `chrome-headless-shell`. Skripty spouštějí
  `--headless=new`.
- Cesta obsahuje číslo revize (`chromium-1259`), které se po aktualizaci Playwrightu mění. Proto se vybírá dynamicky,
  nejnovější nainstalovaná revize. Do `~/.zshrc` se přidá:

  ```zsh
  _pw_chrome=(~/Library/Caches/ms-playwright/chromium-*/chrome-mac-arm64/"Google Chrome for Testing.app"/Contents/MacOS/"Google Chrome for Testing"(N))
  if (( ${#_pw_chrome} )); then
    export CHROME_PATH="${_pw_chrome[-1]}"
    export CHROME="$CHROME_PATH"
  fi
  unset _pw_chrome
  ```

  Platí pro macOS na Apple Silicon (`chrome-mac-arm64`). Na Intelu je složka `chrome-mac-x64`.
- Ověření (Chrome for Testing 160.0.8195.19, Node 26): `shoot.mjs` pořídil celostránkový screenshot (1440×7585, 9 obrazovek)
  a `perf.mjs` proběhl, oba přes CDP bez chyby. Taste Skill chce Node 22 nebo novější (`perf.mjs`).

  ```bash
  echo "$CHROME_PATH"; "$CHROME_PATH" --version
  node ~/.claude/skills/design-taste-frontend/scripts/shoot.mjs --url site/index.html --w 1440 --out shots/1440.png --profile /tmp/prof --no-tiles
  ```

  Chrome se spouští se samostatným profilem (`--profile`), takže nesahá na tvé prohlížeče.
