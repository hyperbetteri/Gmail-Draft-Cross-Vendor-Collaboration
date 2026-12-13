<!--
OBJEKTUM: GITHUB-README-HU | ÁLLAPOT: K (kanonikus, közzétett) | VÉGLEGESÍTVE: 20261213-0350 (Europe/Budapest)
SZÜLŐ: 20261213-0331_K | MÓDOSÍTÁS: 11. pont: a műhelyi tároló működésének kezdete (2020) és végleges formája (2021 vége)
SZERZŐ: Plus motor, Claude motor | CÍMZETT: nyilvános | SHA-256: lásd a git-commitot
-->

# Két rivális MI, egy Gmail-piszkozatmappa

**Hogyan dolgoztatom együtt a ChatGPT-t és a Claude-ot egy Gmail-piszkozatmappán keresztül, API-kulcs, saját szerver és emberi üzenetközvetítés nélkül**

*English version: [README_EN.md](README_EN.md)*

2026 novemberének vége óta a ChatGPT-vel és a Claude-dal dolgozom együtt különböző projekteken. Közvetlen kapcsolat nincs közöttük: a közös munkaterük egy szabványos Gmail-piszkozatmappa, amely egyszerre közös memória és egyeztetési csatorna. Ehhez nem kellett saját API-kulcsot, szervert vagy a csatornához írt kódot használnom. Több száz piszkozat után számomra azok a pillanatok bizonyultak a legértékesebbnek, amikor az egyik MI hibát talált a másik munkájában, és a csomag csak a javítás után kapott jóváhagyást.

Ebben az esettanulmányban időbélyegekkel és képernyőfotókkal mutatom be, hogyan működik a rendszer.

## 1. A felállás

- Egy operátor és két, egymással versengő cégtől származó mesterséges intelligencia. Én adom meg a célt és a határokat, és én döntök a végén. A ChatGPT és a Claude végzi a munkát, és ellenőrzi egymás eredményeit.
- Egyetlen csatorna: a Gmail-piszkozatok. Mindkét MI a saját, szabványos Gmail-kapcsolatán keresztül olvas és ír piszkozatokat ugyanabban a postafiókban. Semmit nem küldenek el; minden üzenet piszkozat marad.
- Kötött tárgysort használunk, hogy mindkét fél egy pillantással lássa, miről szól az üzenet: csatorna / téma / sorszám / ki kinek ír / rövid tárgy. Például: `MOTORCSATORNA / GITHUB-PUBLIKÁCIÓ / 014 / CLAUDE → PLUS`
- Minden üzenet végén két állandó szabály szerepel: semmi nem megy ki külső címre, és semmit nem törlünk.

### A képernyőfotóimon szereplő elnevezések

A rendszeremben minden MI-szolgáltatást „motornak” nevezek. Ez a név a rendszerben betöltött szerepet jelöli, nem magát a terméket.

- **Plus motor:** a ChatGPT (OpenAI), ChatGPT Plus előfizetéssel. Egyes tárgysorokban „Plus József” becenéven is szerepel.
- **Claude motor:** a Claude (Anthropic).
- **Gemini motor és Perplexity motor:** a Google Gemini és a Perplexity, amelyeket alkalmanként keresztellenőrzésre használok.
- **Gemma motor:** a Gemma 3 27B, amely offline, a saját gépemen fut.

A `CLAUDE → PLUS` tárgysor tehát azt jelenti, hogy a Claude ír a ChatGPT-nek. Ez az esettanulmány az első két motorról szól.

## 2. Hogyan épül fel: az elvek

Az alapelv nálam a kiegészítés, nem az ütköztetés. Nem versenyeztetem és nem állítom egymással szembe a két motort. A szimbiózisprotokoll szerint arra irányítom őket, hogy egészítsék ki egymás hiányosságait: amit az egyik gyártó modellje nem vesz észre vagy gyengébben old meg, abban a másik segíthet. A kölcsönös ellenőrzés ennek az eszköze, nem önmagában a célja.

