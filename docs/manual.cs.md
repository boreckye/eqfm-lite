# EQ File Manager – návod

[English](manual.md)

EQ File Manager je dvoupanelový správce souborů pro Windows: dvě složky vedle sebe, všechno po ruce
z klávesnice, kopírování na pozadí, archivy, prohlížeč souborů, porovnání, hledání a hromadné přejmenování.

Program je jen jeden a je zdarma. Prvních 30 dní nabízí všechno z **PRO**, potom zůstane jako **LITE** – i pro firmy a na
libovolném počtu počítačů. Rozdíl popisuje část [Zkouška, LITE a PRO](#zkouška-lite-a-pro); co je jen v PRO, je v návodu označené.

- [Instalace a první spuštění](#instalace-a-první-spuštění)
- [Zkouška, LITE a PRO](#zkouška-lite-a-pro)
- [Okno a panely](#okno-a-panely)
- [Kopírování, přesun a mazání](#kopírování-přesun-a-mazání)
- [Prohlížeč (F3)](#prohlížeč-f3)
- [Markdown a dokumenty Word](#markdown-a-dokumenty-word)
- [Porovnání souborů](#porovnání-souborů)
- [Synchronizace složek](#synchronizace-složek)
- [Hledání](#hledání)
- [Archivy](#archivy)
- [Hromadné přejmenování](#hromadné-přejmenování)
- [Další příkazy](#další-příkazy)
- [Nastavení](#nastavení)
- [Pluginy](#pluginy)
- [Licence](#licence)
- [Aktualizace](#aktualizace)
- [Nápověda a O programu](#nápověda-a-o-programu)
- [Problémy a hlášení chyb](#problémy-a-hlášení-chyb)

---

## Instalace a první spuštění

1. Stáhněte `EQFileManager-<verze>.zip` ze [stránky Stáhnout](https://eqfm.flyasp.net/cs/download).
2. Rozbalte **celou složku** kamkoli (např. do `C:\Tools`) a spusťte `EQFileManager.exe`. Instalace ani práva
   správce nejsou potřeba.

Program zatím není digitálně podepsaný, takže Windows může ukázat „Systém Windows ochránil váš počítač“. Před
rozbalením otevřete **Vlastnosti** staženého zipu a zaškrtněte **Odblokovat**, nebo ve varování klikněte na
**Další informace** → **Přesto spustit**. Každé vydání uvádí kontrolní součet SHA-256 svého zipu; stažený
soubor ověříte v PowerShellu příkazem `Get-FileHash .\EQFileManager-<verze>.zip -Algorithm SHA256`.

Požadavky: Windows 10 (verze 1607 a novější) nebo Windows 11, 64bitové (na Windows 11 pro ARM běží přes emulaci x64;
Windows 7 a 8.1 nejsou podporované) a grafika s OpenGL 2.0 (běžné ovladače ho mají). Kde
chybí, třeba přes Vzdálenou plochu nebo ve virtuálním počítači, program se sám spustí v softwarovém vykreslování.

Při spuštění program ukáže úvodní obrazovku s edicí, verzí a zbývajícími dny zkoušky, s licencí i pro koho je licencovaný. **Enter** nebo **OK**
pokračuje.

![Úvodní obrazovka při prvním spuštění: PRO na zkoušku a kolik dní zbývá](screenshots/cs/splash.png)

Další verze už přijdou samy – viz [Aktualizace](#aktualizace). Kdo má starší EQ File Manager LITE, rozbalí novou verzi přes tu
starou; nastavení zůstane.

### Linux

Verze pro Linux je jen PRO: potřebuje **licenci PRO** a bez ní se neotevře (nemá zkoušku ani LITE). Licence je stejná jako pro
Windows.

```
tar xzf eqfm-pro-<verze>-linux-x86_64.tar.gz
cd eqfm-pro-<verze>-linux-x86_64
./install.sh
```

1. Stáhněte `eqfm-pro-<verze>-linux-x86_64.tar.gz` ze [stránky Stáhnout](https://eqfm.flyasp.net/cs/download#linux) a spusťte
   příkazy výše. Práva správce nejsou potřeba: program se nainstaluje do `~/.local/share/eqfm`, s odkazem v `~/.local/bin`
   a položkou v nabídce aplikací.
2. Spusťte **EQ File Manager** z nabídky aplikací, nebo příkazem `EQFileManager` v terminálu, a zadejte licenci. Nastavení
   i licence se ukládají do složky programu.

Požadavky: Linux x86_64 s glibc 2.28 nebo novější (vaši ukáže `ldd --version`; např. Ubuntu 20.04, Debian 10, Fedora 29,
RHEL 8 a novější), grafické prostředí a OpenGL 2.0. Hodí se `xclip` nebo `wl-clipboard` pro schránku, `zenity` nebo `kdialog`
pro výběr souborů a `curl` nebo `wget` pro aktualizace. Ve Fedoře: `sudo dnf install xclip wl-clipboard zenity`.

Chybí to, co stojí na Windows: schování do ikony u hodin, stav souborů v cloudu, EQ PDF, EQ QuickScan, EQ 1Cloud, EQ Záchranný
disk a pluginy pro USB disky. EQ Markdown Editor k dispozici je. Program odeberete smazáním `~/.local/share/eqfm` (je v ní
i nastavení a licence), `~/.local/bin/EQFileManager` a `~/.local/share/applications/eqfm.desktop`.

## Zkouška, LITE a PRO

Zkouška začne sama prvním spuštěním a trvá **30 dní**; nic se neregistruje ani neplatí. Kolik dní zbývá, ukazuje název okna,
úvodní obrazovka a O programu, a pět dní před koncem na to program jednou upozorní. Potom pokračuje jako **LITE**, zdarma
a bez časového omezení. **Nic se nesmaže:** co má jen PRO, se vypne a s licencí se vrátí.

| | LITE (zdarma) | PRO (zkouška, licence) |
|---|---|---|
| Použití | osobní i firemní, libovolný počet počítačů | podle licence |
| Zapnutých pluginů současně | nejvýš 3 | libovolně |
| Pluginy jen pro PRO | ne | ano (některé jen s licencí, ne ve zkoušce) |
| Vlastní oblíbená místa (Ctrl+H) | ne, jen složky Windows | ano, jedna složka i oba panely |
| Vlastní klávesové zkratky | ne | ano |
| Náhled v druhém panelu (Ctrl+Q) | ne | ano |
| Vlastní programy pro typy souborů (F3 a F4) | ne | ano |
| Diagramy Mermaid v náhledu Markdownu | ne, jen jejich text | ano |
| Schování do ikony u hodin (Windows) | ne | ano |
| Úvodní obrazovka | při každém spuštění | jde vypnout |
| Nové verze a pluginy ke stažení v programu | ano | ano |

Všechno ostatní – panely, kopírování, prohlížeč, archivy, porovnání, synchronizace, hledání, hromadné přejmenování, motivy – je
stejné. Licenci PRO zadáte v O programu (viz [Licence](#licence)); o licenci napište autorovi přes
[Issues](https://github.com/boreckye/eqfm-pro-updates/issues).

## Okno a panely

![EQ File Manager – vlevo projekt webu se dvěma označenými soubory, vpravo dokumenty](screenshots/cs/main.png)

Okno má dva panely a mezi nimi lištu s ikonami. **Aktivní panel** má nahoře barevnou linku a zvýrazněný adresní
řádek (na obrázku levý), seznam druhého je mírně ztlumený; **Tab** mezi nimi přepne. Zvýrazněný řádek je **kurzor**. **Označené** položky
(tady `index.html` a `README.md`) mají zelené podbarvení a proužek vlevo. Pod každým panelem je počet položek, počet
a velikost označených a volné místo na disku. Většina příkazů pracuje s označenými
položkami, a když není nic označené, s položkou pod kurzorem.

| Klávesa | Akce |
|---------|------|
| ↑ ↓ PgUp PgDn Home End | pohyb kurzoru |
| Enter / dvojklik | otevřít složku nebo archiv; soubor otevře jeho program ve Windows |
| Backspace | o úroveň výš |
| Tab | přepnout panely |
| Insert, mezerník | označit / odznačit položku a posunout se dolů |
| Ctrl+klik, Shift+klik | označit myší; Shift = vše od kurzoru po položku |
| Ctrl+A | označit vše |
| F2, Shift+F6 | přejmenovat přímo v panelu (Enter uloží, Esc zruší) |
| F3 | zobrazit soubor |
| F4 / Shift+F4 | upravit soubor / vytvořit nový soubor |
| F5 / F6 | kopírovat / přesunout do druhého panelu |
| Alt+F5 | zabalit do archivu |
| F7 | nová složka |
| F8, Delete | smazat do koše (Shift+F8, Shift+Delete = trvale) |
| Ctrl+C / Ctrl+X / Ctrl+V | kopírovat / vyjmout / vložit soubory přes schránku (funguje i s Průzkumníkem, i z otevřeného ZIP) |
| Ctrl+F / Alt+F7 | hledat / definice hledání |
| Ctrl+M | hromadné přejmenování |
| Ctrl+H | oblíbená místa |
| Ctrl+F3 / F4 / F5 / F6 | řadit podle názvu / přípony / data / velikosti (znovu = obráceně) |
| Ctrl+R | obnovit panely |
| Ctrl+F2 / Ctrl+Shift+F1 | zobrazit panel jako seznam / miniatury |
| Ctrl+Q | náhled v druhém panelu (jen PRO) |
| Shift+F2 | porovnat složky: označí, co ve druhém panelu chybí nebo je starší |
| Ctrl+Shift+F2 | synchronizovat složky |
| Ctrl+, | nastavení |
| F1 | nápověda a O programu |

- **Adresní řádek**: každá část cesty je odkaz. Kliknutím do jeho prázdné části napíšete cestu (Enter = přejít,
  Esc = zpět). Ctrl+V s myší nad adresou přejde na cestu ze schránky; cesta k souboru otevře jeho složku
  s kurzorem na souboru.
- **Tlačítka disků** nad adresou přepnou panel na jiný disk.
- **Oblíbená místa** (tlačítko ★ před disky levého panelu, nebo **Ctrl+H**): Dokumenty, Stažené soubory, Obrázky,
  Hudba a Videa otevřou složku v aktivním panelu; **Koš** se otevře v Průzkumníku (tam jde obnovit nebo vysypat).
  **Vložit vlastní…** (jen v PRO) přidá místo: **Jedna složka** (otevře se v aktivním panelu) nebo **Oba panely** (název
  a složky levého a pravého panelu; jeho výběrem se přepnou oba). Složky jsou předvyplněné těmi, které jsou
  otevřené, a jde je přepsat. Uložená místa jde zase odebrat (Odebrat ▸). V LITE zůstanou v nabídce šedě.

  ![Oblíbená místa: složky Windows, Koš a vlastní místo pro oba panely](screenshots/cs/places.png)

  ![Vložit vlastní…: jedna složka, nebo oba panely](screenshots/cs/place-add.png)
- **Sloupce**: klik na záhlaví sloupce řadí, tažením okraje se mění šířka.
- **Lišta mezi panely**: tažením se mění šířka panelů (dvojklik = půl na půl). Její ikony shora:
  druhý panel do stejné složky, kopírovat (F5), přesunout (F6), zabalit (Alt+F5), nová složka (F7),
  smazat (F8).
- **Pravé tlačítko myši** otevře kontextové menu Windows (Otevřít v programu, Odeslat, Vlastnosti, příkazy jiných
  programů) a nahoře vlastní příkazy EQ File Manageru. Shift + pravé tlačítko ukáže rozšířené příkazy Windows.
- **Táhni a pusť**: přetáhněte položky do druhého panelu nebo na složku – bez klávesy se kopírují, se Shift
  přesouvají. Na panel jde pustit i soubory z Průzkumníka a jiných programů – také přímo z archivu ZIP otevřeného v Průzkumníku. Vždy nejdřív potvrzujete. A naopak: soubory táhnuté z panelu ven z okna jde pustit do Průzkumníka, na plochu nebo do e-mailu v Outlooku (jako přílohu); se Shiftem je cílový program přesune.
- **Soubory v cloudu** (OneDrive a další cloudy přes Windows): modrý mráček na konci názvu = jen v cloudu, zelená
  fajfka = stažený, plné zelené kolečko = vždy ponechat na tomto zařízení. Složky ukazují svůj stav stejně jako
  v Průzkumníku.
- **Archivy** (ZIP, 7z a další, které umí otevřít nainstalovaný plugin) mají v panelech vlastní barvu (na obrázku
  `Zprávy-2026.zip`); barvu a písmo jde změnit v Nastavení → Vzhled → Archivy v panelech.
- **Automatické obnovení**: panel se obnoví sám, když se soubory v jeho složce změní, a zachová kurzor
  i označení.

### Zobrazení panelu (menu Zobrazit)

Každý panel může ukazovat obsah jinak a pamatuje si to i po dalším spuštění:

- **Seznam** (Ctrl+F2) – řádky se sloupci Název, Velikost, Změněno a Atributy.
- **Miniatury** (Ctrl+Shift+F1) – mřížka s náhledy obrázků, videí a dokumentů tak, jak je ukazují Windows;
  ostatní soubory a složky mají ikonu. Šipky se pohybují po mřížce, označování, přejmenování (F2) i táhni a pusť
  fungují jako v seznamu.

  ![Pravý panel se složkou Fotky v zobrazení Miniatury](screenshots/cs/thumbs.png)
- **Náhled v druhém panelu** (Ctrl+Q) – druhý panel místo složky ukazuje položku pod kurzorem aktivního panelu
  a při pohybu kurzoru se mění: obrázek, text nebo hex jako v prohlížeči (F3), dokument Markdown nebo Word
  vykreslený pluginem, u složky počet položek. Po uložení souboru jiným programem se náhled sám obnoví. Když má
  soubor plugin pro úpravy (např. EQ Markdown Editor), je nahoře tlačítko **Upravit v …  F4**. Esc nebo znovu
  Ctrl+Q náhled zavře. Jen v PRO.

  ![Náhled v druhém panelu: README.md s diagramem vykreslený vpravo](screenshots/cs/quickview.png)

### Barvy a výška řádků

**Nastavení → Vzhled** nabízí motivy Tmavý, Světlý, Podle Windows, **Modrý** (světlý s modrou lištou), **Grafit** (neutrální tmavý),
**Teplý** (krémový světlý) a **Vysoký kontrast**. **Výška řádků v panelech** může být kompaktní, střední nebo vzdušná.

![Nastavení → Vzhled: barevné motivy a výška řádků](screenshots/cs/settings-themes.png)

![Stejné okno ve světlém motivu](screenshots/cs/main-light.png)

![Stejné okno v modrém motivu se vzdušnými řádky](screenshots/cs/main-blue.png)

## Kopírování, přesun a mazání

**F5** kopíruje a **F6** přesouvá označené položky (nebo tu pod kurzorem) do složky druhého panelu. Program se
nejdřív zeptá kam – složka druhého panelu je předvyplněná a jde ji změnit:

![F5 se dvěma označenými soubory: otázka, kam je kopírovat](screenshots/cs/copy.png)

- Kopírování, přesun a mazání běží **na pozadí**: můžete dál pracovat a spouštět další operace. Seznam běžících
  operací je nad stavovým řádkem; Nastavení → Operace na pozadí určuje, kolik jich běží současně (další čekají
  ve frontě).
- Když soubor stejného jména už existuje, program se zeptá: přepsat, přeskočit, nebo uložit pod jiným názvem.
  Nikdy nepřepisuje bez zeptání.
- **F8** (nebo Delete) přesune položky do koše, **Shift+F8** (Shift+Delete) je smaže trvale – vždy po otázce.
- **F7** vytvoří složku, **Shift+F4** nový soubor.
- **F2** (nebo Shift+F6, nebo další kliknutí na jméno položky, na které už je kurzor) přejmenuje položku přímo
  v panelu: označené je jméno bez přípony, **Enter** nebo kliknutí jinam nové jméno uloží, **Esc** ho nechá.

## Prohlížeč (F3)

F3 ukáže soubor pod kurzorem ve vlastním okně: text se zvýrazněním syntaxe (HTML, JSON, XML, INI, logy, Markdown,
běžné programovací jazyky) nebo hex u binárních souborů. Soubor se čte jen tam, kam se díváte, takže se hned
otevřou i soubory o velikosti několika GB.

![Prohlížeč s index.html: čísla řádků a zvýraznění syntaxe](screenshots/cs/viewer.png)

Lišta přepíná **Text** / **Hex**, **Zalamovat** a kódování (výchozí Automaticky). Klávesy: **1** text, **3** hex,
**W** zalamovat řádky, **Ctrl+F** / **F3** hledat, **Ctrl+C** kopírovat vybraný text, **F5** znovu načíst,
**Esc** zavřít. Stavový řádek ukazuje kódování, konce řádků, počet řádků a velikost.

**Obrázky** (JPG, PNG, GIF, BMP, WebP, ICO; ve Windows i HEIC, AVIF a TIFF, pokud je systém umí) se otevřou v okně obrázku,
přizpůsobené jeho velikosti. Kolečko nebo **+** a **-** zvětšuje a zmenšuje, tažením se obrázek posouvá, **F** nebo dvojklik přepíná
mezi přizpůsobením a 100 %. **←** a **→** ukáže předchozí a další obrázek ve složce, **3** obsah souboru jako hex. U animace je
vidět jen první snímek.

![Okno obrázku: fotka přizpůsobená oknu, dole rozměry, zvětšení a pořadí ve složce](screenshots/cs/picture.png)

Čím se který typ souboru otevře, jde v PRO změnit v [Nastavení → Typy souborů](#typy-souborů).

## Markdown a dokumenty Word

S pluginy **EQ Markdown** a **EQ Docx** (oba jsou součástí programu) ukáže F3 dokumenty naformátované.

**Markdown** (`.md`): nadpisy, seznamy, tabulky, odkazy, kód a v PRO **diagramy Mermaid** (vývojový diagram, sekvenční,
tříd, stavový, koláčový, Ganttův…), nakreslené bez webového prohlížeče; v LITE je místo diagramu jeho text. Odkaz na jiný soubor `.md` se otevře ve
stejném okně (Backspace = zpět).

![Náhled README.md s diagramem Mermaid a tabulkou](screenshots/cs/markdown.png)

Klávesy: **1** náhled, **2** zdroj, **F5** znovu načíst, **Backspace** zpět, **Esc** zavřít.

**Word** (`.docx`): nadpisy, odstavce, tučné písmo a kurzíva, seznamy, tabulky, odkazy, obrázky, textová pole
a poznámky pod čarou – bez Microsoft Office. Přesné rozvržení stránky (sloupce, záhlaví a zápatí, obtékání
obrázků) se nezachová. Starší formát `.doc` (Word 97–2003) podporovaný není.

![Dokument Word: nadpisy, odrážky, tabulka a kurzíva](screenshots/cs/docx.png)

Klávesy: **F5** znovu načíst, **Esc** zavřít.

## Porovnání souborů

Dejte kurzor na soubor v každém panelu (nebo označte dva soubory v jednom panelu) a zvolte
**Vybrat → Porovnat soubory**. Soubory se ukážou vedle sebe: změněné řádky jsou
zvýrazněné, a v nich i změněné znaky.

![Porovnání site.json se starší kopií: dvě změny, zvýrazněné změněné znaky](screenshots/cs/compare.png)

- **Předchozí** / **Další** (F7 / F8) skáčou mezi změnami; stavový řádek ukazuje, na které jste.
- Mapa vpravo ukazuje všechny změny – kliknutím na ni tam přejdete.
- Mezery, velikost písmen a konce řádků jde ignorovat (volby nahoře). **F5** načte znovu, **Esc** zavře.
- Externí program pro porovnání (např. WinMerge) jde nastavit v Nastavení → Porovnání.

## Synchronizace složek

Příkaz **Vybrat → Synchronizovat složky…** (**Ctrl+Shift+F2**) porovná složku levého a pravého panelu včetně podsložek
a pomůže srovnat jejich obsah. Okno je samostatné a program mezitím jde dál používat.

![Synchronizace složek web a web-zaloha: sedm souborů se zkopíruje doprava](screenshots/cs/sync.png)

- Každý řádek ukazuje soubor nebo složku na obou stranách a **šipku** se směrem kopírování. Program ji navrhne sám
  (novější přepíše starší, co chybí, se doplní); **kliknutím na šipku** ji změníte (doprava, doleva, nic).
- Tlačítka nad seznamem (**Jen vlevo**, **Jen vpravo**, **Vlevo novější**, **Vpravo novější**, **Liší se**, **Shodné**)
  s počty řádků skryjí a ukážou jednotlivé skupiny. Shodné soubory jsou skryté.
- **Režim** určuje, co se navrhne: *Podle data* nic nemaže, *Zrcadlit →* udělá z pravé složky přesnou kopii levé
  (co je navíc vpravo, půjde do koše) a *Zrcadlit ←* naopak.
- **Porovnat obsah** čte soubory a nespoléhá na datum a velikost; soubory se stejným obsahem pak počítají jako shodné.
- **Vynechat** přeskočí soubory a složky podle masek oddělených středníkem, třeba `*.tmp;node_modules`.
- **Profily** uloží celé nastavení pod názvem: obě složky, režim, porovnání obsahu a masky (Profily → Uložit jako profil…).
  Z nabídky Profily se pak profil vybere a okno se přepne a porovná; hodí se pro složky, které synchronizujete
  opakovaně (záloha, web), a nemusíte kvůli tomu otevírat složky v panelech. Koš u profilu ho smaže. Když složka
  profilu už není, okno to napíše a nic nepřepne.
- Dvojklik na řádek se dvěma soubory (nebo pravé tlačítko → Porovnat soubory) otevře jejich porovnání. **F5** složky
  porovná znovu, **Esc** okno zavře.
- Tlačítko **Synchronizovat** provede navržené kroky jako běžnou operaci na pozadí. Soubory, které už na druhé straně jsou, se přepíšou. Co se maže, jde **jen do koše** a vždy po potvrzení
  s počtem položek. Odkazy (junctiony, symlinky) se nesledují. Po skončení se složky porovnají znovu.

Okno si pamatuje režim, volbu porovnání obsahu a masky i pro příště. Složky v archivu, ve výsledcích hledání ani složky
uvnitř sebe navzájem synchronizovat nejdou.

## Hledání

Napište do pole hledání v horní liště (**Ctrl+F**): část názvu (`faktura`) nebo masky (`*.txt;*.md`) a stiskněte
Enter. Hledá se ve složce aktivního panelu včetně podsložek; výsledky se ukážou přímo v panelu s relativní cestou
a řádek nad nimi říká, co se našlo a kolik složek se prohledalo.

![Hledání „faktura“ v Dokumentech: dvanáct souborů v panelu](screenshots/cs/search.png)

- Enter na výsledku přejde do jeho složky s kurzorem na souboru.
- S výsledky se pracuje jako se soubory ve složce: F3, F5, F6, F8, kontextové menu…
- Esc hledání zastaví; další Esc (nebo Backspace, nebo × vpravo) se vrátí do složky.

**Alt+F7** (nebo tlačítko na pravém konci pole hledání) otevře **definici hledání**:

![Definice hledání: umístění, obsah souborů, velikost, datum změny, typ a atributy](screenshots/cs/search-definition.png)

- **Umístění**: i podsložky, jak hluboko, masky, které vynechat (např. `*.tmp;~*`).
- **Obsah souborů**: text uvnitř souborů (UTF-8, Unicode i ANSI), rozlišovat velikost písmen, nebo soubory, které
  text *neobsahují*.
- **Velikost**: od – do, nebo rychlá volba (< 100 kB, > 1 MB, > 100 MB, > 1 GB).
- **Datum změny**: kdykoli, nedávno (posledních několik dní, týden, měsíc, rok), nebo od – do.
- **Typ a atributy**: soubory i složky, jen soubory nebo jen složky; i skryté a systémové položky; jen pouze pro
  čtení.
- **Výchozí** zruší všechna upřesnění; řádek dole ukazuje, kolik jich je nastavených.

## Archivy

Archivy ZIP a 7z se otevírají jako složky (**Enter**) – archiv je pak částí cesty v adresním řádku. Uvnitř můžete
soubory prohlížet (F3), rozbalit do druhého panelu (F5), přidávat (F5 / F6 do otevřeného archivu) a mazat (F8).

![Uvnitř archivu Zprávy-2026.zip](screenshots/cs/archive.png)

**Alt+F5** zabalí označené položky do nového archivu ve druhém panelu: vyberete ZIP nebo 7z, jestli zachovat
složky (cesty) a jestli soubory do archivu přesunout (originály pak jdou do koše). Když archiv už existuje,
program nabídne do něj přidat.

![Okno Zabalit: volby komprese a šifrování](screenshots/cs/pack.png)

Okno Zabalit nabízí i **volby komprese** zvoleného formátu (u 7z metoda, úroveň, solid archiv, vlákna, filtr pro
programy; u ZIP metoda a úroveň) – platí jen pro tento archiv. Výchozí hodnoty se nastavují v **Nastavení → Pluginy →
Volby…** (u EQ Archivu).

![Nastavení → Pluginy → Volby: výchozí komprese ZIP a 7z](screenshots/cs/settings-plugin-options.png)

**Šifrování:** zaškrtněte **Zašifrovat (AES-256)** a zadejte heslo dvakrát; u 7z se šifrují i názvy souborů (jde vypnout
v Nastavení → Pluginy → Volby). Šifrovaný archiv se po **Enter** zeptá na heslo, pak jde otevřít, rozbalit i otestovat.
Heslo si program pamatuje jen v paměti do konce běhu, nikam ho neukládá – bez něj se archiv obnovit nedá.
Přidání souboru do šifrovaného archivu šifrování zachová.

**Alt+F9** (Příkazy → Rozbalit…) rozbalí celý archiv pod kurzorem do druhého panelu, **Rozbalit do podsložky**
do složky pojmenované podle archivu. **Alt+Shift+F9** archiv otestuje a ukáže případné vadné položky.

Před úpravou archivu program vedle něj vytvoří zálohu a po úspěchu ji smaže; když se úprava nepovede, archiv se
obnoví (Nastavení → Pluginy → Před úpravou archivu vytvořit zálohu).

## Hromadné přejmenování

Označte soubory a stiskněte **Ctrl+M** (nebo Soubory → Hromadné přejmenování…). Nový název se skládá z **masky**;
náhled dole ukazuje u každé položky původní a nový název.

![Hromadné přejmenování devíti fotek maskou Dovolená-[C]: Dovolená-1.jpg, Dovolená-2.jpg…](screenshots/cs/rename.png)

- **Maska názvu**: `[N]` název bez přípony, `[E]` přípona, `[C]` počítadlo, `[P]` složka, ve které položka je,
  `[Y] [M] [D]` datum změny, `[h] [m] [s]` čas změny, `[N3]` 3. znak, `[N2-5]` znaky 2 až 5, `[N4-]` od 4. znaku.
  Tlačítka pod maskou je vloží.
- **Najít a nahradit** v názvech (volitelně s rozlišením velikosti písmen).
- **Velikost písmen**: neměnit, malá, VELKÁ, První velké, Každé Slovo.
- **Počítadlo [C]**: od, krok a počet číslic (např. 3 číslice = 001, 002…).

Přejmenovat jde, jen když není žádný konflikt (neplatný název, dvě položky se stejným názvem, název, který už
existuje) – konflikty jsou červeně. Nic se nikdy nepřepíše a **Soubory → Vrátit hromadné přejmenování** vrátí
poslední dávku.

## Další příkazy

- **Soubory → Změnit atributy…**: Jen pro čtení, Skrytý, Systémový, Připraven k archivaci a datum a čas změny
  označených položek, volitelně i s obsahem složek.
- **Příkazy → Příkazový řádek / Terminál Windows**: konzole ve složce aktivního panelu, i jako správce.
- V nabídce **Příkazy** je dále hledání, zabalení a rozbalení, nová složka, obnovení panelů, nastavení –
  a příkazy pluginů.
- **Stejná složka ve druhém panelu**: ikona se dvěma složkami nahoře na liště mezi panely.
- **F4** otevře soubor v editoru – v Poznámkovém bloku, nebo ve vlastním programu z Nastavení → Editor.
- Spuštění `EQFileManager.exe A B` otevře složku A v levém panelu a B v pravém.

## Nastavení

Ozubené kolečko vpravo dole (nebo **Ctrl+,**) otevře Nastavení. Stránky jsou vlevo; okno jde zvětšit a zmenšit
tažením za pravý dolní roh.

- **Zobrazení panelů**: pamatovat si složky panelů, zobrazit skryté a systémové soubory, přípona ve vlastním
  sloupci, sloupec s atributy.
- **Vzhled**: barevný motiv, výška řádků; barva a písmo archivů v panelech (normální, tučné, kurzíva),
  nebo zvýraznění archivů vypnout. **Schovat do ikony u hodin** (jen PRO, viz níže).
- **Operace na pozadí**: kolik jich běží současně, ponechat dokončené v seznamu.
- **Jazyk**: čeština, angličtina, slovenština, němčina – nebo vlastní překlad (soubor ve složce Languages).
- **Klávesy**: vlastní klávesové zkratky (jen PRO, viz níže).
- **Pluginy**: viz [Pluginy](#pluginy).
- **Aktualizace**: viz [Aktualizace](#aktualizace).
- **Porovnání**: vestavěné porovnání nebo externí program.
- **Editor**: program pro F4.
- **Typy souborů**: čím se podle přípony otevře F3 a F4 (jen PRO, viz níže).
- **Soubor nastavení**: kde se nastavení ukládá.

![Nastavení → Vzhled: úvodní obrazovka, schování do ikony u hodin, klávesy pro otevření a jen jedna instance](screenshots/cs/settings-look.png)

**Schovat do ikony u hodin** (jen PRO ve Windows, na začátku vypnuté): křížek, Alt+F4 i minimalizace okno jen schovají a
program zůstane jako ikona vedle hodin. Kopírování a další operace běží dál. Okno vrátí klik na ikonu, nebo
kombinace kláves držených najednou (na začátku **Ctrl+Alt+Q**), která funguje i z jiných programů. Změníte ji tlačítkem
**Změnit…**: stiskněte všechny klávesy najednou a pusťte je. Potřebuje 3 až 5 kláves a mezi nimi Ctrl nebo Alt. Pravý Alt
(AltGr) spolu s Ctrl se nepočítá, píšou se jím znaky. Když je
v popředí program spuštěný jako správce, kombinace nefunguje a okno vrátí jen klik na ikonu. Program
doopravdy ukončí Soubory → Ukončit, nebo „Ukončit“ po kliknutí na ikonu pravým tlačítkem.

**Jen jedna instance programu** (Windows, na začátku vypnuté): když už program běží, další spuštění jen ukáže jeho okno, i když
je schované u hodin. Složky zadané při spuštění (`EQFileManager.exe A B`) se otevřou v něm. Spuštění jako správce se počítá zvlášť.

**Úvodní obrazovka při spuštění** jde vypnout jen v PRO: program se pak otevře rovnou.

Nastavení se ukládá do `eqfm.ini` vedle `EQFileManager.exe`, takže program je přenosný (třeba na USB disku).
Když do té složky nejde zapisovat (například v Program Files), uloží se do `%AppData%\EQFileManager`.
Nastavení → Soubor nastavení ho přesune do vašeho AppData nebo do složky podle vás.

### Vlastní klávesové zkratky

**Nastavení → Klávesy** ukazuje zkratky všech příkazů programu i pluginů. **+** přidá příkazu další zkratku (pak ji stiskněte),
kliknutí na zkratku ji odebere a **↺** vrátí výchozí. Když zkratku už má jiný příkaz, program to řekne. Klávesy pro pohyb
a označování v panelu změnit nejdou. Jen v PRO; v LITE platí výchozí zkratky.

![Nastavení → Klávesy: příkazy a jejich zkratky](screenshots/cs/settings-keys.png)

### Typy souborů

**Nastavení → Typy souborů** určuje, čím se podle přípony otevře soubor při F3 (zobrazit) a F4 (upravit). **Přidat typ souborů**
přidá pravidlo; do něj napište přípony (například `jpg, png`) a pro každou klávesu vyberte:

- **Automaticky**: plugin pro tu příponu, jinak vestavěný prohlížeč nebo editor z Nastavení → Editor.
- **Vestavěný prohlížeč** (F3) nebo **Program z Nastavení → Editor** (F4): plugin se vynechá.
- Některý z nainstalovaných **pluginů**.
- **Výchozí program systému**: stejný jako po stisku Enter.
- **Vlastní program**: cesta k programu a případně argumenty, `{1}` je soubor.

Je-li přípona ve více pravidlech, platí první. Jen v PRO; v LITE uložená pravidla zůstanou, ale nepoužijí se.

![Nastavení → Typy souborů: pravidla pro obrázky a pro textové soubory](screenshots/cs/settings-types.png)

## Pluginy

Pluginy přidávají programu schopnosti: otevírání archivů, zobrazení dokumentů, další příkazy. Každý plugin běží ve
vlastním procesu, takže chyba v pluginu správce souborů neshodí.

![Nastavení → Pluginy: přibalené pluginy s popisem a verzí](screenshots/cs/settings-plugins.png)

**Nastavení → Pluginy** ukazuje každý plugin s popisem, verzí a souborem. Plugin jde **vypnout** (zůstane
nainstalovaný, ale nepoužívá se – platí po OK nebo Použít) nebo **odinstalovat** (jeho soubory jdou do koše).
**Instalovat plugin…** vezme balíček pluginu (`.zip`) nebo soubor pluginu (`.wcx64`, `.wcx`, `.dll`,
`pluginst.inf`) – funguje hned. Instalace zipu pluginu, který už je nainstalovaný, ho **aktualizuje**. Fungují
i 64bitové pluginy archivů pro Total Commander (`.wcx64`). Vlastní pluginy programu mají příponu `.eqpa` (archivy);
EQ Archiv ji má od verze pluginu 1.1 a jeho balíček obsahuje pro starší programy i soubor `.wcx64` – **od verze
programu 1.50 už jen `.eqpa`** (programy starší než 1.20 pak novější EQ Archiv nepoužijí).

Součástí programu jsou tři pluginy:

| Plugin | Co dělá |
|--------|---------|
| **EQ Archiv** | ZIP a 7z: otevřít, rozbalit, zabalit (volby komprese, šifrování AES-256), přidat, smazat, otestovat. |
| **EQ Markdown** | Náhled souborů `.md`, v PRO i s diagramy Mermaid. |
| **EQ Docx** | Náhled dokumentů Word (`.docx`) bez Microsoft Office. |

Další pluginy se stahují zvlášť:

| Plugin | Co dělá |
|--------|---------|
| **EQ QuickScan** | Naskenuje dokument skenerem připojeným k Windows a uloží ho jako PDF do složky panelu (tlačítko skeneru na pravém konci lišty nad každým panelem). |
| **EQ 1Cloud** | Cloudové složky, které Windows synchronizují (OneDrive, Dropbox, iCloud…): vždy ponechat v zařízení, uvolnit místo, stáhnout – pro označené soubory a složky. |
| **EQ Rescue Disk** | Vytvoří záchranný USB disk tohoto počítače s prostředím pro obnovení Windows – spustí se z něj Oprava při spuštění, Obnovení systému nebo příkazový řádek, i když Windows nenastartují. |
| **EQ Markdown Editor** | Psaní Markdownu s živým náhledem; F3 na souboru `.md` ukáže náhled s Úpravami, F4 rovnou úpravy. Jen v PRO, i ve zkoušce. |
| **EQ PDF** | Prohlížeč PDF (F3 na souboru `.pdf`): miniatury, záložky, hledání, kopírování textu, tisk. Jen v PRO, i ve zkoušce. |
| **EQ WBoot USB** | Vytvoří bootovací USB disk z obrazu disku Windows (ISO). Jen Windows, jen s licencí PRO, ne ve zkoušce. |
| **EQ USB Repair** | Oprava nefunkčních USB disků (Příkazy → Opravit USB disk…). Jen Windows, jen s licencí PRO, ne ve zkoušce – viz níže. |

Tyto pluginy se stahují přímo v programu: **Nastavení → Pluginy → Pluginy ke stažení**, **Načíst seznam pluginů**.

![Pluginy ke stažení: u každého verze, co je v ní nového, a tlačítko Stáhnout a nainstalovat](screenshots/cs/catalog.png)

- **Stáhnout a nainstalovat** plugin nainstaluje; **Aktualizovat na X** aktualizuje nainstalovaný;
  „nainstalováno, nejnovější“ nic nepotřebuje.
- Každý plugin se před instalací zkontroluje: seznam je podepsaný autorem a každý stažený plugin mu musí přesně
  odpovídat.
- Kontrola aktualizací (viz [Aktualizace](#aktualizace)) najde i novější verze nainstalovaných pluginů a nabídne
  je: **Aktualizovat pluginy**.
- Pod pluginem k instalaci nebo aktualizaci seznam ukáže, co je v jeho verzi nového (anglicky).
- U pluginu, který bez licence neběží, je místo tlačítka napsáno proč.

Volně dostupné pluginy jsou ke stažení i ručně jako zip ve vydání
[**plugins**](https://github.com/boreckye/eqfm-pro-updates/releases/tag/plugins).

**V LITE** mohou být zapnuté nejvýš **3 pluginy** současně (řádek nad seznamem ukazuje, kolik jich je). Když chcete zapnout
další, nejdřív některý vypněte. V PRO a ve zkoušce omezení není.

Každý plugin říká, pro jakou verzi programu je: plugin pro 1.x běží v EQ File Manageru 1.x a novějším; plugin pro
novější hlavní verzi (např. 2.x) starší program nenačte ani nenainstaluje.

### EQ USB Repair

Pro flashku nebo USB disk, který „nejde“: Windows ho nevidí, nemá písmeno, hlásí RAW nebo ochranu proti zápisu,
ukazuje jen malý kus své velikosti (po zapsaném obrazu Linuxu či Androidu), nebo jde o padělek s falešnou
kapacitou. Spustí se z **Příkazy → Opravit USB disk…** (běží jako správce) a nabízí vyměnitelné USB disky,
USB pevné disky jen po zaškrtnutí **Ukázat i USB pevné disky** – nikdy systémový ani vnitřní disk.

- **Diagnostika** nic nezapisuje: jednou větou řekne, co s diskem je (offline, jen pro čtení, bez písmena, poškozená
  tabulka oddílů, RAW, nečitelný, chráněný proti zápisu), a ukáže USB ID disku (VID:PID), podle kterého jde dohledat
  řadič a nástroje výrobce.
- **Opravy bez ztráty dat**: připojit disk, zrušit „jen pro čtení“ i blokování zápisu na USB ve Windows, přidělit
  písmeno, restartovat zařízení.
- **Vyčistit a naformátovat** (FAT32 i nad 32 GB, exFAT, NTFS) – vrátí disku celou velikost; **důkladný formát**
  nejdřív celý disk přepíše nulami a spočítá vadná místa. Každá operace, která maže data, se potvrzuje zvlášť.
- **Testy**: rychlá kontrola pravosti (padělek, který tvrdí, že je větší), úplný test zápisu a čtení s rychlostmi,
  test čtení, který nic nemění. Padělek jde naformátovat na jeho skutečnou velikost.
- **Záchrana**: celý disk uloží do obrazu (`.vhd` nebo `.img`, nečitelná místa přeskočí). **Otevřít obraz…** ho
  připojí jen pro čtení, takže soubory zkopírujete v panelu; **Zachránit soubory z obrazu…** najde fotky,
  dokumenty, archivy a videa i v obrazu bez souborového systému. **Zapsat obraz na disk…** ho přes EQ WBoot USB
  zapíše zpět na stejný nebo jiný disk.

## Licence

Licence PRO je podepsaný soubor (`.eqlic`). Zadáte ji v **F1 → O programu →
Zadat licenci…**: vložte celý její text (od „EQ File Manager PRO license“ po „signature: …“) nebo **Načíst ze
souboru…**. Platí hned a uloží se jako `eqfm.lic` vedle `eqfm.ini` (a stěhuje se spolu s nastavením).
Licence se kontroluje ve vašem počítači, nikam se neposílá.

![O programu s licencí PRO: pro koho je licence, počet počítačů a verze](screenshots/cs/about.png)

- O programu ukazuje, pro koho je program licencovaný, pro kolik počítačů a pro které verze; pro koho je
  licencovaný, ukazuje i název okna.
- Licence platí pro jednu **hlavní verzi**: „verze 1.x“ pokrývá všechny verze 1.x.x. Nová hlavní verze (2.0)
  potřebuje novou licenci. Stejná licence platí i pro verzi pro Linux.
- Bez platné licence běží zkouška, a když skončila, LITE. Na Linuxu se program bez licence neotevře.
- Licenci, která byla sdílena nebo zveřejněna, může autor zablokovat; program pak běží s omezeními LITE a řekne
  proč.

## Aktualizace

Program při každém spuštění hledá novou verzi a nabídne ji i s tím, co je nového (když žádná není, nic neukáže) –
s licencí, ve zkoušce i v LITE. Vypíná se v **Nastavení → Aktualizace** („Při každém spuštění hledat novou verzi“).
Ručně: **F1 → O programu → Zkontrolovat aktualizace**.

![Nastavení → Aktualizace: hledání při každém spuštění a záloha současné verze před aktualizací](screenshots/cs/settings-updates.png)

![Nabídka nové verze: která je k dispozici, která je nainstalovaná, co je nového a kam jde záloha](screenshots/cs/update.png)

- **Aktualizovat a restartovat** novou verzi stáhne, zkontroluje a nainstaluje; program se pak spustí znovu.
  **Později** ji nechá na příště.
- Každá aktualizace se před instalací zkontroluje: její oznámení je podepsané autorem a stažený balíček mu musí
  přesně odpovídat. Nastavení, licence i vaše pluginy zůstanou; když se cokoli nepovede, vrátí se předchozí
  verze.
- Poznámky „Co je nového“ jsou v angličtině.
- Během operací (kopírování, přesun, mazání) aktualizace počká.
- Aktualizace zůstávají v rámci hlavní verze: program 1.x dostane všechny verze 1.x, novou hlavní verzi jen oznámí
  (nainstaluje ji, když na ni platí licence).
- Když do složky programu nejde zapisovat (např. Program Files), přijde místo aktualizace hláška: spusťte program
  jako správce, nebo novou verzi stáhněte ručně.
- **Záloha**: před aktualizací se celá složka programu (s nastavením a pluginy) zabalí do ZIPu ve složce `Backup`
  vedle programu; posledních 5 záloh zůstává. Vypíná se v Nastavení → Aktualizace.

## Nápověda a O programu

**F1** otevře nápovědu se všemi klávesovými zkratkami:

![F1: klávesové zkratky](screenshots/cs/help.png)

Stránka **O programu** ukazuje verzi, stav zkoušky nebo licenci, **Co je nového** (historii verzí), **Licence** použitých knihoven
a informace o systému – **Zkopírovat informace** je dá do schránky pro hlášení chyby.

![O programu ve zkoušce: kolik dní zbývá, verze a informace o systému](screenshots/cs/about-trial.png)

## Problémy a hlášení chyb

Chyby a nápady hlaste v [Issues](https://github.com/boreckye/eqfm-pro-updates/issues); bezpečnostní problémy **ne**
veřejně – viz [SECURITY.md](../SECURITY.md).

Přidejte prosím informace z **O programu → Zkopírovat informace**. Když program narazí na chybu, uloží záznam o pádu do
`%LocalAppData%\EQFileManager\crashes`; ten zůstane jen u vás.

Program se k internetu připojuje jen ke GitHubu: hledá aktualizace, stahuje je a pluginy, a s licencí stáhne seznam
zablokovaných licencí. Hledání při spuštění jde vypnout v Nastavení → Aktualizace. O vás ani vašich souborech nic neodesílá.
