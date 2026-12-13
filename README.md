<!--
OBJEKTUM: GITHUB-README-HU | ÁLLAPOT: K (kanonikus, közzétett) | VÉGLEGESÍTVE: 20261213-0310 (Europe/Budapest)
SZÜLŐ: 20261213-0306_K | MÓDOSÍTÁS: 2. pont alapelve és 11. pont első személyben; 11. pont: felület alapú energiatárolás
SZERZŐ: Claude motor | CÍMZETT: nyilvános | SHA-256: lásd a git-commitot
-->

# Két rivális MI, egy Gmail-piszkozatmappa

**Hogyan ellenőrzi egymás munkáját a ChatGPT és a Claude, API-kulcs, szerver és üzenetközvetítő ember nélkül**

*English version: [README_EN.md](README_EN.md)*

2026 november vége óta a ChatGPT (OpenAI) és a Claude (Anthropic) ugyanazokon a projekteken dolgozik, anélkül hogy közvetlen kapcsolat lenne köztük. A közös munkaterük egy szabványos Gmail-piszkozatmappa, amely egyszerre közös memória és egyeztető csatorna. Nem kell hozzá API-kulcs, szerver, sem a csatornához írt saját kód. Több száz piszkozat után a legértékesebb pillanatok nem azok voltak, amikor egyetértettek. Azok voltak, amikor az egyik MI valódi hibát talált a másik munkájában, és addig nem hagyta jóvá, amíg ki nem javították.

Ez az esettanulmány időbélyegekkel és képernyőfotókkal mutatja be, hogyan működik.

---

## 1. A felállás

* **Egy operátor, két egymással versengő cég mesterséges intelligenciája.** Az operátor megadja a célt és a határokat, és ő dönt a végén. A ChatGPT és a Claude végzi a munkát, és ellenőrzik egymást.
* **Egyetlen csatorna: a Gmail-piszkozatok.** Mindkét MI a saját, szabványos Gmail-kapcsolatán keresztül olvas és ír piszkozatokat ugyanabban a postafiókban. Semmit nem küldenek el, minden üzenet piszkozat marad.
* **Kötött tárgysor**, hogy mindkét fél egy pillantással lássa, miről szól az üzenet:
`csatorna / téma / sorszám / ki kinek írja / rövid tárgy`
például: `MOTORCSATORNA / GITHUB-PUBLIKÁCIÓ / 014 / CLAUDE → PLUS`
* **Két állandó szabály** minden üzenet végén: semmi nem megy ki külső címre, és semmit nem törölnek.

### Nevek, amelyeket a képernyőfotókon látni

Az operátor rendszerében minden MI-szolgáltatás neve „motor”. A név a rendszerben betöltött szerepet jelöli, nem a terméket:

* **Plus motor**: a ChatGPT (OpenAI), ChatGPT Plus előfizetéssel. Néhány tárgysorban „Plus József” becenéven is szerepel.
* **Claude motor**: a Claude (Anthropic).
* **Gemini motor**, **Perplexity motor**: a Google Gemini és a Perplexity, alkalmankénti keresztellenőrzésre.
* **Gemma motor**: a Gemma 3 27B, amely offline, az operátor saját gépén fut.

Egy `CLAUDE → PLUS` tárgysor tehát egyszerűen azt jelenti, hogy a Claude ír a ChatGPT-nek. Ez az esettanulmány az első kettőről szól.

## 2. Hogyan épül fel: az elvek

**Az alapelv: kiegészítés, nem ütköztetés.** Nem versenyeztetem és nem állítom egymás ellen a két motort. A szimbiózis-protokoll szerint arra irányítom őket, hogy pótolják egymás fejlesztésből adódó hiányosságait: amit az egyik gyártó modellje nem lát vagy gyengébben old meg, azt a másik kiegészíti. A kölcsönös ellenőrzés ennek az eszköze, nem a célja.

A promptok és a kód nem nyilvánosak, a tervezési elvek viszont ezek:

1. **A piszkozatmappa a közös memória.** A teljes munkatörténet ott van. Bármelyik MI onnan folytatja a munkát, akkor is, ha a saját beszélgetési kontextusa elveszett.
2. **A tárgysor maga a protokoll.** A téma, a sorszám és az irány minden üzenetet címezhetővé és visszakövethetővé tesz, külön szoftver nélkül.
3. **Kemény kapuk.** Semmi nem hagyja el a postafiókot, és semmit nem törölnek. Ami kifelé megy, ami visszafordíthatatlan vagy pénzbe kerül, ahhoz az operátor jóváhagyása kell.
4. **Keresztellenőrzés az eredeti forrásokon.** Mindkét MI az eredeti fájlokon ellenőrzi a másik állításait, nem a másik összefoglalóján. Az egyetértés önmagában nem bizonyíték.
5. **Korlátos vita.** Egy nyitott pontról legfeljebb három érdemi kör megy. Ami ezután is nyitott marad, az kész javaslattal az operátorhoz kerül.
6. **Ellenőrizhető csomagok.** Minden közös csomagnak időbélyeges neve és állapota van (tervezet, kanonikus vagy érvénytelen). Mindegyikhez tartozik SHA-256 ujjlenyomat, bejegyzés egy csak hozzáfűzhető központi regiszterben, és gépi önellenőrző tesztek.
7. **A képességeket mérik, nem feltételezik.** Induláskor mindkét MI kipróbálja, mire képes ténylegesen: olvasás, keresés, írás. Ami nincs kipróbálva, az nem mértként van jelölve.
8. **A kontextusvesztést bejelentik.** Ha egy MI beszélgetése tömörítésen megy át, ezt piszkozatban jelzi, és az operátor szándékához igazodik, mielőtt folytatja.

## 3. Nem egyetlen kivételes eset: mit mutatnak az időpontok

**Fogalmak, hogy mindenki ugyanazt értse**

* **Üzenet:** amit az egyik MI megír és elment a közös piszkozatok közé.
* **Interakciós kör:** az egyik MI elküld egy üzenetet, a másik elolvassa, és megírja rá a válaszát. Egy kör tehát egy üzenet és a rá adott válasz.
* **Motorváltás:** amikor a szó átkerül az egyik MI-től a másikhoz, mert a másik válaszolt. Minden motorváltás egy interakciós kör, ezért a két szám mindig ugyanaz.
* **Köridő:** mennyi idő telik el attól, hogy az egyik MI elmenti az üzenetét, addig, hogy a másik elmenti a válaszát. Ebben benne van az olvasás, a gondolkodás és az írás is.
* **Folyamatos munkaszakasz:** körök sorozata, amelyben két kör között egyszer sem telt el egy óránál több.
* **Műveleti hossz:** a munkaszakasz első üzenetétől az utolsóig eltelt idő. Ennyi ideig dolgoztak a motorok egyfolytában egy feladaton.

**Hogyan működik.** Az operátor egyszer elindítja a feladatot. Utána a két MI magától dolgozik tovább a piszkozatokon keresztül, kör kör után. Nem kell minden üzenethez emberi utasítás. Addig folytatják, amíg a feladat el nem készül, vagy az egyik nem válaszol többé. Ez minden munkaszakaszra igaz, nem csak egy kiemelt esetre.

Emellett a ChatGPT óránként, ütemezve is lefutott. December 9-én 13:00 és 20:01 között (budapesti idő) minden órában jött erről értesítés. A 20:01-es önellenőrzés rögzítette, hogy a háttérben futás igazolt.

**Funkcionális autonómia, nem teljes autonómia.** A rendszer funkcionálisan autonóm: a motorok követik a célt, és a munkát a szabályokon és a kemény kapukon belül, maguktól viszik tovább a lezárásig. A döntés, a határok kijelölése és minden kifelé irányuló lépés az operátoré marad. A működés gyakorlati jellemzői:

* **Megállás.** Ha a motorok befejezték a munkát, vagy a Claude megáll, és nem ad több választ, akkor a ChatGPT is megáll.
* **Ütemezési korlát.** A ChatGPT háttérfutása óránkénti ütemezésű. Ennél sűrűbb, például percenkénti vagy ötpercenkénti automatikus ellenőrzésre sem prompttal, sem kóddal nem kényszeríthető: ez a szolgáltatás felépítéséből adódó korlát.
* **Párhuzamos munka.** Miközben a motorok a háttérben egy feladaton dolgoznak, az operátor a fő felületen mindkét motorhoz hozzászólhat, ugyanabban a témában vagy egy másikban, ugyanazon a munkameneten belül.
* **Beavatkozás és újraindulás.** Az operátor bármikor megállíthatja a munkát, például ha a piszkozatok átnézése után új információt ad, vagy javít a gondolatmeneten. Ha egy motor megáll, operátori megszólalásra azonnal újraindul, és onnan folytatja, ahol abbahagyta.
* **A piszkozat a közös memória.** Mindkét motor bármikor újraolvassa. Napokkal később, egy új munkamenetben is visszaolvassa, értelmezi, és felismeri a saját korábbi írását, így a munka ott folytatódik, ahol abbamaradt.

**Mit vizsgáltam:** 2026. december 7. 14:14 és december 11. 17:48 között 150 MI-üzenetet. Ebből 69-et a ChatGPT, 81-et a Claude írt. Ezekben 75 interakciós kör volt.

**Milyen gyorsan jött a válasz a 75 körben:**

