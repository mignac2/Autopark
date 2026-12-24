---
title: AutoPark – Adatvédelmi tájékoztató
lang: hu
---


# AutoPark – Adatvédelmi tájékoztató

Hatályos: 2026. december 21. · Verzió: 1.1 (tesztidőszak)

### 1. Röviden

- Az AutoPark **nem kér regisztrációt**, nincs felhasználói fiókja, és nem tartalmaz reklámot vagy analitikát.
- Amit az app a működéséhez használ (helyadat, mozgás, autókapcsolat, rendszám, parkolási előzmények), az **a telefonodon marad**. Mi ezekhez nem férünk hozzá.
- Hozzánk csak az kerül, amit **te küldesz el**: diagnosztikai napló a hozzájárulásoddal, vagy egy e-mail.
- Ha törlöd az appot, a telefonon tárolt összes adata törlődik.

### 2. Az adatkezelő

Markó Ignác magánszemély, az AutoPark fejlesztője (a továbbiakban: **mi**). Kapcsolat adatvédelmi ügyben: mignac2.app@gmail.com. Adatvédelmi tisztviselő kijelölésére nem vagyunk kötelesek.

### 3. Adatok, amelyek csak a telefonodon maradnak

Ezeket az app a telefonodon kezeli. Hozzánk csak akkor kerül belőlük, ha naplót küldesz, vagy tesztelőként hozzájárulsz a feltöltéséhez (4. pont). Ezek tekintetében nem vagyunk adatkezelők, de átláthatóság miatt felsoroljuk őket.

| Adat | Mire kell | Engedély |
|---|---|---|
| Pontos helyadat, háttérben is | a parkolás helyének és zónájának megállapítása, a visszaszállás és (ha bekapcsolod) a díjköteles út felismerése | Helyadat: „Mindig” / „Always” |
| Mozgás és fizikai aktivitás (autózás, gyaloglás, állás) | a kiszállás és a visszaszállás felismerése | Fizikai aktivitás / Mozgás és fitnesz |
| Bluetooth-kapcsolat az autóval, az autó Bluetooth-neve és -azonosítója; Android Auto- vagy CarPlay-kapcsolat állapota | annak felismerése, hogy beültél-e a saját autódba vagy kiszálltál-e | Közeli eszközök / Bluetooth |
| Wi-Fi-hálózat neve (iPhone) | az autó vezeték nélküli CarPlay-hálózatának felismerése visszaszálláskor | Helyadat |
| Rendszám, autó neve, választott parkolási szolgáltató, parkolóapp | a javaslat előre kitöltése | – |
| Otthoni és egyéb kizárt helyek, mentességek, felvett útdíjmatricák | hogy ott ne javasoljon parkolást, illetve ne jelezzen feleslegesen | – |
| Parkolási és útelőzmények, eseménynapló | az Előzmények képernyő, a lejárati emlékeztetők és a hibakeresés | – |
| Az elfogadott feltételek verziója és időpontja | a feltételek elfogadásának igazolása | – |

Értesítési engedélyt a javaslatok megjelenítéséhez kérünk. Androidon az app az akkumulátor-optimalizálás alóli kivételt is kérheti, hogy a háttérben ne állítsa le a rendszer. Az engedélyeket a telefon beállításaiban bármikor visszavonhatod; ilyenkor az érintett funkciók nem működnek.

**Az app nem olvassa az SMS-eidet, a névjegyeidet és a hívásaidat**, és nem kér ezekhez engedélyt.

### 4. Adatok, amelyek hozzánk kerülhetnek

#### 4.1. Diagnosztikai napló („Napló küldése”)

- **Mikor:** csak ha a Napló küldése gombot megnyomod, és a küldést jóváhagyod.
- **Mit tartalmaz:** az app eseménynaplóját: időpontok, felismert események, zónakódok, helyadat (pontos koordinátákkal), az autó azonosítói (Bluetooth-név és -azonosító, rendszám), a telefon típusa, operációsrendszer- és appverzió.
- **Cél:** hibák feltárása és javítása.
- **Hova kerül:** iPhone-on a megosztási ablakban te választod ki, hogyan küldöd el nekünk (pl. e-mailben). Androidon egy kizárólag általunk elérhető, privát tárhelyre (GitHub), egy továbbító szerveren (Cloudflare) keresztül, lásd 5. pont.
- **Jogalap:** a hozzájárulásod (GDPR 6. cikk (1) a) pont), amelyet a küldéssel adsz meg.
- **Tárolás:** 90 napig, utána töröljük. Korábbi törlést e-mailben kérhetsz.

#### 4.2. Tesztelői változat: automatikus naplófeltöltés (DIAG mód)