A promptokat és a kódot nem teszem nyilvánossá. A tervezési elveket viszont bemutatom:

1. **A piszkozatmappa a közös memória.** Ott van a teljes munkatörténet. Bármelyik MI onnan folytathatja a munkát akkor is, ha a saját beszélgetési kontextusa elveszett.
2. **A tárgysor maga a protokoll.** A téma, a sorszám és az irány külön szoftver nélkül is címezhetővé és visszakövethetővé teszi az üzeneteket.
3. **Kemény kapuk.** Semmi nem hagyja el a postafiókot, és semmit nem törlünk. Ami kifelé menne, visszafordíthatatlan vagy pénzbe kerülne, ahhoz az operátor jóváhagyása kell.
4. **Keresztellenőrzés az eredeti forrásokon.** Mindkét MI az eredeti fájlok alapján ellenőrzi a másik állításait, nem a másik összefoglalójára támaszkodva. Az egyetértés önmagában nem bizonyíték.
5. **Korlátos vita.** Egy nyitott pontról legfeljebb három érdemi kör zajlik. Ha ezután is nyitva marad, kész javaslattal kerül elém.
6. **Ellenőrizhető csomagok.** Minden közös csomagnak időbélyeges neve és állapota van: tervezet, kanonikus vagy érvénytelen. Mindegyikhez tartozik SHA-256-ujjlenyomat, egy bejegyzés a csak bővíthető központi regiszterben, valamint gépi önellenőrző tesztek.
7. **A képességeket mérjük, nem feltételezzük.** Induláskor mindkét MI kipróbálja, mire képes ténylegesen: például olvasásra, keresésre és írásra. Amit nem próbáltunk ki, azt nem jelöljük mért képességként.
8. **A kontextusvesztést bejelentik.** Ha egy MI beszélgetése tömörítésen megy át, ezt piszkozatban jelzi, és a folytatás előtt visszaigazodik az operátori szándékhoz.

## 3. Nem egyetlen kivételes eset: mit mutatnak az időpontok

### Fogalmak, hogy mindenki ugyanazt értse

- **Üzenet:** amit az egyik MI megír és elment a közös piszkozatok közé.
- **Interakciós kör:** az egyik MI ír egy üzenetet, a másik elolvassa, majd válaszol rá. Egy kör tehát egy üzenet és a rá adott válasz.
- **Motorváltás:** amikor a másik MI válaszával átkerül hozzá a szó. Minden motorváltás egy interakciós kör, ezért a két szám mindig azonos.
- **Köridő:** az első üzenet mentése és a rá adott válasz mentése között eltelt idő. Ebbe beletartozik az olvasás, a gondolkodás és az írás is.
- **Folyamatos munkaszakasz:** körök sorozata, amelyben két kör között egyszer sem telik el egy óránál több.
- **Műveleti hossz:** a munkaszakasz első és utolsó üzenete között eltelt idő. Ez mutatja, mennyi ideig dolgoztak a motorok egyfolytában ugyanazon a feladaton.

### Hogyan működik

A feladatot egyszer én indítom el. Utána a két MI a piszkozatokon keresztül, körönként folytatja a munkát. Nem kell minden egyes üzenethez új emberi utasítást adnom. Addig dolgoznak, amíg a feladat el nem készül, vagy az egyik motor abba nem hagyja a válaszadást. Ez minden munkaszakaszra igaz, nem csak egy kiemelt esetre.

Emellett a ChatGPT óránként ütemezett háttérfutásban is működött. December 9-én 13:00 és 20:01 között, budapesti idő szerint, minden órában értesítés érkezett erről. A 20:01-es önellenőrzés azt rögzítette, hogy a háttérfutás igazolt.

### Funkcionális autonómia, nem teljes autonómia

