# Változásnapló

A formátum a Keep a Changelog elveit követi. A projekt jelenleg előzetes, konzultációs szakaszban van.

## [Nem kiadott]

- A 0.9.3-as esettanulmány előkészítése, klubadatok gyűjtése és a szakmai visszajelzések feldolgozása.

### 2026-12-24 – A közzétételi javaslat egyes szám első személyben

- A [Közzétételi javaslat](KOZZETETELI_JAVASLAT.md) szövege többes szám helyett egyes szám első személyben szól, mert a kutatást egy szerző végzi. Tartalmi változás nincs.

### 2026-12-24 – Független archív példány a későbbi forrásokhoz

- **30 új, ellenőrzött Internet Archive-mentés.** Az 57 lenyomattal rögzített forrásból 52-höz van bájtra azonos, független archív példány. A hiányzó 5 dokumentum közzétételi webhelyét az archívum nem tudja menteni. A [forrásjegyzék](FORRASJEGYZEK.md), a README és a [mátrix](ALLITAS_FORRAS_MATRIX.md) 36. és 50. sora ennek megfelelően frissült.
- **Javítva: két hibás hivatkozás.** A Nyíregyháza két dokumentumának címe a forrásjegyzékben ékezetek nélkül szerepelt, ezért nem nyílt meg. A dokumentumok a klub oldalán elérhetők, és egyeznek a rögzített lenyomattal. A hiba a miénk volt.

### 2026-12-03 – Az Állami Számvevőszék két elemzése a forrásjegyzékben

- **Két új elsődleges forrás:** az ÁSZ elemzése a látvány-csapatsportok TAO-támogatásáról (2026) és a „Közpénzek a kezdőkörben” című elemzés a sportszervezetek ellenőrzési tapasztalatairól (2026). A [forrásjegyzék](FORRASJEGYZEK.md) 65 dokumentumra bővült.
- **[Állítás–forrás mátrix](ALLITAS_FORRAS_MATRIX.md):** a 13. (TAO) és 14. (állami támogatás) sor hivatalos forrással egészült ki; a státuszuk nem változott. Két új sor: az 51. a TAO-támogatáshoz kötött közzétételi kötelezettségről, az 52. a sportcélú támogatások egységes nyilvántartásának hiányáról.

### 2026-11-29 – A Klublicenc Szabályzat 21. §-a

- A [„Nyilvános, de nem mérhető”](NYILVANOS_DE_NEM_MERHETO.md) lap új 14. pontja összeveti a 21. § 2024/25-ös és 2026/27-es szövegét. Az új cím („Társadalmi és környezeti fenntarthatósági kritériumok”) mögé nem került új terület vagy közzétételi kötelezettség; NB I-en az öt külön politika helyett egy stratégia (R.06) a kritérium. A közösségi programok mutató (`P4_M03`) besorolása nem változik.

### 2026-11-24 – Közzétételi javaslat a Klublicenc Szabályzathoz

- **[Új lap](KOZZETETELI_JAVASLAT.md): két mondat a Klublicenc Szabályzatban.** Konzultációs javaslat az MLSZ klublicenc-szervezetének és szakmai véleményezőknek.
  - **1. javaslat – `25/A. § F.01 (1) c)`:** a 2. melléklet szerinti kiegészítő pénzügyi információ ma elkészül, könyvvizsgáló ellenőrzi, és a licencadóhoz kerül; jelenjen meg a klub hivatalos weboldalán is.
  - **2. javaslat – `24/B. § (4)`:** a jelentéstételi kör meghatározása ma csak UEFA-licenckérelemnél kötelező; terjedjen ki az NB I-es licenckérelemre is, így a bevont jogi személyek beszámolója is nyilvános lesz.
