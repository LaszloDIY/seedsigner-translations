> A tulajdonos 2026. december 27-én a QA csomagot összességében jóváhagyta a saját GitHub forkra feltöltéshez. Az alábbi napló az ezt megelőző ellenőrzés állapotát rögzíti; a hivatalos Transifex ellenőrzés még hátravan.

# SeedSigner magyar nyelvi ellenőrzés — háromlépcsős QA

Összesen: 405 tétel. Emberi jóváhagyás: 162; emberi javítás: 40; kérdés: 7; még ellenőrizendő: 196.

Az egységesítés az emberi változathoz viszonyítva 33 szöveget módosít. Az AI-javítások még emberi jóváhagyásra várnak.

## Egységesítések és hibajavítások

### HU-032 — Address verified!
- Emberi / tervezeti változat: A cím ellenőrizve!
- Egységesített: Cím ellenőrizve!
- Indok: Az Address Verified egységes változata, felkiáltójellel.

### HU-079 — Load your multisig wallet descriptor to verify your receive/self-transfer or change address.
- Emberi / tervezeti változat: A fogadási (saját) vagy visszajáró cím ellenőrzéséhez töltse be a multisig tárcadeszkriptort.
- Egységesített: A fogadási (saját) vagy visszajáró cím ellenőrzéséhez töltse be a multisig deszkriptort (tárcaleírót).
- Indok: Ugyanaz a szakkifejezés; magyar magyarázattal.

### HU-193 — Transaction's {} address could not be verified from wallet descriptor.
- Emberi / tervezeti változat: A tranzakció {} címét nem sikerült ellenőrizni a tárcadeszkriptor alapján.
- Egységesített: A tranzakció {} címét nem sikerült ellenőrizni a deszkriptor alapján.
- Indok: Deszkriptor egységes megnevezése.

### HU-053 — Seed Words: {}/{}
- Emberi / tervezeti változat: Seed szavak
- Egységesített: Seed szavak: {}/{}
- Indok: Oldalszámozás helyőrzőinek visszaállítása.

### HU-055 — Verify Backup?
- Emberi / tervezeti változat: Ellenőrzi a bitzonsági mentést?
- Egységesített: Ellenőrzi a mentést?
- Indok: Elírás javítása; rövid címsor, a kísérő szöveg pontosítja a biztonsági mentést.

### HU-056 — Optionally verify that your mnemonic backup is correct.
- Emberi / tervezeti változat: Ellenőrizheti, hogy a helyreállító szavak mentése helyes-e.
- Egységesített: Ellenőrizheti, hogy a seed szavak biztonsági mentése helyes-e.
- Indok: Egységes seed szavak és biztonsági mentés terminológia.

### HU-072 — click to exit
- Emberi / tervezeti változat: Kattintson a kilépéshez
- Egységesített: Gombnyomásra kilép
- Indok: Fizikai, nem érintőképernyős vezérlés; rövid felirat.

### HU-080 — Descriptor Loaded
- Emberi / tervezeti változat: Deszkriptor (tárcaleíró) betöltve
- Egységesített: Deszkriptor betöltve
- Indok: Rövid címsor, az értelmezés a magyarázó szövegben szerepel.

### HU-094 — SeedSigner is 100%% free & open source, funded solely by the Bitcoin community.

Donate onchain or LN at:
- Emberi / tervezeti változat: A SeedSigner 100%-ban ingyenes és nyílt forráskódú, kizárólag a Bitcoin-közösség támogatja.

Adomány on-chain vagy LN-en:
- Egységesített: A SeedSigner 100%%-ban ingyenes és nyílt forráskódú, kizárólag a Bitcoin-közösség támogatja.

Adomány on-chain vagy LN-en:
- Indok: A forrás kifejezetten dupla százalékjelet vár; kijelzőn egyetlen % jelenik meg.

### HU-148 — Mnemonic language
- Emberi / tervezeti változat: Helyreállító szavak nyelve
- Egységesített: Seed szavak nyelve
- Indok: Azonos terminológia a seed szavakkal.

### HU-210 — Scan descriptor
- Emberi / tervezeti változat: Deszkriptor (tárcaleíró) beolvasása
- Egységesített: Deszkriptor beolvasása
- Indok: Rövid gombfelirat, egységes deszkriptor szóhasználat.

