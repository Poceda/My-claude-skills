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
