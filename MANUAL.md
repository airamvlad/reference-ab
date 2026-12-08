# Reference AB – uputstvo za upotrebu

Verzija plugina: 0.3

Reference AB je VST3 plugin koji se stavlja kao poslednji na master kanal i omogućava da tvoj miks (A) porediš sa do 8 referentnih pesama (B), na istoj glasnoći, uz analizu spektra, balansa, stereo slike i dinamike. Radi na Windowsu i macOS-u, u Bitwigu i drugim DAW programima koji podržavaju VST3.

## Sadržaj

1. [Instalacija i postavljanje](#instalacija-i-postavljanje)
2. [Raspored ekrana](#raspored-ekrana)
3. [Reference, A/B i reprodukcija](#reference-ab-i-reprodukcija)
4. [Glasnoća, merači i provera slušanjem](#glasnoća-merači-i-provera-slušanjem)
5. [Kartice analize](#kartice-analize)
6. [Svi parametri na jednom mestu](#svi-parametri-na-jednom-mestu)
7. [Saveti za rad u miksu](#saveti-za-rad-u-miksu)
8. [Rešavanje problema](#rešavanje-problema)

## Instalacija i postavljanje

**Instalacija**

- **Windows:** pokreni `ReferenceAB-x.y.z-Windows-Setup.exe` sa stranice [Releases](../../releases/latest). Ako se pojavi plavi prozor „Windows protected your PC“, klikni *More info*, pa *Run anyway* (instaler nije potpisan).
- **Mac:** desni klik na `ReferenceAB-x.y.z-macOS.pkg`, pa *Open*. Ako macOS ne dozvoli: *System Settings > Privacy & Security*, pa *Open Anyway*.
- **Ručno:** folder `Reference AB.vst3` kopiraj u `C:\Program Files\Common Files\VST3` (Windows) ili `~/Library/Audio/Plug-Ins/VST3` (Mac; posle toga jednom u Terminalu `xattr -cr ~/Library/Audio/Plug-Ins/VST3/"Reference AB.vst3"`).
- Ako ga Bitwig ne vidi: *Settings > Locations > Plug-in Locations*, proveri da je VST3 folder na listi i klikni *Rescan*.

Više detalja je u [docs/INSTALL.txt](docs/INSTALL.txt).

**Postavljanje u Bitwigu**

1. Na **Master** kanalu dodaj *Reference AB* kao **poslednji** uređaj, posle limitera i svega ostalog. Tako plugin meri tačno ono što ide u export.
2. Prevuci referentne pesme na plugin.
3. Pusti projekat nekoliko sekundi da plugin izmeri tvoj miks, pa prebacuj A/B.
4. **Pre exporta isključi (bypass) ili ukloni plugin.** U položaju B izlaz plugina je referenca, a filteri Listen i Mono deluju i na tvoj miks.

Plugin nema latenciju i ne menja tvoj zvuk dok je u položaju A, Listen = Full i Mono isključen.

## Raspored ekrana

![Reference AB v0.3](docs/screenshot-stereo.png)

Prozor ima sedam zona, odozgo nadole i sleva nadesno. Plava boja je uvek tvoj miks, narandžasta je uvek referenca.

1. **Zaglavlje:** naziv i verzija, veliko dugme **A/B**, *Level match*, klizač *Reference trim* i natpis *Reference gain* (ukupno pojačanje reference).
2. **Lista pesama (levo):** 8 mesta za reference, ispod dugmad *Add files...* i *Library*.
3. **Talasni oblik:** izabrana referenca, pozicija reprodukcije i loop region.
4. **Red kontrola:** *Loop region*, *Sync*, *Listen*, *Mono*.
5. **Analiza:** četiri kartice: *Spectrum*, *Balance*, *Stereo*, *Dynamics*.
6. **Merači glasnoće:** MIX i REFERENCE, u LUFS-u.
7. **Donji red:** *Reset meters* i podsetnik za prečice na tastaturi.

**Veličina prozora:** povuci donji desni ugao. Opseg je od 860 × 620 do 2400 × 1600 piksela (podrazumevano 960 × 720). Višak visine uglavnom dobija zona analize. Veličina i izabrana kartica analize pamte se u projektu.

**Prečice na tastaturi** rade kad je prozor plugina aktivan (klikni na njega). Kombinacije sa Ctrl, Cmd ili Alt plugin ostavlja Bitwigu.

| Taster | Radnja |
| --- | --- |
| A | Čuje se miks (A) |
| B | Čuje se referenca (B) |
| 1 do 8 | Bira referentnu pesmu na tom mestu |
| L | Uključuje ili isključuje Loop region |
| M | Uključuje ili isključuje Mono |

## Reference, A/B i reprodukcija

### A/B dugme

- **A – MIX** (plavo): čuješ svoj projekat.
- **B – REFERENCE** (narandžasto): čuješ izabranu referencu umesto projekta.
- Prelaz traje oko 12 ms, pa nema klika. Tvoj miks se meri i dok slušaš referencu.
- U Bitwigu parametar *A/B (Reference)* može da se mapira na taster ili kontroler.

### Lista pesama

- **8 mesta.** Svako mesto pokazuje naziv pesme, njenu ukupnu glasnoću (Integrated LUFS) i trajanje. Izabrano mesto je uokvireno narandžasto.
- **Klik na red** bira tu pesmu (isto što tasteri 1 do 8). Pri promeni pesme zvuk se kratko utiša i pojača, bez klika, a merači i analiza reference kreću ispočetka.
- **x** desno u redu uklanja pesmu sa tog mesta.
- **Prevlačenje fajlova:** fajl spušten na određeni red ide tačno na to mesto i zamenjuje ono što je bilo tu. Fajlovi spušteni bilo gde drugde idu na prva prazna mesta. Kad je svih 8 puno, višak se ne učitava.
- **Formati:** WAV, AIFF, FLAC, MP3, OGG. Najduže 15 minuta po pesmi. Pesma se u memoriji konvertuje na sample rate projekta.
- **Poruke o grešci u redu:** *File not found* (fajl je premešten ili obrisan), *Unsupported file*, *Longer than 15 minutes*, *Could not read file*. *Loading...* znači da se pesma još učitava.
- Pesme i njihovi loop regioni pamte se u Bitwig projektu, po putanji do fajla. Ako premestiš fajl, ponovo ga ubaci.

### Add files... i Library

- **Add files...** otvara prozor za izbor jednog ili više fajlova. Idu na prva prazna mesta.
- **Library** je lista svih pesama koje si ikad ubacio, zajednička za sve projekte (do 200, najnovije prve). Klik na pesmu je učitava na prvo prazno mesto, a ako su sva puna, zamenjuje izabranu. Pesme čiji fajl više ne postoji su sive, sa oznakom *(file missing)*. Podmeni *Remove from library* briše pesmu samo sa liste, ne i sa diska.
- Lista se čuva u `%APPDATA%\ReferenceAB\library.txt` (Windows) ili `~/Library/Application Support/ReferenceAB/library.txt` (Mac).

### Talasni oblik

- Prikazuje izabranu referencu. Bela vertikalna linija je trenutna pozicija, a gore desno piše vreme i trajanje.
- **Klik:** skok na to mesto u pesmi.
- **Prevlačenje mišem:** označava loop region (narandžasto polje). Posle puštanja miša reprodukcija kreće od početka regiona, a glasnoća tog dela se meri za Level match.
- **Dupli klik:** briše loop region.
- Svaka pesma ima svoj loop region.

### Loop region (uključeno / isključeno)

- **Uključeno** (podrazumevano): referenca svira samo označeni deo u krug, a Level match koristi glasnoću tog dela.
- **Isključeno:** region ostaje nacrtan, ali se ignoriše. Svira cela pesma i Level match koristi glasnoću cele pesme.
- Bez nacrtanog regiona pesma svira cela, u krug.

### Sync

| Režim | Šta radi | Kada ga koristiti |
| --- | --- | --- |
| **Free** (podrazumevano) | Referenca svira stalno, i kad je Bitwig zaustavljen, i nastavlja tamo gde je stala. | Brzo slušanje reference bez pokretanja projekta. |
| **Transport** | Referenca svira samo dok Bitwig svira. Posle zaustavljanja nastavlja od mesta gde je stala, ne prati poziciju projekta. | Kad želiš da Play/Stop u Bitwigu upravlja i referencom. |
| **Timeline** | Pozicija reference prati poziciju projekta: početak projekta je početak pesme (ili loop regiona), i kad se dođe do kraja, kreće se ispočetka. | Kad je referenca poravnata sa tvojim aranžmanom i želiš da porediš isti takt, npr. refren sa refrenom. |

U režimu Timeline klik na talasni oblik nema trajni efekat, jer poziciju određuje Bitwig.

## Glasnoća, merači i provera slušanjem

Level match automatski stišava ili pojačava referencu tako da bude jednako glasna kao tvoj miks, jer bi ti glasnija pesma uvek zvučala „bolje“. Listen i Mono ti pomažu da porediš samo jedan deo zvuka.

### Level match

- **Uključeno** (podrazumevano): plugin poredi glasnoću tvog miksa u **poslednjih 30 sekundi zvuka** (tišina se ne računa) sa glasnoćom reference i razliku dodaje referenci, najviše ±24 dB.
- Glasnoća reference je glasnoća **cele pesme**, ili samo **loop regiona** kad je on nacrtan i uključen.
- Promena pojačanja je glatka (oko 0,25 s), pa nema skokova.
- **Isključeno:** referenca svira svojom originalnom glasnoćom (plus Reference trim). Korisno kad želiš da čuješ koliko je master reference zaista glasniji od tvog.
- Da bi poređenje bilo pošteno, pusti u miksu isti tip dela kao u referenci (refren sa refrenom).

### Reference trim

- Ručna korekcija glasnoće reference, od **−12 do +12 dB**, u koracima od 0,1 dB. Podrazumevano 0 dB.
- Dodaje se na Level match. Dupli klik na klizač ga vraća na 0 dB, a vrednost se može i ukucati u polje desno.
- Koristi ga kad ti referenca i posle Level matcha deluje glasnije ili tiše, npr. zbog jako drugačijeg aranžmana.

### Reference gain

Natpis desno u zaglavlju pokazuje ukupno pojačanje koje se trenutno primenjuje na referencu: Level match plus Reference trim. Na primer, *Reference gain −6,3 dB* znači da je referenca stišana za 6,3 dB.

### Merači glasnoće

Merači rade po standardu ITU-R BS.1770 / EBU R128. Red **MIX** meri ulaz plugina (tvoj projekat), a red **REFERENCE** izabranu pesmu.

| Kolona | Šta pokazuje |
| --- | --- |
| Traka (−42 do 0 LUFS) | Popunjenost je Momentary glasnoća, bela crtica je Short-term. Linije mreže su na svakih 6 LU. |
| Momentary | Glasnoća u poslednjih 400 ms. |
| Short-term | Glasnoća u poslednje 3 s. Najbolja za poređenje delova pesme. |
| Integrated | MIX: prosečna glasnoća od poslednjeg *Reset meters*. REFERENCE: glasnoća cele pesme. |
| Range (LU) | Loudness Range: koliko se glasnoća menja kroz pesmu. Manji broj znači ujednačeniju, kompresovaniju pesmu. |
| True peak (dB) | MIX: najviši vrh od poslednjeg resetovanja. REFERENCE: najviši vrh cele pesme. |

Vrednosti reference u meračima su njene **originalne** vrednosti, pre Level matcha. Tako odmah vidiš koliko je referenca glasna kao master. Crtica (-) znači da nema dovoljno zvuka za merenje.

### Reset meters

Briše sva merenja miksa i reference: Integrated, Range i True peak miksa, analizu u svim karticama, istoriju na kartici Dynamics i 30-sekundnu glasnoću za Level match. Pritisni ga kad promeniš deo pesme koji porediš ili posle veće izmene u miksu.

### Listen

Filter za slušanje jednog frekvencijskog opsega. Deluje na ono što se čuje, i na miks i na referencu, pa je A/B poređenje fer.

| Opcija | Šta se čuje |
| --- | --- |
| **Full** (podrazumevano) | Ceo zvuk, bez filtera. |
| **Low** | Samo ispod 250 Hz: kik, bas, sub. |
| **Mid** | Samo od 250 Hz do 4 kHz: vokal, gitare, klavijature, telo snare-a. |
| **High** | Samo iznad 4 kHz: činele, sibilanti, „vazduh“. |

Filteri su Linkwitz-Riley, pa se tri opsega zajedno sabiraju u ravan zvuk.

### Mono

Sabira levi i desni kanal u mono, i za miks i za referencu. Pokazuje šta se gubi na telefonu, Bluetooth zvučniku ili u klubu: ako neki instrument skoro nestane u mono režimu, postoji fazni problem ili je previše proširen.

Listen i Mono ne utiču na merače i analizu, koji uvek mere pun stereo zvuk.

## Kartice analize

Sve četiri kartice porede prosek poslednjih 4 do 5 sekundi zvuka miksa i reference. Tišina se preskače, pa slika ostaje na ekranu i kad zaustaviš reprodukciju. Spektar i balans su normalizovani na ukupnu glasnoću, pa pokazuju razliku u boji zvuka, a ne u jačini. Ako piše *Play your project for a few seconds to see the analysis*, pusti projekat i referencu.

Najtačnije poređenje dobijaš kad u miksu i referenci svira isti tip dela. Zato je dobro nacrtati loop region na refrenu reference, pustiti refren u projektu i pritisnuti *Reset meters*.

### Spectrum

![Kartica Spectrum](docs/screenshot-spectrum.png)

- **Debele linije:** prosečan spektar miksa (plavo) i reference (narandžasto, sa senkom ispod). Opseg je 20 Hz do 20 kHz, zaglađeno na trećinu oktave i nagnuto +3 dB po oktavi, pa ružičasti šum izgleda ravno. Vertikalni opseg je 54 dB i prati najglasniju tačku.
- **Tanke linije:** spektar u ovom trenutku, za praćenje pojedinačnih udaraca i nota.
- **Traka ispod, *Mix minus reference*:** razlika miks minus referenca, sa izjednačenom glasnoćom, u opsegu ±12 dB (linije na ±6 dB). **Iznad srednje linije tvoj miks ima više** tih frekvencija, ispod ima manje. Delovi gde jedan od signala nema sadržaja (npr. iznad 16 kHz kod MP3 fajla) se ne crtaju.
- Kako čitati: široko brdo od nekoliko dB znači da ceo opseg treba korigovati blagim širokim EQ-om. Uski špic je obično jedan instrument ili rezonanca.

### Balance

![Kartica Balance](docs/screenshot-balance.png)

Tri kolone: tonalni balans, stereo širina po opsezima i rezime rečima.

**Tone: mix vs reference (dB)** pokazuje koliko tvoj miks ima više (+) ili manje (−) energije u svakom opsegu od reference. Traka udesno znači više, ulevo manje, a puna dužina je ±9 dB.

| Opseg | Frekvencije | Šta je tu |
| --- | --- | --- |
| Sub | 20–60 Hz | Sub bas, dno kika |
| Bass | 60–250 Hz | Bas, telo kika i snare-a |
| Mids | 250 Hz–2 kHz | Vokal, gitare, klavijature, „mutnost“ |
| Presence | 2–6 kHz | Jasnoća, napad, oštrina |
| Air | 6–20 kHz | Činele, sjaj, sibilanti |

Boja trake: siva je razlika manja od 1,5 dB (dobro), narandžasta od 1,5 do 3 dB (vredi pogledati), crvena 3 dB i više (verovatno treba ispraviti).

**Stereo width (side %)** pokazuje koliki deo energije je u side signalu (razlika levog i desnog kanala), za miks (gornja plava traka) i referencu (donja narandžasta). 0% je čist mono, puna traka je 60%.

- **Low** (20–250 Hz): obično vrlo nisko, ispod 10%. Bas i kik treba da budu u centru.
- **Mid** (250 Hz–4 kHz) i **High** (4–20 kHz): ovde je širina miksa. Ako je referenca znatno šira, proširi pratnju, a ne bas i vokal.
- **Correl.:** korelacija levog i desnog kanala, od −1 do +1 (objašnjeno kod kartice Stereo).

**Summary** u tri reda opisuje najveće razlike:

- *Tone:* dva opsega sa najvećom razlikom, ako je veća od 1,5 dB (npr. *Bass is 2.4 dB stronger*). Inače *close to the reference*.
- *Stereo:* da li je miks uži ili širi, ako se ukupni side % razlikuje za 4 ili više procentnih poena.
- *Dynamics:* da li je miks kompresovaniji ili dinamičniji, ako se PLR razlikuje za 1 dB ili više.

### Stereo

- **Dva goniometra (vektorskopa)**, MIX levo i REFERENCE desno. Svaka tačka je jedan trenutak zvuka. Uspravna tanka linija je mono, širi oblak je šira stereo slika, a oblak nagnut ka L ili R znači da je ta strana jača. Zum se automatski prilagođava glasnoći.
- **Traka korelacije** ispod svakog goniometra, od −1 do +1:
    - **+1:** levo i desno su isti (mono).
    - **0 do +1:** normalan stereo. Većina gotovih pesama je između +0,3 i +0,9.
    - **Ispod 0** (oznaka postaje crvena): kanali su u suprotnoj fazi. U mono režimu zvuk će postati tanak ili delovi nestati.
- Ako je oblak polegao više ustranu nego uvis, isto znači fazne probleme. Proveri tasterom M.

### Dynamics

- **Grafik *Short-term loudness, last 60 s*:** Short-term glasnoća miksa i reference u poslednjih 60 sekundi. Referenca je prikazana kako se čuje, posle Level matcha, pa direktno vidiš da li ti je refren jednako glasan i da li se pesma „diše“ slično. Visina grafika je 36 LU.
- **PSR: punch right now (dB)** (Peak to Short-term Ratio): razlika između vrhova i Short-term glasnoće u ovom trenutku. Ispod oko 8 dB zvuk je jako zgnječen. Veći broj znači više udarca.
- **PLR: whole song (dB)** (Peak to Loudness Ratio): True peak minus Integrated glasnoća. Za miks se računa od poslednjeg resetovanja, za referencu za celu pesmu. Manji broj znači više limitiranja.
- Plava vrednost je miks, narandžasta referenca. Crtica znači da još nema dovoljno podataka.

## Svi parametri na jednom mestu

Ovih 8 parametara Bitwig vidi kao parametre plugina: mogu se automatizovati i mapirati na kontroler ili taster (desni klik na parametar u Bitwigu). Sve ostalo (pesme, loop regioni, veličina prozora, kartica analize) čuva se u projektu, ali nije parametar.

| Parametar u Bitwigu | Kontrola u pluginu | Opseg / opcije | Podrazumevano | Taster |
| --- | --- | --- | --- | --- |
| A/B (Reference) | Veliko dugme A/B | Isključeno = miks, uključeno = referenca | Isključeno (A) | A / B |
| Level Match | Level match | Uključeno / isključeno | Uključeno | – |
| Reference Trim | Reference trim | −12 do +12 dB, korak 0,1 dB | 0 dB | – |
| Reference Track | Lista pesama | 1 do 8 | 1 | 1–8 |
| Loop Region | Loop region | Uključeno / isključeno | Uključeno | L |
| Sync | Sync | Free, Transport, Timeline | Free | – |
| Mono | Mono | Uključeno / isključeno | Isključeno | M |
| Listen Band | Listen | Full, Low (< 250 Hz), Mid (250 Hz–4 kHz), High (> 4 kHz) | Full | – |

Ostale kontrole bez parametra: *Add files...*, *Library*, *Reset meters*, x za uklanjanje pesme, klik / prevlačenje / dupli klik na talasnom obliku i kartice analize.

## Saveti za rad u miksu

**Tok rada koji se preporučuje**

1. Ubaci 2 do 4 reference iz istog žanra, sa sličnim aranžmanom i tempom.
2. Na referenci nacrtaj loop region preko refrena (ili drop-a), oko 15 do 30 sekundi.
3. U Bitwigu pusti refren svog projekta u petlji i pritisni *Reset meters*.
4. Ostavi Level match uključen i prebacuj tasterima A i B svakih nekoliko sekundi. Kratka poređenja su pouzdanija od dugog slušanja.
5. Pogledaj karticu *Balance* i Summary: popravi prvo najveću razliku, pa ponovo uporedi.
6. Proveri opsege: *Listen Low* za odnos kika i basa, *Mid* za vokal, *High* za činele i sibilante.
7. Na kraju uključi *Mono* i proveri da li se nešto gubi.
8. Pre exporta isključi plugin.

**Korisno je znati**

- Ne teži da razlika na spektru bude nula. Razlika od 1 do 2 dB je normalna i često je stvar ukusa. Razlike od 3 dB i više na širokom opsegu su obično stvarne.
- Poredi sa više referenci. Ako se tvoj miks razlikuje od svih na isti način, to je pravi signal; ako samo od jedne, možda je ta referenca specifična.
- Masterovana referenca je skoro uvek glasnija od miksa. Tokom miksanja ostavi Level match uključen. Za poslednju fazu mastera isključi ga i uporedi Integrated LUFS i True peak u meračima.
- Koristi WAV ili FLAC kad možeš. MP3 obično nema sadržaja iznad 16 kHz, pa *Air* opseg izgleda slabiji nego što jeste.
- Plugin ne menja tvoj miks: on je alat za slušanje i merenje. Ispravke radiš EQ-om, kompresorom i panoramom na kanalima.

## Rešavanje problema

| Problem | Rešenje |
| --- | --- |
| Bitwig ne vidi plugin | *Settings > Locations > Plug-in Locations*: proveri VST3 folder i klikni *Rescan*. Na Macu pokreni `xattr -cr` komandu iz dela o instalaciji. |
| Referenca se ne čuje u režimu B | Proveri da je pesma učitana (nema *Loading...* ni greške u redu). U režimu *Transport* ili *Timeline* Bitwig mora da svira. |
| Referenca je mnogo glasnija ili tiša | Level match treba nekoliko sekundi zvuka iz projekta. Ako je u miksu bila tišina ili drugi deo pesme, pritisni *Reset meters* i pusti ponovo. Natpis *Reference gain* pokazuje trenutnu korekciju. |
| Analiza prazna | Pusti i projekat i referencu nekoliko sekundi. |
| Posle otvaranja projekta piše *File not found* | Fajl reference je premešten ili obrisan. Ubaci ga ponovo, prevlačenjem na isti red. |
| Tasteri A, B, L, M ne rade | Klikni na prozor plugina da bi bio aktivan. Bez toga tastere prima Bitwig. |
| U exportu se čuje referenca ili filter | Plugin je ostao uključen u položaju B, ili sa Listen / Mono. Isključi ga pre exporta. |
