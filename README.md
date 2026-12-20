# dataviz

Statické stránky projektu **AI dětem**. Žádný build, žádné závislosti — každá stránka je jeden samostatný HTML soubor s vlastním CSS i daty. Publikuje se přes GitHub Pages.

## Publikování

- **Zdroj:** branch `main`, složka `/` (root)
- **Web:** https://aidetemcz.github.io/dataviz/

Cesta v repu odpovídá cestě v URL — `startup-lab-26/startup-lab.html` se servíruje jako `/dataviz/startup-lab-26/startup-lab.html`.

GitHub Pages nevypisuje obsah adresářů: složka bez `index.html` vrací 404, ne seznam souborů.

## Struktura

### `startup-lab-26/`

AI Olympiáda 2026, kategorie Startup Lab.

| Soubor | Obsah |
|---|---|
| `startup-lab.html` | Hlavní stránka — seznam všech přihlášených aplikací a přehled finalistů včetně prvních tří míst |
| `<hash>.html` | 51 stránek s výsledky pro jednotlivé školy: bodování projektů v 5 kategoriích a celkové skóre |
| `skoly_urls.csv` | Mapování škola → veřejná adresa její stránky s výsledky (49 záznamů) |

Název souboru školní stránky je prvních 12 znaků `sha256` z přesného jména školy (ověřeno na všech 49 záznamech v CSV). Adresa tedy **není tajná** — kdo zná přesný název školy, dopočítá si ji. Pokud mají výsledky zůstat neveřejné, je potřeba je chránit jinak než nezveřejněním odkazu.

### `pisa-2025/`

Výsledky **PISA 2025 pro Česko** v grafech — určeno k promítání na konferencích.

| Soubor | Obsah |
|---|---|
| `index.html` | Prezentace o 15 slidech: skóre 2025, trendy 2000–2025, slabí a špičkoví žáci, sociální nerovnosti, postoje k učení, AI ve škole, podpora od učitelů, šikana a zázemí, environmentální gramotnost a dva přehledy ČR vs. OECD |

Jeden soubor, žádný build, žádné závislosti kromě Google Fonts; logo je vložené jako data URI. Grafy jsou inline SVG vykreslené vanilla JS z objektu `DATA` na začátku skriptu — tam se mění čísla.

**Ovládání.** `→` / `←` / mezerník přepínají slidy, `Home` a `End` skáčou na začátek a konec, `V` přepne do režimu čtení (všechny slidy pod sebou, adresa `#vse`), `T` ukáže datové tabulky ke všem grafům, `F` zapne celou obrazovku. Totéž je v červené liště a v ovladači v pravém dolním rohu. Každý slide má vlastní adresu (`#vysledky`, `#trendy`, `#nerovnosti`, `#ai`, `#ucitele`, `#nad-oecd`, `#pod-oecd`, `#souhrn` …), takže se na něj dá odkázat; neznámá adresa spadne na první slide.

**Na promítání.** Grafy se po přepnutí slidu automaticky zmenší tak, aby se slide vešel na obrazovku bez rolování (testováno na 1920×1080); přepočet se opakuje při změně velikosti okna. Tisk do PDF dává jeden slide na stránku (na šířku). Na telefonu se graf posouvá do strany a pod ním se vždy ukazuje tabulka s daty.