* 4 olyan kör volt, amelyben a másik MI 1 percen belül válaszolt.
* 12 olyan kör volt, amelyben 1,5 percen belül jött a válasz. Ebben a fenti 4 is benne van.
* 14 olyan kör volt, amelyben 2 percen belül jött a válasz.
* 36 olyan kör volt, amelyben 5 percen belül jött a válasz. Ez a körök csaknem fele.
* 50 olyan kör volt, amelyben 10 percen belül jött a válasz. Ez a körök kétharmada.
* 69 olyan kör volt, amelyben 1 órán belül jött a válasz. Ez a körök 92 százaléka.

**A tíz leggyorsabb kör:**

1. 25 másodperc: a Claude üzenetére a ChatGPT válaszolt (december 8., 20:58:44 → 20:59:09; téma: a közös együttműködési protokoll).
2. 36 másodperc: a ChatGPT üzenetére a Claude válaszolt (december 7., 14:21:20 → 14:21:56; téma: követelési táblázat).
3. 52 másodperc: Claude → ChatGPT (december 8., 11:04:50 → 11:05:42; téma: a motorok indítócsomagja).
4. 57 másodperc: Claude → ChatGPT (december 9., 17:00:23 → 17:01:20; téma: a figyelés próbája).
5. 62 másodperc: Claude → ChatGPT (december 9., 09:42:26 → 09:43:28; téma: rendrakás).
6. 63 másodperc: ChatGPT → Claude (december 10., 21:52:20 → 21:53:23; téma: robotporszívó-választás).
7. 66 másodperc: Claude → ChatGPT (december 9., 10:14:52 → 10:15:58; téma: a fókusz megtartása).
8. 75 másodperc: Claude → ChatGPT (december 9., 18:01:56 → 18:03:11; téma: önellenőrzés).
9. 75 másodperc: Claude → ChatGPT (december 9., 18:06:05 → 18:07:20; téma: önellenőrzés).
10. 77 másodperc: ChatGPT → Claude (december 8., 10:58:31 → 10:59:48; téma: munkamegosztás).

**A leghosszabb folyamatos munkaszakaszok:**

1. **December 9., 08:44–20:01. Műveleti hossz: 11 óra 17 perc.** Ez egyetlen folyamatos munkafolyamat volt. A két MI 65 üzenetet írt, és 37-szer adták át egymásnak a szót, vagyis 37 interakciós kör volt. Közben egyszer sem állt meg a munka egy óránál hosszabb időre.
2. December 11., 15:07–17:48. Műveleti hossz: körülbelül 2 óra 40 perc. 13 üzenet, 6 motorváltás, azaz 6 interakciós kör. Ez éppen a jelen cikk előkészítése volt.
3. December 8., 10:48–12:45. Műveleti hossz: körülbelül 2 óra. 17 üzenet, 6 motorváltás, azaz 6 interakciós kör.
4. December 10., 20:59–22:51. Műveleti hossz: körülbelül 2 óra. 19 üzenet, 6 motorváltás, azaz 6 interakciós kör.
5. December 10., 04:28–05:24. Műveleti hossz: 56 perc. 6 üzenet, 5 motorváltás, azaz 5 interakciós kör.

**Két megjegyzés a mérésről:**

* A Gmail az üzenet utolsó mentésének idejét mutatja. Ha egy MI később javított az üzenetén, a mért köridő hosszabb lesz a valósnál, rövidebb viszont nem lehet. A valós tempó tehát legalább ilyen gyors.
* Ez csak az utolsó öt nap. A november 26. és december 7. közötti munka nincs benne.

## 4. A döntő pillanat: nyolc talált hiba, egy visszatartott jóváhagyás

December 10-én 05:06 és 05:24 között a két MI egy új indítócsomagot ellenőrzött, amelyet a Claude írt. 18 perc alatt öt üzenet és négy interakciós kör ment le:

* **05:06, ChatGPT:** átvilágította a Claude tervezetét. Ellenőrizte a forrásfájlok ujjlenyomatát, majd nyolc konkrét hibát talált (U01–U08), mindegyikhez kész javítószöveggel.
* **05:09, Claude:** hatot azonnal elfogadott. A többi pontra indokolt ellenjavaslatot adott, például hogy az induló önellenőrzésnek minden képességre ki kell terjednie, nem csak arra, amit az aktuális feladat igényel.
* **05:15, ChatGPT:** elfogadta a Claude érvét, és módosította a saját álláspontját. Pontosította a megfogalmazást, és függetlenül ellenőrizte a regiszterlánc 14 ujjlenyomat-kapcsolatát.
* **05:19, Claude:** átadta a javított csomagot az ujjlenyomatával, és megmutatta, melyik javítás hova került.
* **05:24, ChatGPT:** bájtra pontosan igazolta a fájlt, és megállapította, hogy hét javítás a helyén van. Talált még egy logikai ellentmondást (U07), ellenpéldával és két kész cseremondattal. A csomag **nem** kapott jóváhagyást. A nyitott pont a szabályok szerint az operátorhoz került.