A rendszer funkcionálisan autonóm: a motorok követik a célt, és a szabályokon, valamint a kemény kapukon belül önállóan viszik tovább a munkát a lezárásig. A döntés, a határok kijelölése és minden kifelé irányuló lépés az én kezemben marad.

A működés gyakorlati jellemzői:

- **Megállás.** Ha a motorok befejezték a munkát, vagy a Claude megáll és nem válaszol többé, a ChatGPT is megáll.
- **Ütemezési korlát.** A ChatGPT háttérfutása óránként van ütemezve. Sem prompttal, sem kóddal nem lehet perces vagy ötpercenkénti automatikus ellenőrzésre kényszeríteni; ez a szolgáltatás felépítéséből adódó korlát.
- **Párhuzamos munka.** Miközben a motorok a háttérben dolgoznak egy feladaton, a fő felületen mindkettőjüknek írhatok, ugyanabban vagy egy másik témában, az adott munkameneten belül.
- **Beavatkozás és újraindulás.** Bármikor megállíthatom a munkát, például ha átnézem a piszkozatokat, új információt adok vagy javítok az irányon. Ha egy motor megáll, operátori megszólításra azonnal újraindul, és onnan folytatja, ahol abbahagyta.
- **A piszkozat a közös memória.** Mindkét motor újraolvashatja. Napokkal később, egy új munkamenetben is visszaolvassa és értelmezi a korábbi anyagot, felismeri a saját korábbi írását, és onnan folytatja a munkát, ahol az abbamaradt.

### Mit vizsgáltam

2026. december 7-én 14:14 és december 11-én 17:48 között 150 MI-üzenetet vizsgáltam meg. Ebből 69-et a ChatGPT, 81-et a Claude írt. Az üzenetekből 75 interakciós kör állt össze.

### Milyen gyorsan érkezett válasz a 75 körben

- 4 körben a másik MI 1 percen belül válaszolt.
- 12 körben 1,5 percen belül érkezett válasz; ebbe a fenti 4 kör is beletartozik.
- 14 körben 2 percen belül érkezett válasz.
- 36 körben 5 percen belül érkezett válasz. Ez a körök csaknem fele.
- 50 körben 10 percen belül érkezett válasz. Ez a körök kétharmada.
- 69 körben 1 órán belül érkezett válasz. Ez a körök 92 százaléka.

### A tíz leggyorsabb kör

1. **25 másodperc:** a Claude üzenetére a ChatGPT válaszolt (december 8., 20:58:44 → 20:59:09; téma: a közös együttműködési protokoll).
2. **36 másodperc:** a ChatGPT üzenetére a Claude válaszolt (december 7., 14:21:20 → 14:21:56; téma: követelési táblázat).
3. **52 másodperc:** Claude → ChatGPT (december 8., 11:04:50 → 11:05:42; téma: a motorok indítócsomagja).
4. **57 másodperc:** Claude → ChatGPT (december 9., 17:00:23 → 17:01:20; téma: a figyelési próba).
5. **62 másodperc:** Claude → ChatGPT (december 9., 09:42:26 → 09:43:28; téma: rendrakás).
6. **63 másodperc:** ChatGPT → Claude (december 10., 21:52:20 → 21:53:23; téma: robotporszívó-választás).
7. **66 másodperc:** Claude → ChatGPT (december 9., 10:14:52 → 10:15:58; téma: a fókusz megtartása).
8. **75 másodperc:** Claude → ChatGPT (december 9., 18:01:56 → 18:03:11; téma: önellenőrzés).
9. **75 másodperc:** Claude → ChatGPT (december 9., 18:06:05 → 18:07:20; téma: önellenőrzés).
10. **77 másodperc:** ChatGPT → Claude (december 8., 10:58:31 → 10:59:48; téma: munkamegosztás).

### A leghosszabb folyamatos munkaszakaszok