**Data.** Všechna čísla jsou z country note OECD pro Česko — OECD (2026), *PISA 2025 Results (Volume I): Future-Ready Students*, [doi.org/10.1787/73451bc5-en](https://doi.org/10.1787/73451bc5-en), © OECD 2026, licence CC BY 4.0. Hodnoty z grafů country note (trendy, podíly úrovní, přehledový panel) byly odečteny z popisků v grafech, ostatní z textu. Stránka je adaptace: čísla jsou přeložena do češtiny a znovu vykreslena, atribuce a podmínky licence jsou na posledním slidu. Logo OECD se nepoužívá.

Paleta grafů je `#DC5B5B` (ČR), `#2E6DA4` (průměr OECD) a `#B0862F` (nejlepší země) — stejná trojice jako v `ai-akcelerator-krajska-uroven-akteri/` a prošla validátorem ze skillu `dataviz`.

### `vecerni-skola/`

Vstupní dotazník **Večerní AI školy pro ředitele a ředitelky** („Kde jste s AI dnes?“) v grafech — promítá se na začátku prvního setkání.

| Soubor | Obsah |
|---|---|
| `index.html` | Prezentace o 10 slidech: kdo jsou účastníci, jak často a jak jistě AI používají, nástroje, na co AI používají, pravidla a dokumenty, priority témat, roztříděné otevřené odpovědi, závěry pro program a slide o tom, jak prezentace vznikla |

Stejná kostra jako `pisa-2025/` (CSS, ovládání klávesami, adresy slidů, přepínač dat, režim čtení); data jsou v objektu `DATA` na začátku skriptu. **Zdrojové CSV sem necommitujeme** — obsahuje jména a školy. Stránka ukazuje jen souhrnné počty a anonymní, mírně zkrácené citace.

### `openslava/`

Prihlasovací formulár na **workshop Open Slava** („Kde ste s AI dnes?“) v grafoch — premieta sa na začiatku workshopu. Stránka je po slovensky.

| Soubor | Obsah |
|---|---|
| `index.html` | Prezentace o 7 slidech: sebehodnocení v 6 dovednostech (divergentní pruhy), anonymní matice 24 účastníků × 6 dovedností, co už s AI udělali, co jim nejvíc bere čas, závěry pro workshop a slide o tom, jak prezentace vznikla |

Stejná kostra jako `vecerni-skola/` (CSS, ovládání klávesami, adresy slidů, přepínač dat, režim čtení — tady `#vsetko`); data jsou v objektu `DATA` na začátku skriptu. **Zdrojovou tabulku sem necommitujeme** — obsahuje jména, e-maily a organizace. Stránka ukazuje jen souhrnné počty, anonymní matici sebehodnocení (seřazenou podle průměru, ne podle času odeslání) a anonymní, jazykově mírně upravené citace.

Divergentní škála `#2E6DA4 · #80A4CA · #CFD7DB · #E98585 · #B83A3A` prošla validátorem ze skillu `dataviz` (sousední páry ΔE ≥ 15 i pro barvoslepost); světlé odstíny mají v grafu vždy číslo a k dispozici je tabulka dat.

### `kam-se-obracet/`

Rozhodovací strom pro školy **„Kam se obracet a kdy“** — kam se obrátit, když žák budí obavy.

| Soubor | Obsah |
|---|---|
| `index.html` | Devět otázek seřazených od nejnaléhavějších situací; odpovídáním Ano/Ne se zvýrazní doporučený postup a u odpovědi Ano je vidět instituce a kontakt. Dole poznámka k oznamovací povinnosti (§ 31 školského zákona) |

Jeden soubor bez závislostí kromě Google Fonts; logo je vložené jako data URI. Vzhled AI dětem jako ostatní stránky (červený topbar a hero, Space Grotesk a Darker Grotesque), jen světlý motiv. Každá otázka je jedna karta: vlevo otázka, vpravo kontakt na podkladu v barvě naléhavosti — `--red` volejte hned, `--sky-dark` řešte bez odkladu, `--sky` podpora a konzultace.

### Samostatné stránky

Každá je jeden `index.html` ve vlastní složce, převzatý beze změn. Vlastní vzhled, ne sdílený design systém.

| Složka | Obsah |
|---|---|
| `model-3n/` | Model 3N (Need, Narrative, Network) — interaktivní trojúhelník tří složek radikalizace |
| `nasilna-kriminalita/` | Podíl násilné kriminality dětí a mladistvých 2015–2025 — spojnicový graf a tabulka podle věkových skupin |
| `rizikove-chovani/` | Podíl škol s výskytem rizikového chování 2020/21 a 2023/24 — činkový graf |
| `claude-projekty/` | Jak fungují Projekty v Claude — diagram vstupů, projektu a výstupů |
| `vecerni-skola-nno-zpetna-vazba/` | Zpětná vazba z Večerní AI školy pro NNO — hodnocení pěti modulů a výběr citací |
| `ai-akademie-nno/` | AI akademie pro NNO — výsledky průzkumu zájmu a sylabus (grafy přes Chart.js z CDN) |

### `lektori-sk/`

| Soubor | Obsah |
|---|---|
| `lektori.html` | Onboarding lektorů AI deťom SR — přehled nových lektorů, jejich zkušeností, silných stránek a oblastí, ve kterých je chceme podpořit |

### `ai-akcelerator-krajska-uroven-akteri/`

Podklady a interaktivní diagram k **aktérům AI akcelerátoru na krajské úrovni** (Karlovarský kraj, 2026–2028).

| Soubor | Obsah |
|---|---|
| `index.html` | Přesměrování na diagram, aby fungovala i adresa samotné složky — Pages nevypisuje adresáře |
| `kaskada-ai-akceleratoru.html` | Interaktivní diagram se dvěma pohledy — kaskáda dopadu a mapa aktérů |
| `zadost_4_1_spoluprace.md` | Odstavec 4.1 projektové žádosti — klíčoví hráči a hloubka spolupráce |
| `chybejici-data.md` | Co se k regionu nepodařilo dohledat a jak to získat — vyňato ze stránky, je to pracovní seznam, ne obsah pro čtenáře |
| `podpurne-sluzby-a-personal.md` | Rešerše k OSPOD, poradnám, ústavům a sociálním službám v kraji a k počtům podpůrného personálu škol |
| `revize-kraj-2026-09.xlsx` | Revize podkladu od analytiků Karlovarského kraje (9/2026) — opravená čísla, seznam sídel škol 2025/26, počty obyvatel a dětí |
| `ZADANI.md` | Zadání navazujících úkolů |
| `CLAUDE.md` | Trvalý kontext projektu |

Diagram je samostatný HTML dokument bez build kroku a bez závislostí kromě Google Fonts; logo je vložené jako data URI, takže soubor funguje i offline. Vzhled kopíruje aplikaci z větve `claude/prevod-katalogu-4c5gcn` v repozitáři `aidetemcz/podpurna-opatreni` — stejné CSS proměnné, rádiusy, fonty i rozvržení s levým panelem. Pouze světlý motiv.

**Každý pohled má vlastní adresu**, takže se na něj dá odkázat:

| Pohled | Adresa |
|---|---|
| Kaskáda dopadu | `…/ai-akcelerator-krajska-uroven-akteri/#kaskada` |
| Mapa aktérů | `…/#mapa-akteru` |
| Kraj v číslech | `…/#kraj-v-cislech` |
| Přehled ORP v kraji | `…/#prehled-orp` |

Položky přepínače jsou skutečné odkazy, takže se dají zkopírovat pravým tlačítkem a funguje na nich tlačítko zpět. Neznámá adresa spadne na kaskádu; `#admin` je vyhrazená editoru.

Ovládání: levý panel přepíná mezi čtyřmi pohledy — kaskáda dopadu, mapa aktérů, „Kraj v číslech“ a „Přehled ORP v kraji“ — a zobrazuje detail uzlu, na který se klikne. Pod kaskádou je blok s dopočtenými poměry, třetí pohled je datový list s tabulkami a grafy; v obou se místo zoomu normálně roluje. Grafy jsou inline SVG bez knihoven; jejich paleta prošla validátorem ze skillu `dataviz` (odstup barev pro barvosleposti i kontrast vůči podkladu).

**Režim úprav textů.** Adresa s `#admin` nebo Ctrl+Shift+E otevře editor. Po zadání hesla se u každého textu — v diagramech, v levém panelu i v datovém listu — objeví tužka; Enter uloží, Esc zruší. Úpravy se ukládají do `localStorage` daného prohlížeče, nikam se neodesílají a nikdo další je nevidí. Tlačítko **Export pro Claude** stáhne `upravy-textu.json` s klíčem, kontextem, původním i novým zněním — podle toho se úpravy zapracují do zdroje. **Heslo v souboru není ochrana:** stránka je veřejná a heslo je ve zdrojovém kódu čitelné. Je to zámek proti náhodnému otevření, nic víc. Další pohled stačí přidat jako položku do přepínače a odpovídající blok do plátna; čísla u položek generuje CSS counter. Plátno se přizpůsobí šířce okna, kolečkem se přibližuje, tažením posouvá. Jeho vzhled vychází ze stejných tokenů jako aplikace v repozitáři `aidetemcz/podpurna-opatreni`.

## Vizuální styl

Všechny stránky sdílejí stejný design systém, definovaný v každém souboru zvlášť jako CSS proměnné:

- **Paleta** — červená `--red: #DC5B5B` jako hlavní barva, modrošedá `--sky` pro sekundární prvky
- **Fonty** — Space Grotesk pro nadpisy, Darker Grotesque pro text (oba z Google Fonts)
- **Typografie** — škála `--fs-xs` až `--fs-xl`, základ 20 px, `--lh: 1`
- **Struktura** — červený topbar s logem, červený hero blok, obsah na bílém pozadí

Při přidávání nové stránky zkopíruj blok `:root` z `startup-lab-26/startup-lab.html` nebo `lektori-sk/lektori.html`, ať zůstane vzhled jednotný.

## Známý stav

**Repo je veřejné.** Všechno, co se sem commitne, je okamžitě veřejně dostupné a zůstává v historii i po smazání souboru. Zdrojová data s osobními údaji sem nepatří.

**V kořeni chybí `index.html`**, takže https://aidetemcz.github.io/dataviz/ vrací 404. Jednotlivé stránky ve složkách fungují normálně.

**Adresy v `skoly_urls.csv` neodpovídají struktuře repa.** Míří na `https://aidetem.cz/dataviz/startup-lab-vysledky/skoly/<hash>.html`, ale složka `skoly/` byla přejmenována na `startup-lab-26/`. Než se na ty odkazy někdo spolehne, je potřeba je přegenerovat podle cílového umístění webu — nebo na staré cestě nechat přesměrování, protože odkazy už byly rozeslány školám.

**Dvě školy nemají záznam v `skoly_urls.csv`**, přestože jejich stránka existuje:

- `01d2e3bedf7f.html` — Gymnázium, Nový Jičín, příspěvková organizace
- `b2f693318c18.html` — Základní škola a Mateřská škola Dr. Edvarda Beneše, Praha-Čakovice