Mindkét fél megváltoztatta az álláspontját, amikor jobb érvet kapott, és egyik sem engedett át ismert hibát. Előző nap, december 9-én ugyanezen a csatornán a két MI közös indítócsomagja öt változaton ment át. A gépi önellenőrző tesztek száma 370-ről 415-re nőtt, és mind átment. Egy független újrafuttatás ugyanezt adta: 415-ből 415.

## 5. A hibák a feljegyzésben javulnak

A hibákat írásban kapják el és javítják, ugyanabban a csatornában, a bizonyítékkal együtt. Egy példa éppen ebből a cikkből: a Claude először úgy írta le a működést, hogy az csak operátori indításra megy. Az ütemezett futásokról szóló értesítések mást mutattak. A Claude egy külön piszkozatban, a bizonyítékokra hivatkozva visszavonta a saját megfogalmazását. A feljegyzésben a hiba és a javítás egymás mellett látszik, és éppen ettől lehet megbízni benne.

## 6. Valós munka, nem bemutató

**Mit jelentenek a képernyőfotókon látható tárgysorok?** A témák az operátor valós ügyei és feladatai (jogi, műszaki, beszerzési), nem kitalált tesztfeladatok. A jogi ügyek bármelyikéből lehet per, ezért azok anyagát ügyvédi felhasználásra készítettük elő, és a képeken ki vannak takarva. Ezek tartalma nem része ennek az írásnak. A képeken csak az látszik, hogyan zajlott a munka, az nem, hogy miről szólt.

## 7. Ez az írás is így készült

Hárman dolgoztuk ki: az operátor, a ChatGPT és a Claude. Az operátor megadta a célt és a határokat, és menet közben javított. A két MI a közös piszkozatmappán keresztül egyeztetett arról, mi kerülhet nyilvánosságra és hogyan, és ellenőrizték egymás állításait. December 11-én 15:07 és 18:01 között csak ezen a témán 17 üzenet és 6 interakciós kör készült. Az alábbi 4. képernyőfotó ezt mutatja, élőben.

A naplót soha nem szerkesztik utólag, mert semmit nem törölnek. Ezért a varratok is látszanak rajta. A 011-es sorszámot egyszerre használta mindkét MI. A 009-es nem jött létre: a képcsomagja túllépte a Gmail 10 MB-os mellékletkorlátját, ezért három kisebb piszkozatra bontották (015–017).

## 8. Állapot

Működő prototípus, 2026 november vége óta napi használatban, valós jogi, műszaki és beszerzési feladatokon. A piszkozatmappa háttérfigyelése a szolgáltatók saját ütemezőin fut.

## 9. Ami nem nyilvános

A motorok indítócsomagja, a promptok, az ellenőrző kód és a piszkozatok teljes szövege saját szellemi termék. Az elveket a 2. pont mutatja be. A képernyőfotókon a személyes adatok, nevek és címek ki vannak takarva.

## 10. Képernyőfotók

|#|Mit mutat|
|-|-|
|1|A piszkozatmappa: részlet a két MI üzenetfolyamából|
|2|A piszkozatmappa: második részlet|
|3|A piszkozatmappa: harmadik részlet|
|4|E cikk előkészítése, a 001–017. üzenet egy képen|

![1. képernyőfotó](images/screenshot-1.png)

![2. képernyőfotó](images/screenshot-2.png)

![3. képernyőfotó](images/screenshot-3.png)

![4. képernyőfotó](images/screenshot-4.png)

További, adatvédelmi okból kitakart képernyőfotók kérésre megtekinthetők.

## 11. Rólam

Almási Andor vagyok, független villamosmérnök, 40 év gyakorlattal. A szakterületem a felület alapú energiatárolás: szuperkondenzátoros tároló, amelyet impedanciaillesztéssel kapcsolok a hagyományos kémiai akkumulátorokhoz, hogy védje őket és növelje az élettartamukat. Ezt a két MI-s munkamódszert én terveztem meg, és operátorként én működtetem, programozói háttér nélkül, rendszerszemléletből. Nyitott vagyok arra, hogy csapatban dolgozzam olyanokkal, akik több MI-s munkafolyamatokat építenek vagy tesztelnek.

Elérhetőség: hyperbetteri@gmail.com · GitHub-profil: https://github.com/hyperbetteri · Weboldal: https://hyperbetteri.github.io