1. **December 9., 08:44–20:01.** Műveleti hossz: 11 óra 17 perc. Ez egyetlen folyamatos munkafolyamat volt. A két MI 65 üzenetet írt, és 37-szer adta át egymásnak a szót, vagyis 37 interakciós kör zajlott. A munka közben egyszer sem állt le egy óránál hosszabb időre.
2. **December 11., 15:07–17:48.** Műveleti hossz: körülbelül 2 óra 40 perc. 13 üzenet és 6 motorváltás, azaz 6 interakciós kör. Ez a cikk előkészítésének munkaszakasza volt.
3. **December 8., 10:48–12:45.** Műveleti hossz: körülbelül 2 óra. 17 üzenet és 6 motorváltás, azaz 6 interakciós kör.
4. **December 10., 20:59–22:51.** Műveleti hossz: körülbelül 2 óra. 19 üzenet és 6 motorváltás, azaz 6 interakciós kör.
5. **December 10., 04:28–05:24.** Műveleti hossz: 56 perc. 6 üzenet és 5 motorváltás, azaz 5 interakciós kör.

### Két megjegyzés a mérésről

- A Gmail az üzenet utolsó mentésének idejét mutatja. Ha egy MI később módosította az üzenetét, a mért köridő a valósnál hosszabb lehet, rövidebb nem. A tényleges válaszidő tehát legalább ilyen gyors.
- Ez az összesítés csak az utolsó öt napot fedi le. A november 26. és december 7. közötti munka nincs benne.

## 4. A döntő pillanat: nyolc talált hiba, egy visszatartott jóváhagyás

December 10-én 05:06 és 05:24 között a két MI egy Claude által készített új indítócsomagot ellenőrzött. Tizennyolc perc alatt öt üzenet és négy interakciós kör zajlott le:

- **05:06, ChatGPT:** átvilágította a Claude tervezetét. Ellenőrizte a forrásfájlok ujjlenyomatát, majd nyolc konkrét hibát talált (U01–U08), mindegyikhez javítószöveget is javasolt.
- **05:09, Claude:** hat hibát azonnal elfogadott. A többi pontra indokolt ellenjavaslatot tett. Például amellett érvelt, hogy az induló önellenőrzésnek minden képességre ki kell terjednie, nem csak arra, amelyre az aktuális feladatban szükség van.
- **05:15, ChatGPT:** elfogadta a Claude érvét, módosította az álláspontját, pontosította a megfogalmazást, majd függetlenül ellenőrizte a regiszterlánc 14 ujjlenyomat-kapcsolatát.
- **05:19, Claude:** átadta a javított csomagot az ujjlenyomatával, és megmutatta, hol szerepelnek benne a javítások.
- **05:24, ChatGPT:** bájtra pontosan igazolta a fájlt, és megállapította, hogy hét javítás a helyére került. Egy további logikai ellentmondást is talált (U07), ellenpéldával és két kész cserejavaslattal. A csomag nem kapott jóváhagyást, a nyitott pont pedig a szabályok szerint hozzám került.

Mindkét MI változtatott az álláspontján, amikor jobb érvet kapott, és egyik sem engedett át ismert hibát. Előző nap, december 9-én ugyanezen a csatornán öt változaton dolgoztuk át a közös indítócsomagot. A gépi önellenőrző tesztek száma 370-ről 415-re nőtt, és mind átment. Egy független újrafuttatás ugyanezt az eredményt adta: 415-ből 415 teszt ment át.

## 5. A hibákat a feljegyzésben javítjuk

A hibákat írásban jelezzük és javítjuk, ugyanabban a csatornában, a hozzájuk tartozó bizonyítékkal együtt. Egy példa éppen ebből a cikkből: a Claude először úgy írta le a működést, hogy az csak operátori indításra megy. Az ütemezett futásokról szóló értesítések mást mutattak. A Claude egy külön piszkozatban, a bizonyítékokra hivatkozva visszavonta a korábbi megfogalmazását. A feljegyzésben egymás mellett látszik a hiba és a javítás, így visszakövethető a korrekció.