### HU-228 — Seed Word #{}
- Emberi / tervezeti változat: {}. helyreállító szó
- Egységesített: {}. seed szó
- Indok: Seed szavak egységes megnevezése.

### HU-238 — Your current passphrase entry will be erased.
- Emberi / tervezeti változat: A jelenlegi jelszó törlésre kerül.
- Egységesített: A jelenlegi jelszó törlődik.
- Indok: Természetesebb magyar megfogalmazás, azonos jelentés.

### HU-240 — You have not entered a passphrase yet.
- Emberi / tervezeti változat: Még nem adott meg jelszavat.
- Egységesített: Még nem adott meg jelszót.
- Indok: Helyes tárgyrag.

### HU-251 — View seed words
- Emberi / tervezeti változat: Helyreállító szavak megtekintése
- Egységesített: Seed szavak megtekintése
- Indok: Seed szavak egységes megnevezése.

### HU-258 — You must keep your seed words private & away from all online devices.
- Emberi / tervezeti változat: Tartsa titokban a helyreállító szavakat, és soha ne vigye be őket online eszközre.
- Egységesített: Tartsa titokban a seed szavakat, és soha ne vigye be őket online eszközre.
- Indok: Seed szavak egységes megnevezése, a jóváhagyott erős figyelmeztetés megtartva.

### HU-260 — Seed Words
- Emberi / tervezeti változat: Helyreállító szavak
- Egységesített: Seed szavak
- Indok: Azonos a számozott seed szavak címével.

### HU-271 — Review seed words
- Emberi / tervezeti változat: Helyreállító szavak áttekintése
- Egységesített: Seed szavak áttekintése
- Indok: Seed szavak egységes megnevezése.

### HU-276 — All mnemonic backup words were successfully verified!
- Emberi / tervezeti változat: A mentés összes helyreállító szava helyes!
- Egységesített: A biztonsági mentés összes seed szava helyes!
- Indok: Seed szavak egységes megnevezése.

### HU-314 — Mnemonic Length
- Emberi / tervezeti változat: Helyreállító szavak száma
- Egységesített: Seed szavak száma
- Indok: Seed szavak egységes megnevezése.

### HU-113 — Wallet descriptor
- Emberi / tervezeti változat: Tárcadeszkriptor
- Egységesített: Deszkriptor (tárcaleíró)
- Indok: A review-ban kért magyar magyarázat egyszer megtartva.

### HU-155 — Xpub QR format
- Emberi / tervezeti változat: Xpub QR-formátuma
- Egységesített: Xpub QR formátuma
- Indok: Azonos az Xpub QR Format fordításával.

### HU-211 — Expected a wallet descriptor QR
- Emberi / tervezeti változat: Tárcadeszkriptor-QR szükséges
- Egységesített: Deszkriptor QR kódja szükséges
- Indok: QR kód és deszkriptor egységes megnevezése.

### HU-212 — Scan address QR
- Emberi / tervezeti változat: Cím QR-kódjának beolvasása
- Egységesített: Cím QR kódjának beolvasása
- Indok: QR kód egységes írásmódja.

### HU-213 — Expected an address QR
- Emberi / tervezeti változat: Cím QR-kódja szükséges
- Egységesített: Cím QR kódja szükséges
- Indok: QR kód egységes írásmódja.

### HU-323 — Scan wallet descriptor
- Emberi / tervezeti változat: Tárcadeszkriptor beolvasása
- Egységesített: Deszkriptor beolvasása
- Indok: Azonos a Scan descriptor fordításával.

### HU-095 — Settings QR
- Emberi / tervezeti változat: Beállítások QR-kódja
- Egységesített: Beállítások QR kódja
- Indok: QR kód egységes írásmódja.

### HU-140 — Nested Segwit
- Emberi / tervezeti változat: Native Segwit
- Egységesített: Nested Segwit
- Indok: A Native és Nested külön szkripttípus; téves emberi módosítás javítása.

### HU-146 — Custom Extension
- Emberi / tervezeti változat: Electrum-jelmondat
- Egységesített: Electrum jelszó
- Indok: Passphrase/extension egységes a jóváhagyott jelszó szóhasználattal.