- **Új adatot, új sablont és új könyvvizsgálatot nem kér.** Klubnevet és klubonkénti pénzügyi számadatot nem közöl; egyetlen tartományos arányt említ, a [2026-10-01-i döntés](DONTESI_NAPLO.md) szerint.
- **Ellenőrizve a hatályos szabályzat szövegén** (ELN-114/2025, hatályos 2026. február 1-től): a szó szerinti idézetek és a `24/B. § (4)` típusbesorolása egyezik.
- **README:** új „Közzétételi javaslat” szakasz; a forrásintegritási bekezdés javítva — a forrásjegyzék október 1. óta 63 dokumentumot tartalmaz, a README még 23-at írt.

A programkiadás továbbra is 0.9.2-j1.

### 2026-10-02 – Adatjavítás és egy saját megjegyzés helyreigazítása

- **[Adatmodell](ADATMODELL.md): 34 rekordnál fel volt cserélve két mező** — az ÁFA-kezelés és a forrásoszlop jelölése. A betöltő argumentumsorrendje csúszott el. Javítva; az ellenőrzés szerint a mezőszám és a rekordszám változatlan, és az értékmező összege a javítás előtt és után azonos, tehát **adat nem sérült**. Ez a negyedik eset ugyanebből a hibatípusból, és most derült ki, hogy a korábbi ellenőrzésünk — a mezőszám vizsgálata — **nem elegendő**: az érintett mezők értékkészletét is listázni kell. A lap ezt is közli.
- **Egy október 1-jei megjegyzésünket javítottuk.** Azt írtuk, hogy a tizenegy klubra bővülés „nem a modellt érintette". Téves volt: a `beszamolasi_kor` mező **értékkészlete érdemben kinyílt**, mert négy különböző szerkezet jelent meg a mezőnyben. A mező ezért nem leíró címke, hanem **összehasonlíthatósági kapcsoló** — két rekord csak akkor vethető össze, ha azonos tartalmat jelöl. Új szakasz írja le a négy esetet.
- **[Felhasználási és módszertani nyilatkozat](FELHASZNALASI_ES_MODSZERTANI_NYILATKOZAT.md):** a korábbi szöveg azt állította, hogy a forrásjegyzék *minden* dokumentumhoz közli a SHA-256 lenyomatot. Ez már nem igaz (63-ból 55), és éppen ez a mondat indokolta az AI-közreműködés ellensúlyát. Javítva, a webarchív-lefedettség korlátjával együtt. Ugyanitt rögzítve a jelenlegi mérték: 557 rekord tizenegy klubról, **mind az 557-nél üres az emberi felülvizsgáló mezője**.
- **[Szeptember 23-i helyzetjelentés](KUTATASI_STATUSZ_2026-09-23.md):** dátumozott megjegyzés arról, hogy az ott hivatkozott forrásjegyzék azóta 63 tételre bővült. Az ott leírt 23 forrásra az eredeti állítás változatlanul áll.

A programkiadás továbbra is 0.9.2-j1.

### 2026-10-01 – Forrásjegyzék, mutatónyilvántartás, mátrix és mérhetőségi kiegészítés

Négy olyan lap frissült, amely a kutatás **visszakövethetőségét** szolgálja. Új állítás nem került be; a meglévő ígéretek helyreállításáról van szó.