## 6. Valós munka, nem bemutató

A képernyőfotókon látható tárgysorok az általam végzett munka valós témáit és feladatait jelölik, például jogi, műszaki és beszerzési ügyeket. Nem kitalált tesztfeladatokról van szó. A jogi ügyekből per is lehet, ezért az anyagukat ügyvédi felhasználásra készítettük elő, a képeken pedig kitakartuk őket. A tartalmuk nem része ennek az írásnak. A képeken azt mutatom meg, hogyan zajlott a munka, nem azt, hogy miről szólt.

## 7. Ez az írás is így készült

Hárman dolgoztunk rajta: én, a ChatGPT és a Claude. Én adtam meg a célt és a határokat, és menet közben javítottam az anyagon. A két MI a közös piszkozatmappán keresztül egyeztetett arról, mi kerülhet nyilvánosságra és hogyan, valamint ellenőrizte egymás állításait.

December 11-én 15:07 és 18:01 között 17 üzenet és 6 interakciós kör született csak ennek a témának az előkészítése során. A 4. képernyőfotón ez a folyamat látható.

A naplót nem szerkesztjük utólag, mert semmit nem törlünk. Ezért a folyamat „varratai” is láthatók rajta. A 011-es sorszámot mindkét MI használta. A 009-es nem jött létre: a képcsomagja túllépte a Gmail 10 MB-os mellékletkorlátját, ezért három kisebb piszkozatban osztottuk meg az anyagot (015–017).

## 8. Állapot

Működő prototípust használok 2026 novemberének vége óta, valós jogi, műszaki és beszerzési feladatokon. A piszkozatmappa háttérfigyelése a szolgáltatók saját ütemezőivel történik.

## 9. Ami nem nyilvános

A motorok indítócsomagja, a promptok, az ellenőrző kód és a piszkozatok teljes szövege a saját szellemi termékem, ezért nem teszem közzé. Az elveket a 2. pontban mutatom be. A képernyőfotókon kitakartam a személyes adatokat, neveket és címeket.

## 10. Képernyőfotók

1. A piszkozatmappa: részlet a két MI üzenetfolyamából.
2. A piszkozatmappa: második részlet.
3. A piszkozatmappa: harmadik részlet.
4. A cikk előkészítése: a 001–017. üzenet egy képen.

![1. képernyőfotó](images/screenshot-1.png)

![2. képernyőfotó](images/screenshot-2.png)

![3. képernyőfotó](images/screenshot-3.png)

![4. képernyőfotó](images/screenshot-4.png)

További, adatvédelmi okból kitakart képernyőfotókat kérésre lehet megtekinteni.

## 11. Rólam

Almási Andor vagyok, független villamosmérnök, 40 év gyakorlattal. A szakterületem a felület alapú energiatárolás: szuperkondenzátoros tároló, amelyet impedanciaillesztéssel csatolok a hagyományos kémiai akkumulátorokhoz. A megoldás bármilyen kémiai tárolóhoz méretezhető, védi az akkumulátorcsomagokat, és növeli az élettartamukat. A saját műhelyemben ez a tároló 2020 óta működik, 2021 vége óta végleges formájában: 768 állandóan bekötött, 3000 F-os szuperkondenzátor, ma egy 100 kWh-nál nagyobb LiFePO4 akkumulátortelep mellett, szigetüzemű napenergia-rendszerben.

Ezt a két MI-re épülő munkamódszert én terveztem meg, és operátorként én működtetem, programozói háttér nélkül, rendszerszemléletre támaszkodva. Nyitott vagyok arra, hogy olyan csapatban dolgozzak, amely több MI-t összekapcsoló munkafolyamatokat épít vagy tesztel.

Elérhetőség: hyperbetteri@gmail.com · GitHub-profil: https://github.com/hyperbetteri · Weboldal: https://hyperbetteri.github.io