### HU-167 — Show QR brightness tips
- Emberi / tervezeti változat: QR-fényerőtippek megjelenítése
- Egységesített: QR fényerőtippek megjelenítése
- Indok: A QR rövidítés egységes kezelése.

### HU-171 — QR background color
- Emberi / tervezeti változat: QR-kód háttérszíne
- Egységesített: QR kód háttérszíne
- Indok: QR kód egységes írásmódja.

### HU-205 — Wrong QR Type
- Emberi / tervezeti változat: Nem megfelelő QR kódtípus
- Egységesített: Nem várt QR kódtípus
- Indok: A teljes, jóváhagyott kifejezés nem fér el a 224 px-es figyelmeztetési felületen.

### EX-371 — This transaction burns these sats in OP_RETURN outputs. They can never be spent.
- Emberi / tervezeti változat: A tranzakció OP_RETURN kimenetekben égeti el ezeket a satokat. Többé nem költhetők el.
- Egységesített: A tranzakció ezeket a satokat OP_RETURN kimenetekben véglegesen elégeti. Többé nem költhetők el.
- Indok: Egyértelmű, visszafordíthatatlan tranzakciós figyelmeztetés.

## Hét nyitott kérdés – javasolt megoldások

- **sats** → **sat** — A mértékegység kijelzett rövidítése. Szám után a magyarban egyes szám.
- **self-transfer** → **saját** — A cím oszlop rövid címkéje, és a „{} címét” mondatba is nyelvtanilag helyesen illeszkedik.
- **Enter 12-word seed** → **12 szó bevitele** — A gomb seed-kiválasztási környezetében egyértelmű és rövid.
- **Enter 24-word seed** → **24 szó bevitele** — A gomb seed-kiválasztási környezetében egyértelmű és rövid.
- **Full Spend!** → **Nincs visszajáró!** — A teljes bemeneti érték elköltését jelző figyelmeztetés; az alatta lévő mondat magyarázza.
- **Will Send** → **Küldendő összeg** — Jövőbeli tranzakció előnézete, nem azonnali küldési parancs.
- **Transcribe SeedQR** → **SeedQR lemásolása** — A kézzel történő átrajzolást jelenti, nem a beolvasást vagy exportálást.

## Ellenőrzések
- 1. Katalógus-azonosítók, angol forrás, minden emberi javítás és többes számú alak egyeztetése.
- 2. Nyelvi és szakmai áttekintés, terminológia és azonos feliratok ellenőrzése.
- 3. Gettext PO/MO fordítás és visszaolvasás, változók és százalékjelek, magyar karakterkészlet, forráskódban található literális szövegek lefedettsége.

## Kijelzőszélesség-minták (17 px, OpenSans Semibold)

- Nincs visszajáró! — 135 px
- Küldendő összeg — 137 px
- Cím ellenőrzése sikertelen — 216 px (hosszú; valódi képernyőn ellenőrizendő)
- Deszkriptor betöltve — 168 px
- Nem támogatott típus — 182 px
- Deszkriptor beolvasása — 191 px (hosszú; valódi képernyőn ellenőrizendő)
- Seed szavak: 4/4 — 134 px
- Ellenőrzi a mentést? — 165 px
- Mégis folytatom — 133 px
- Másik seed kiválasztása — 195 px (hosszú; valódi képernyőn ellenőrizendő)
- QR olvasás — 89 px
- Seedek — 59 px
- Eszközök — 74 px
- Beállítások — 90 px

Minden 15 közvetlen status_headline szöveg elfér a 224 px-es területen a 17 px-es betűmérettel. Dinamikus feliratok és egyéb képernyők külön tesztelendők.

## Korlátok
A 143 változatlan és 53 kiegészítő sor még nem emberileg ellenőrzött. A 7 kérdés és az utólagos egységesítések jóváhagyása is hátravan. A nyelvi csomag tesztjelölt, nem hivatalos kiadás. Minden képernyőn való tényleges megjelenítés és fizikai eszközteszt szükséges. A két katalógus külön célú; a kiegészítések nem kerülhetnek automatikusan a hivatalos Transifex-be.