- **[Forrásjegyzék](FORRASJEGYZEK.md): 23 → 63 dokumentum.** A README eddig azt állította, hogy a kutatás 23 dokumentumból dolgozik; ez már nem volt igaz, és a visszakövethetőségi ígéret így a harmadára állt. A jegyzék most klubonként csoportosítva tartalmazza mind a 63 forrást. **55-höz tartozik megőrzött példány és ellenőrzött SHA-256 lenyomat**; nyolc katalógussorhoz nem tartozik letöltött fájl, ezeknél a lenyomat helyén `–` áll.
- **Webarchívum: kiírva a korlát.** Az eredeti 23 forrásból 22-höz van független archív mentés. **A későbbi 40-hez nincs** — ezek visszakövethetősége ma gyengébb, és ez hátralévő munka.
- **[mutatok.csv](mutatok.csv): új `hozzaferesi_ut` oszlop**, és az [adatmodell](ADATMODELL.md) leírja az értékkészletét. Ez teszi gépileg is ellenőrizhetővé a 9. pont állítását, hogy tizenötből nyolc mutató adata szövetségi szinten ma is rendelkezésre áll.
- **[Állítás–forrás mátrix](ALLITAS_FORRAS_MATRIX.md) 0.5: tíz új sor** (41–50), a szabályzati megállapításokról, a játékjog-összevonásról, a beszámolási körről, a saját nevelésű játékpercek rendszeréről, a saját módszertani hibáinkról és a forrásintegritás jelenlegi állapotáról.
- **A 4. pont kiegészítve:** a mérhetőségi térkép négy klub feldolgozásán alapul. A három „klubfüggő" sort a tizenegy klubos mintán végignéztük — **a jogcím szerinti bevételi bontás nagyjából fele-fele arányban van meg**, és a bontást közlő klubok sem ugyanazokat a sorokat közlik. A táblázat többi sorát nem készítettük el újra, és ezt a lap kiírja.