Csak a meghívott tesztelőknek kiadott fejlesztői változatban (pl. TestFlight).
- **Mikor:** csak ha a külön hozzájárulási ablakban engedélyezted; a Beállításokban bármikor kikapcsolhatod, ami a további feltöltést megállítja, és a még fel nem töltött naplót törli.
- **Mit tartalmaz:** részletesebb eseménynaplót, beleértve a pontos helyadatot, a rendszámot, valamint az autó Bluetooth- és a Wi-Fi-hálózat nevét is, mert a felismerés hangolásához erre van szükség.
- **Hova kerül:** egy kizárólag általunk elérhető, privát tárhelyre (GitHub, lásd 5. pont), telepítésenként külön mappába.
- **Jogalap:** hozzájárulás (GDPR 6. cikk (1) a) pont).
- **Tárolás:** a tesztidőszak végéig, utána legfeljebb 30 napig.

#### 4.3. Ha írsz nekünk

Az e-mail-címedet és a leveled tartalmát a megkeresés megválaszolására használjuk (jogalap: jogos érdek, GDPR 6. cikk (1) f) pont), és az ügy lezárása után legfeljebb 1 évig őrizzük.

#### 4.4. TestFlight-tesztelők

Ha TestFlighton keresztül tesztelsz, az Apple átadja nekünk a meghívóhoz használt nevedet és e-mail-címedet, valamint az általad beküldött visszajelzést és képernyőképet, és ha engedélyezted, az összeomlási jelentéseket. Ezeket a tesztelés szervezésére használjuk, és a tesztelés végén töröljük a tesztelői csoportból.

### 5. Kik kaphatnak még adatot

- **GitHub, Inc. (Microsoft), USA** – a 4.1. és 4.2. pont szerinti naplók tárhelye (adatfeldolgozó).
- **Cloudflare, Inc., USA** – a naplók továbbító szervere (adatfeldolgozó), a naplót nem tárolja.
- Az USA-ba irányuló adattovábbítás alapja az EU–USA adatvédelmi keretrendszer, illetve a szolgáltatók adatfeldolgozási feltételei.
- **Frissítések és adatfájlok letöltése:** az app nyilvános tárhelyekről (GitHub) tölti le a zóna-, díj- és útdíjadatok, valamint (a GitHubról telepített Android-változatnál) a frissítések információit. Ilyenkor a tárhely szolgáltatója, mint minden weboldal, látja a telefonod IP-címét. Személyes adatot az app nem küld.
- **Parkolási zónaadatok:** az app a zónatérképet a parkolási szolgáltató nyilvános adatforrásáról töltheti le; ilyenkor a szolgáltató látja az IP-címedet. (parking-hungary.hu)
- **Parkolási szolgáltatók és mobilszolgáltatód:** ha az app előre kitölt egy SMS-t vagy megnyit egy parkolóappot, és te elküldöd, illetve elindítod a parkolást, akkor az adataidat (telefonszám, rendszám, zóna) **te adod át** nekik, és ők önálló adatkezelőként kezelik a saját tájékoztatójuk szerint. Mi ebből semmit nem látunk.
- **Apple és Google:** az alkalmazásbolt és az operációs rendszer a saját feltételeik szerint gyűjthet adatot (pl. letöltési statisztika, és ha engedélyezted, összeomlási jelentés a fejlesztőnek). Ezekre az ő adatvédelmi tájékoztatójuk vonatkozik.

Adatot nem adunk el, nem használunk reklámcélra, és nem hozunk rólad automatizált döntést vagy profilt.

### 6. Adatbiztonság

A telefonon tárolt adatokat az operációs rendszer appok közötti elkülönítése védi. A naplók továbbítása titkosított (HTTPS) kapcsolaton történik, a tesztelői naplók tárhelye privát, kétlépcsős azonosítással védett fiókhoz tartozik.

### 7. A jogaid

A GDPR alapján kérheted:
- hozzáférést a rólad kezelt adatokhoz (15. cikk);
- helyesbítésüket (16. cikk) vagy törlésüket (17. cikk);
- a kezelés korlátozását (18. cikk);
- az általad megadott adatok hordozható formában való kiadását (20. cikk);
- tiltakozhatsz a jogos érdeken alapuló kezelés ellen (21. cikk);
- a hozzájárulásodat bármikor visszavonhatod, ami a korábbi kezelés jogszerűségét nem érinti (7. cikk (3)).

A telefonodon tárolt adatokat te magad is bármikor törölheted az app eltávolításával. A hozzánk került adatokkal kapcsolatos kérésre a mignac2.app@gmail.com címen legfeljebb egy hónapon belül válaszolunk.

**Panasz:** Nemzeti Adatvédelmi és Információszabadság Hatóság (NAIH), 1055 Budapest, Falk Miksa utca 9–11., https://naih.hu, ugyfelszolgalat@naih.hu. Bírósághoz is fordulhatsz; a pert a lakóhelyed szerinti törvényszék előtt is megindíthatod.

### 8. Gyermekek

Az app 18 éven felüli gépjárművezetőknek készült, gyermekektől tudatosan nem kezelünk adatot.

### 9. Változások

A tájékoztató változásáról az appban értesítünk; lényeges változásnál (pl. ha új adat kerülne hozzánk) a változás előtt újra a hozzájárulásodat kérjük. A korábbi verziók a https://github.com/mignac2/autopark tárhely előzményeiben elérhetők.