**Négy további lapon javítottunk elavult állítást** (`ADATMODELL.md`, `METODIKA_ES_MUTATOK.md`, és a „Nyilvános, de nem mérhető" 4. és 6. pontja), amelyek még a három–négy klubos állapotot tükrözték.

A programkiadás továbbra is 0.9.2-j1.

### 2026-10-01 – A teljes liga átnézve: négy új megállapítás

A [„Nyilvános, de nem mérhető"](NYILVANOS_DE_NEM_MERHETO.md) lap négy új ponttal bővült. A lap eddig **négy klub** feldolgozására épült; most **tizenegy** klub feldolgozására és mind a tizenkettő átnézésére.

- **10. pont – a játékjog-összevonás nem egy klub szokása.** Három, egymástól független klubnál ugyanaz a szerkezet, három különböző megfogalmazásban: az értékesítés és a kölcsönadás egyetlen soron. Eltérő tulajdonos, méret és könyvelő — ugyanaz a gyakorlat. A licencsablon ezt két külön soron kéri; egy klub a mintában meg is adja a felbontást, tehát **nem technikai lehetetlenség**.
- **11. pont – egyetlen klubnál sem azonos a futballtársaság a klubbal.** Mind a tizenkét NB I-es klubnál van legalább egy további szereplő: tulajdonos egyesület, külön utánpótlás-társaság, marketingcég, alapítvány vagy csoportszintű anyavállalat. **Az utánpótlás szinte mindenhol külön jogi személyben van.** A probléma három dimenziós: mely szervezetek, mely eszközök (egy klub huszonöt évre működtetésbe kapott önkormányzati ingatlant mutat ki vagyoni értékű jogként), és melyik irányban (egy klub tőzsdei anyavállalat konszolidációs körében van).
- **12. pont – a bontás megléte nem következik a melléklet gazdagságából.** Egy klub teljes beszámolót, cash flow-t és üzleti jelentést is közzétesz, bevételi bontást viszont nem; egy másik, szűkszavúbb klub a licencsablonnak majdnem sorról sorra megfelelő bontást ad.
- **13. pont – háromszor mértünk alul, mindig egy irányba.** A szeptemberi hatból öt téves negatív mellé két új került: egy szerver automatizált forgalmat szűrt, egy klub pedig rövidítéssel jelölte a könyvvizsgálói jelentését. A közös ok: **a hiány megállapítása nehezebb, mint a meglété**. A pont felsorolja, mit kell kizárni egy negatív megállapítás előtt.

**A 9. pont száma javítva: hétről nyolcra.** A saját nevelésű játékpercek mutatója átkerült abba a körbe, amelynek adata szövetségi szinten ma is rendelkezésre áll. Az MLSZ **Férfi Produktivitási Szabályzata** pontosan ezt méri, és a pontok pénzügyi támogatássá válnak. Korábban azért nem soroltuk ide, mert a Klublicenc Szabályzatban kerestük, és ott nincs.

**Klubonkénti pénzügyi számadatot az új pontok sem közölnek.** A 11. pont egyetlen arányt említ — hogy az egyik klubnál a futballtársaság a klub bevételének a kisebbik felét teszi ki —, mert az a pont állításának lényege, és szerkezeti jellemző, nem a klub gazdálkodásának minősítése.

A programkiadás továbbra is 0.9.2-j1.

### 2026-09-30 – Helyreigazítás: a közzétételi szabvány létezik

**Két, szeptember 29-én közölt állításunk téves volt. Mindkettőt javítottuk.**

Az [MLSZ Klublicenc Szabályzat](https://dokumentumtar.mlsz.hu/doc/szabalyzatok/klublicenc-szabalyzat) átnézése után:

- **Eredeti megfogalmazás:** „a klubok többsége **önként** ezen felül is közzéteszi őket", illetve „A klub saját honlapján való közzététel ezen felüli, **önkéntes** gyakorlat".
  **Javítva:** nem önkéntes. A szabályzat `F.01 (1) b)` pontja licencfeltételként írja elő, hogy a licenckérelmező a közzétett, könyvvizsgált éves beszámolóját a hivatalos weboldalán megjelenítse.
- **Eredeti megfogalmazás:** „**nincs közös közzétételi szabvány**".
  **Javítva:** közös *adatszolgáltatási* szabvány van — a szabályzat 2. számú melléklete („Minimális közlési követelmények") —, kötelező és könyvvizsgált. Ami hiányzik, az a *közzétételi* kötelezettség erre a tartalomra. A különbség nem árnyalat: nem megalkotni kell a szabványt, hanem kiterjeszteni.

**Új [9. pont](NYILVANOS_DE_NEM_MERHETO.md)** a részletes indoklással: mit ír elő a 2. számú melléklet, miért nem látjuk mégis, és miért nem kerülőút az iratbetekintés (a vonatkozó szabályzat az üzleti titkot érintő betekintést megtagadhatóvá teszi).

**A 8. pont 1. alpontja élesítve, nem visszavonva.** Eredetileg azt javasolta, hogy a közös sablont klublicenc-eszközökkel írják elő — ez igaznak bizonyult, csak kiderült, hogy már elő van írva. A javaslat ezért szűkebb lett: a 2. számú melléklet tartalma kerüljön ugyanabba a közzétételi körbe, ahol a törvényes beszámoló már ma is van.

**Miért írtuk át a szöveget a helyén, és nem csak hozzáfűzéssel?** Eddigi gyakorlatunk a kiegészítés volt, mert ott az eredeti állítás igaz maradt. Most két állítás téves, és mindkettő a lap legelején áll. Aki csak a nyitó szakaszt olvassa el, téves információval távozna. Az eredeti megfogalmazásokat ezért itt és a 9. pontban szó szerint megőriztük.

**Klubonkénti összevetést nem közlünk arról, melyik előírt sor melyik klub beszámolójából hiányzik**, és számadatot sem. Kötelező minimum ismeretében az ilyen tábla megfelelési állításnak olvasódna — holott a kötelezettség a licencadónak benyújtott beszámolóval is teljesíthető.

A megállapítások a **hatályos** kiadáson állnak (ELN-114/2025, hatályos 2026.02.01-től); a két hivatkozott hely a megelőző kiadásban szó szerint azonos. A programkiadás továbbra is 0.9.2-j1.

### 2026-09-29 – „Nyilvános, de nem mérhető", adatmodell és mutatónyilvántartás

> **Az alábbi bejegyzés két állítását a 2026-09-30-i helyreigazítás javította** (lásd fentebb). A bejegyzés szövegét a követhetőség miatt változatlanul hagyjuk.

- **Új lap: [Nyilvános, de nem mérhető](NYILVANOS_DE_NEM_MERHETO.md).** Négy klub beszámolójának feldolgozására és tizenkét NB I-es klub közzétételi felmérésére épül. Fő állítása: a magyar klubfutball pénzügyi adatai nyilvánosak, és a klubok többsége önként ezen felül is közzéteszi őket — összehasonlítani mégsem lehet őket, mert **nincs közös közzétételi szabvány**.
  - A hozzáférés nem korlát: az Elektronikus Beszámoló Portál ingyenesen, regisztráció nélkül közzéteszi mind a tizenkét klub futballtársaságának beszámolóját.
  - **Tizenkettőből tizenegy klub a saját honlapján is közzétesz** — jobb kép, mint amire a közbeszéd alapján számítani lehetne.
  - **A közzététel többdimenziós:** négy klub, négy különböző minta. A klubokat nem lehet egyetlen „átláthatóbb–kevésbé átlátható" tengelyre helyezni.
  - **Mérhetőségi térkép:** a mérési protokoll tizenöt mutatójából nyilvános beszámolóból egy számítható ki teljesen, három klubfüggően, egy részben, **tíz egyáltalán nem**.
  - A beszámolási kör (egyedi kontra konszolidált) az összehasonlíthatóság külön, a bontás mélységétől független sérülési pontja.
  - Közölt módszertani tanulság: a keresőmotoros közzétételi felmérés **hatból ötször alulmért**, mert több klub a TAO-oldalán tesz közzé.
  - Következtetés: **nem több adatra van szükség, hanem közös közzétételi sablonra**, ami klublicenc-eszközökkel előírható.
- **Új lap: [A kutatás adatmodellje](ADATMODELL.md)** – mezők, státuszok és adatminőségi szabályok. A hiányzó adat, a nulla és a nem alkalmazható érték három külön státusz; a forrás kötőjele nem automatikus nulla; az AI-forrásegyeztetés nem emberi felülvizsgálat.
- **Új: a mutatónyilvántartás gépi olvasható formában** – [mutatok.csv](mutatok.csv) és [pillerek.csv](pillerek.csv).
- A [szeptember 23-i helyzetjelentés](KUTATASI_STATUSZ_2026-09-23.md) **új 9. ponttal** bővült: az FTC játékosjog-sora sem választható szét. A sor megnevezése összevont, és a melléklet két lábjegyzete bruttó/nettó szempontból ellentmond egymásnak, ezért a protokoll három transzfermutatója közül erre a klubra egyik sem számítható. A 7. pont eredeti szövege változatlan, csak utalást kapott.
- `.gitignore`: `__pycache__/` és `*.pyc` hozzáadva (a repóban futtatható kiadás-előállító script van).

**Klubonkénti pénzügyi számadatot egyik új lap sem közöl.** A kutatás nyers pénzügyi rekordjainak emberi és független szakmai felülvizsgálata nem történt meg; ezért a szerkezet, a közzétételi gyakorlat és a mérhetőség szerepel, a klubszámok nem. A programkiadás továbbra is 0.9.2-j1.

### 2026-09-23 – Kiegészítés: a Puskás Akadémia bevételi bontása nyilvános forrásból nem érhető el

- A [szeptember 23-i helyzetjelentés](KUTATASI_STATUSZ_2026-09-23.md) új 8. pontja: a társaság 2022–2024-es három beszámolócsomagjának teljes átnézése (65 oldal) után a bevételi jogcímbontás **nem feltárási hiány, hanem a nyilvános közzététel felső határa**.
- Az eredménykimutatás az árbevételt egyetlen belföldi sorban közli, az export sor mindhárom évben nulla; a kiegészítő melléklet szöveges, és nincs benne szponzori, reklám-, média-, jegy-, játékosértékesítési vagy TAO-bevételi tétel.
- Következmény az összehasonlíthatóságra: a vizsgált három társaságból egynél a saját bevételi arány, a bevételi diverzifikáció és a szponzori koncentráció **ebből a forráskörből nem számítható**.
- A társaságnak mindhárom évben nulla export árbevétele van, míg az FTC-nél van export szponzoráció és export tv-jogdíj.
- Az eredeti 7. pont sorrendje javítva: az FTC összevont bevételi sorainak szétválasztása lett a legfontosabb nyitott bevételi feladat.

A megállapítást **külön pontban** közöljük, nem az eredeti szöveg átírásával, mert a változás követhetősége maga is része az átláthatóságnak. A módszertani dokumentum, a mutatódefiníciók és a pénzügyi modell nem változott. A kiadás továbbra is 0.9.2-j1.

### 2026-09-23 – Forrásintegritás, MTK bevételi feltárás és forrásjegyzék

- Új [kutatási helyzetjelentés](KUTATASI_STATUSZ_2026-09-23.md): a 23 elsődleges forrás SHA-256 lenyomata újraellenőrizve (23/23 egyezik), és a 22 Internet Archive-mentés bájtra azonos a lenyomatokkal.
- Az MTK egyéb bevételének felosztása: 2023-ra és 2024-re a maradék nullára zárt; 2022-re 3 237 E Ft marad, mert a forrás maga nem bontja fel.
- A támogatási átvezetés pontosodott: a 2023-as 73 137 E Ft-os kapott–felhasznált különbözetet teljes egészében a TAO-jogcím viszi.
- Három forráseltérés rögzítve, kifejezetten nem számviteli szabálytalanságra vonatkozó megállapításként.
- Új [elsődleges forrásjegyzék](FORRASJEGYZEK.md): 23 dokumentum közzétételi hellyel, keltezéssel, letöltési dátummal és teljes SHA-256 lenyomattal, valamint az ellenőrzés reprodukálható menetével.
- Két módszertani rögzítés: az eszközeladás a mérési protokoll szerint nem része a teljes működési bevételnek (O); a pénzügyi értékek a renderelt PDF-oldalról visszaolvasva kerültek be, optikai karakterfelismerésből szám nem került átvételre.
- A [szeptember 22-i helyzetjelentés](KUTATASI_STATUSZ.md) változatlanul megmarad a stabil hivatkozás miatt, és előre-hivatkozást kapott az újabb lapra.
- Az [állítás–forrás mátrix](ALLITAS_FORRAS_MATRIX.md) hat új, forrásalapú sorral bővült (0.4).
- A [felhasználási és módszertani nyilatkozat](FELHASZNALASI_ES_MODSZERTANI_NYILATKOZAT.md) AI-szakasza pontosítva: az adatátvétel is AI-val támogatott, nem csak az előkészítés és szerkesztés.

A számtani felosztás lezárása **nem** önfenntarthatósági eredmény: a gyűjtősorok gazdasági tartalma, a finanszírozó eredete és az egységes működési bevételi nevező továbbra is nyitott. A nyers kutatási adatok emberi és független szakmai felülvizsgálata nem történt meg, és a részletes táblák a belső munkaváltozatban maradnak. A programkiadás továbbra is 0.9.2-j1.

### 2026-09-22 – Nyilvános kutatási helyzetjelentés

- Új [kutatási státusz](KUTATASI_STATUSZ.md) az FTC, a Puskás Akadémia és az MTK 2022–2024-es előzetes pénzügyi feldolgozásáról.
- Szervezeti, bevételi és időszaki összehasonlíthatósági korlátok, a négy pillér adatfedettsége és a következő lépések összefoglalva, nyilvános elsődleges forrásokkal.
- Az AI-val támogatott adatátvétel és a még hiányzó független szakmai felülvizsgálat egyértelműen jelölve.
- README-hivatkozás és a modellfeltételezések elkülönítése a kutatás állapotától.

A részletes nyers adatok és az egyeztetendő számszaki eltérések a belső munkaváltozatban maradnak. Nincs új klubrangsor, politikai függőségi minősítés vagy igazolt önfenntartási következtetés. A programkiadás továbbra is 0.9.2-j1.

## [0.9.2-j1] - 2026-09-22

### Javítva

- a 3 400 M Ft-os bázis összetétele és a 2 400 M Ft-os működési forráscsökkentés egységesítve;
- 0-5. évi eredmény- és költségpálya, külön cash-flow híd, pótlólagos finanszírozási igény és végponti érzékenység;
- a transzfereredmény korábbi kettős költséglevonása megszüntetve; eladási eredmény, időszaki eredmény és pénzáramlás külön definiálva;
- saját bevétel, UEFA-ráta, nyers/súlyozott perc, kohorsz, közösségi befolyás és hiánykezelés pontosítva;
- a 6-12 hónapos megvalósíthatósági pilot elválasztva a 3-5 éves utánkövetéstől; realizált bevétel és jövőbeli szerződés külön;
- egységes 0.9.2-j1 borító, fejléc, metaadat és oldalszám; 27 oldalas fő PDF, TXT és egyoldalas összefoglaló.

### Hozzáadva

- `METODIKA_ES_MUTATOK.md`, `PENZUGYI_MODELL.md`, ellenőrizhető JSON-bemenet és reprodukálható kiadási script;
- UEFA 2026 elsődleges szabályhivatkozások a költségrátához és a transzferek elszámolásához;
- a korábbi PDF-ek történeti státuszának egyértelmű jelölése a README-ben.

A javítás nem új klubadat-betöltés, nem külső szakmai validáció és nem a 0.9.3-as esettanulmány lezárása.

## Korábbi munkabejegyzések (0.9.2 után)

Az alábbi bejegyzések a korábbi munkafázist őrzik. Az aktuális javításokat a 0.9.2-j1 szakasz rögzíti; a régi verzió- és oldalszámok történeti adatok.

### Hozzáadva

- 0.1-es nyilvános állítás–forrás mátrix 34 ellenőrzési ponttal és bizonyítottsági jelöléssel
- első prioritású adat-, forrás- és jogi felülvizsgálati hiánylista
- a 0.9.2-es konzultációs változat egyoldalas vezetői összefoglalója Markdown- és PDF-formátumban

### Módosítva

- a Vidi-utánpótlási felvetés semleges, ellenőrizhető kutatási kérdésként szerepel
- az edzőkre vonatkozó általános minősítés helyett mérhető edzőkiválasztási, továbbképzési és teljesítményértékelési kérdés került a mátrixba
- a README rögzíti az SZTNH-megkeresés megtörténtét és hivatkozik az állítás–forrás mátrixra

## [0.9.2] – 2026-09-19

### Hozzáadva

- az edzői minőséget rendszerszintű utánpótlási tényezőként kezelő alfejezet
- kompetenciaalapú edzőkiválasztási, továbbképzési és értékelési minimumrendszer
- az akadémiai eredményesség hatdimenziós KPI-táblája
- a Vidi-szurkolói tapasztalat ellenőrizhető kutatási hipotézissé alakítása
- FIFA-, HNS-, Real Madrid- és CIES-források az utánpótlási fejezethez

### Módosítva

- a dokumentum 22 oldalról 24 oldalra bővült
- a horvát, szerb és spanyol példák állításai bizonyíthatósági korlátot kaptak
- az „új edzők kellenek” felvetést átlátható szakmai minőségi kapuvá fogalmaztuk át

## [0.9.1] – 2026-09-19

### Javítva

- a szerző neve minden dokumentumban egységesen **Kiss Tiborcz**

## [0.9] – 2026-09-19

### Hozzáadva

- 22 oldalas konzultációs dokumentum
- a konzultációs PDF kereshető szöveges változata
- nyilvános projektstruktúra, verziózási szabály és döntési napló
- felhasználási és módszertani nyilatkozat

### Módosítva

- a kategorikus állítások vizsgálandó hipotézisekké alakítása
- a fix összegű bérplafon helyett bevételarányos keretszabály vizsgálata
- a nemzetiségi kvóta helyett hazai neveléshez és játékperchez kötött ösztönzők vizsgálata
- a pénzügyi modell elkülönítése tényadatokra és forgatókönyv-feltételezésekre


