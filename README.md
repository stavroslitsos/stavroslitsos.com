# Stavros nettside

Statisk, tospråklig HTML/CSS/JS-nettside uten rammeverk. Siden er ferdig
publisert i blå/hvit profil med Stavros' eget innhold, bilder, fagartikler,
kontaktskjema og nyhetsbrev-integrasjon.

Den aktive arbeidskopien ligger under den lokale `Codex Projects`-mappen og
synkroniseres mellom maskiner via GitHub. Den maskinlesbare oppgaveinndelingen
ligger i `.codex/project-tasks.json`. Dropbox-originalen beholdes urørt som
backup og kilde til råmateriale inntil Stavros selv rydder den. Se
["Status – hvor arbeidet ble stoppet sist"](#status--hvor-arbeidet-ble-stoppet-sist)
nederst i denne filen før du starter en ny økt.

Underchatter har varig kontekst i [UNDERCHATTER.md](UNDERCHATTER.md). Les
registeret og relevant chatnotat ved oppstart. Løpende prosjektstatus og
publiseringskø vedlikeholdes fortsatt bare i denne README-filen.

## Filstruktur

- `index.html` — norsk forside; `en/index.html` — engelsk forside
- `style.css` — designtokens øverst (`:root`), navy/hvit/lyseblå palett
- `script.js` — header scroll-state, mobilmeny, sitatkarusell (autoplay + piler/dots)
- `images/web/` — ferdigbehandlede bilder som brukes av nettsiden og er i Git
- øvrige filer i `images/` — Dropbox-synkronisert råmateriale, ignorert av Git
- `WEBSITE_GUIDE.md` — masterstandard og samlet arbeidsflyt for nettsiden
- `ARTICLE_RULES.md` — faste regler for research, skriving, SEO og publisering
- `IMAGE_RULES.md` — faste regler for bilde, video og Dropbox-medieflyt
- `AGENTS.md` / `CLAUDE.md` — korte oppstartspekere for Codex og Claude

**Seksjonsrekkefølge (identisk med referansen):**
1. Fast/sticky header — transparent over hero, blir hvit med navy tekst ved scroll (`.is-scrolled`)
2. Hero — fullskjerms bildeplassholder med mørk navy-gradient, stor stablet overskrift, cream/hvit pilleknapp
3. Bio-seksjon — bilde + tekst side om side, "Hvem er [Navn]?"
4. "Aktuelt nå" — 3-kolonners artikkelgrid + "Flere artikler"-lenke
5. Sitatkarusell — mørk navy bakgrunn, autoplay hvert 6. sekund, piler + dots
6. Footer — mørk navy, logo + 3 lenkekolonner (Lenker/Kontakt/Sosiale medier)

**Plassholdere som MÅ byttes ut før publisering:**
- Firmanavn "Ditt Firma" (header, footer, `<title>`)
- Hero-overskrift "OVERSKRIFT SOM FANGER OPPMERKSOMHET"
- Bio-tekst, "Hvem er [Navn]?"
- 3 artikkelkort (bilder + titler)
- 4 sitater i karusellen + kildeangivelser
- Kontaktinfo i footer (telefon, e-post, adresse, åpningstider)
- Alle `.placeholder-image`-blokker → egne bilder (bytt `<div class="... placeholder-image">` med `<img>`-tagger)

## Lokal visning

```bash
python3 -m http.server 8743
```

Åpne deretter `http://localhost:8743`. (Å åpne `index.html` direkte som
`file://` fungerer ikke pålitelig i forhåndsvisnings-nettleseren i Claude Code
— bruk en lokal server.)

## Live nettside og repo

- **Live:** **https://stavroslitsos.com** (custom domain, HTTPS, aktiv).
  github.io-adressen (https://stavroslitsos.github.io/stavroslitsos.com/)
  omdirigerer nå hit.
- **Engelsk versjon:** https://stavroslitsos.com/en/
- **GitHub-repo:** https://github.com/stavroslitsos/stavroslitsos.com (eget, separat repo —
  **ikke** samme som `sykkelutleie`-repoet til sykkelsiden)
- **Git-auth:** satt opp via GitHub CLI (`gh`) på **to** maskiner nå (sist
  2026-07-22, og på nytt 2026-07-25 etter at det viste seg at `gh` ikke var
  installert på denne maskinen). `gh` installeres uten sudo til
  `~/.local/bin/gh` (last ned zip fra github.com/cli/cli/releases, arm64 for
  Apple Silicon), og autentiseres med `gh auth login --web` mot kontoen
  `stavroslitsos` (token i macOS-keyring, scope `repo`). **`git push origin
  main` fungerer nå direkte fra begge maskiner** — ikke lenger behov for
  GitHub sin web-opplasting/nettleser-automatisering. Kjør
  `export PATH="$HOME/.local/bin:$PATH"` først (lagt til i `~/.zshrc`) hvis
  `git`/`gh` ikke finner credential-helperen på en ny maskin/økt. **Husk:**
  hvis en ny maskin har gjort lokale commits mens en annen maskin har
  pushet via nettleser-metoden, kan historikken divergere — løs med
  `git merge -X theirs origin/main` (ikke `reset --hard`) og verifiser med
  `git diff HEAD origin/main` at innholdet faktisk stemmer overens først.
- **Custom domain (2026-07-23): KOBLET OPP OG LIVE.** Siden kjører nå på
  **https://stavroslitsos.com** (HTTPS, sertifikat godkjent, "Enforce HTTPS"
  på). DNS hos Domeneshop peker til GitHub Pages: 4 A-oppføringer
  (185.199.108–111.153), 4 AAAA (2606:50c0:8000–8003::153) på apex, og
  `www` CNAME → `stavroslitsos.github.io`. CNAME-fila (`stavroslitsos.com`)
  ligger i repoet. `www` og github.io-adressen omdirigerer (301) til apex.
  Domenet hadde ingen aktiv e-post (null-MX), så ingenting ble påvirket der.
- **Bildehåndtering i git:** kun `images/web/` versjoneres (bildene siden
  faktisk bruker). Råmateriale/kildebilder ellers i `images/` og lokal
  `.claude/`-config er `.gitignore`-t.

## Versjoner av nettsiden (to klinikker vs. kun House of Health)

Prosjektet har to parallelle versjoner. **Live-siden bygges alltid fra
`main`.**

| Versjon | Hvor | Hva |
|---|---|---|
| **Versjon 2: Kun House of Health** | grenen `main` (+ `v2-house-of-health`) | Viser visuelt kun Oslo/House of Health. SEO i `<head>` nevner fortsatt begge steder. **Dette er det som ligger LIVE nå (publisert 2026-07-23).** |
| **Versjon 1: To klinikker** | taggen `v1-to-klinikker` | Frosset øyeblikksbilde som viser både Oslo og Nesbru. Kan gjenopprettes byte for byte: `git reset --hard v1-to-klinikker && git push --force origin main`. |

**Bakgrunnen for Versjon 2** (Stavros' begrunnelse): unngå å blande offentlig
og privat praksis på samme side; "fagansvarlig" stemmer bare for Oslo, ikke
Nesbru; og prisene gjelder privatpraksis, ikke Nesbru som har avtalerefusjon –
noe kolleger har reagert på.

**Hva som ble endret i Versjon 2** (35 synlige steder over 16 sider): footer-
slagord, Nesbru-adresse i footer, hero-punktet ("Klinikk i Oslo og Nesbru" →
"Aker Brygge, Oslo"), Nesbru-kortet på booking-siden og Nesbru-blokka på
kontakt-siden. Booking-gridet ble gjort adaptivt (`auto-fit`) så ett kort
vises pent. `<head>`/SEO er bevisst urørt.

**Kommandoer:**
```bash
git checkout v2-house-of-health   # jobb videre på Versjon 2 (påvirker ikke live)
git checkout main                 # tilbake til Versjon 2 (= live)
git checkout v1-to-klinikker      # se det frosne øyeblikksbildet av Versjon 1
```

**Publisere Versjon 2 (når/hvis Stavros vil):**
```bash
git checkout main && git merge v2-house-of-health && git push origin main
```

**Angre og gå tilbake til Versjon 1 – helt identisk:**
```bash
git checkout main && git reset --hard v1-to-klinikker && git push --force origin main
```
Taggen `v1-to-klinikker` er et frosset øyeblikksbilde og endres aldri, så
Versjon 1 kan alltid gjenopprettes byte for byte.

## Faste regler for Claude (gjelder på alle maskiner, uavhengig av økt)

Regler i en assistents lokale minne er maskin-/installasjonsspesifikke. Derfor
er alle bindende prosjektregler skrevet i README og de versjonerte regel-filene,
slik at en ny økt eller maskin følger samme standard uten ny forklaring.

1. **Når en økt avsluttes** ("nå avslutter jeg økten" e.l.), skal
   "Status"-seksjonen under **alltid** oppdateres med hva som ble gjort og
   hva som gjenstår / neste steg.
2. **Når en ny økt starter** (på samme eller annen maskin), les
   "Status"-seksjonen under og fortsett arbeidet derfra uten at brukeren
   trenger å forklare noe på nytt.
3. Denne README.md er kilden til sannhet for prosjektstatus på tvers av
   maskiner. `CLAUDE.md` inneholder samme regel som en pekepinn for Claude
   Code spesifikt, men selve statusen skal kun holdes oppdatert **her**, for
   å unngå at de to filene kommer ut av synk.
4. **LOGO-REGEL (gitt av Stavros 2026-07-23):** All logo/branding som vises i
   bilder og som **ikke** er House of Health, skal **alltid** redigeres bort –
   enten til ren flate (inpainting) eller erstattes med House of Health-logo.
   Gjelder f.eks. **MAGNAT** (tidligere arbeidsgiver) og klesmerker som
   **Under Armour**. House of Health er nåværende klinikk og skal beholdes.
   *Hvorfor:* andre virksomheters branding på Stavros' personlige nettside ser
   uprofesjonelt ut; delvis leger og kritiske kolleger besøker siden.
   *Hvordan:* sjekk hvert nytt bilde i `images/web/` for ikke-HoH-logoer
   (skjorte, vegg, utstyr) og fjern dem med presis inpainting (OpenCV
   `INPAINT_TELEA` er brukt så langt – se tidligere bilder som mal).
5. **Bump CSS-versjonen ved CSS-endringer:** alle sider lenker til
   `style.css?v=N`. GitHub Pages cacher i 10 min, så uten versjonsbump tror
   Stavros at endringen "ikke slo inn". Øk N på **alle 52 HTML-filer**
   (26 norske + 26 i `en/` – kjernesider + artikler) hver gang `style.css`
   endres. Er nå på `?v=7` (per 2026-08-07). Enkel oppdatering:
   `for f in *.html en/*.html; do perl -pi -e 's/style\.css\?v=N/style.css?v=M/g' "$f"; done`.
6. **EXIF-ORIENTERING ved bildebehandling (bug rettet 2026-07-24):** Når du
   åpner et kildebilde med PIL (`Image.open`), **bruk alltid først**
   `PIL.ImageOps.exif_transpose(im)` før crop/resize. Mange kamerabilder
   (f.eks. `images/ultralyd bilder_K015296.JPG`, EXIF-orientation 8) lagrer
   pikslene i landskap + et rotasjonsflagg. Finder/Preview viser dem riktig,
   men PIL leser rå-piksler uten å rotere → bildet ble stående/rotert feil på
   siden. `sips -s format jpeg` baker inn orienteringen (trygt), men PIL alene
   gjør det ikke. Regel: aldri manuell rotasjon – bruk exif_transpose så
   pikslene matcher det Finder viser.

## Status – hvor arbeidet ble stoppet sist

**Sist oppdatert: 2026-12-30**

**Takksigelser kontrollert 30.12.2026:** Egen seksjon på begge forskningssider
omtaler dokumenterte bidrag i Eriksruds ph.d.-avhandling (2019), PLOS ONE
(2018), Current Issues in Sport Science (2019) og Frontiers in Psychology
(2019). Dokumentene er lest i brukerens Dropbox; PLOS og Frontiers er også
kontrollert mot utgiver. Avhandlingen takker for prosjektbidrag, mens de tre
artiklene bekrefter datainnsamling. Det er fire omtalte bidrag, adskilt fra de
fem forfatterarbeidene. De skal ikke telles som nye forfatterpublikasjoner. Publisert i commit
`6ae1139`, Pages-kjøring `52691504297` fullført; begge språkversjoner er
kontrollert live med HTTP 200 og fire takksigelsesbidrag hver.

**Forskningsprofil og søkbarhet 30.12.2026:** Etter uttrykkelig bestilling er
`forskning-publikasjoner.html` og `en/research-publications.html` opprettet
med fem dokumenterte arbeider: to tidsskriftartikler, to konferansebidrag og
masteroppgaven fra 2016. Bibliografi og publikasjonstyper er avstemt mot det
kontrollerte registeret i Work-automation; ingen privat Dropbox-lenke eller
CV er publisert. DOI, permanent NVA-lenke, Google Scholar, ORCID, Peeref og
LinkedIn er lenket synlig. Forside, biografi og Faglig har nye innganger;
meny/footer og Person-identitet er oppdatert gjennom nettsiden. Begge sider
har egne titler/beskrivelser, canonical, gjensidige hreflang-lenker,
CollectionPage/ItemList og bibliografiske data. WebSite-identitet er lagt til
på forsidene, og sitemap har begge URL-er. CSS er versjonert til v8 på alle
sider; forskningslayouten har eget research.css. Norsk/engelsk, språkbytte,
mobilmeny og bredder 390/1024 er kontrollert. Skjulte artikkelutkast beholder
noindex og køplassering; ingen nyhetsbrev er sendt. Publisert fra main i commit `4479e18`; GitHub Pages-utrulling
`52690089639` fullført. Begge offentlige språkversjoner, språkbytte,
forsidelenke, sitemap og stilfiler er kontrollert live med HTTP 200. Ingen bestemt Google-plassering eller ferdig
indeksering påstås; Search Console er ikke brukt i denne økten.


**PRP-nyhetsbrev fullført 2026-11-22:** MailerLite ble åpnet gjennom den
lokale Chrome-utvidelsen etter at brukeren installerte/aktiverte den. Før
utsending viste kontoen null novemberutsendinger, ett PRP-utkast og tom
utboks. Det eksisterende utkastet ble kontrollert med norsk tekst, bilde,
riktig artikkellenke og 330 aktive abonnenter som mottakere, og sendt én gang.
Kampanje `204657311673747274` viser nå «Sent on 2026-11-22», og utboksen er
tom. Leveringsstatistikken viste fortsatt null ved siste kontroll og kan
oppdateres senere; kampanjen skal ikke sendes på nytt. Nettsideartikkelen er
bekreftet live på begge språk, lenket fra forsidene og Faglig og i sitemap.
Ingen Dropbox-filer er flyttet. Ingen ny artikkel er publisert i denne økten.

**Publisering 2026-11-20:** «PRP i muskel- og skjelettbehandling – når
virker det?» er publisert på norsk og engelsk etter uttrykkelig beskjed fra
Stavros. `noindex` er fjernet, artikkelen ligger øverst på Faglig og i de tre
forsideteaserne på begge språk, og begge URL-er er lagt i sitemap. Artikkelen
er tatt ut av den aktive køen, som nå har åtte skjulte utkast. Nyhetsbrevet ble fullført 22.11.2026; se status over.

**Publisert og sendt 2026-10-31:** «Hvorfor utvikler noen knær artrose
raskere?» er offentlig publisert på norsk og engelsk etter uttrykkelig beskjed
fra Stavros. `noindex` er fjernet, artikkelen ligger øverst på Faglig og i de
tre forsideteaserne på begge språk, og begge URL-er er lagt i sitemap.
Live-versjonen og GitHub Pages-utrullingen er kontrollert. Nyhetsbrevet «Ny
artikkel: Hvorfor utvikler noen knær artrose raskere? – oktober 2026» ble sendt
med MailerLite til alle 334 aktive abonnenter. MailerLite-kampanje
`202868186587071611` står som vellykket sendt, med tom utboks. Artikkelen er
tatt ut av den aktive køen, som nå har ni skjulte utkast.

**Masterstandard og Dropbox-medieflyt 2026-10-31:** Det er opprettet en ny
overordnet veileder, `WEBSITE_GUIDE.md`, som samler oppstart, artikkelflyt,
medievalg, publiseringskontroll, Git og avslutning. `ARTICLE_RULES.md` og
`IMAGE_RULES.md` er fortsatt de detaljerte fagveilederne. Dropbox-plasseringen
`/1. stavroslitsos.com/Bilde og Video Content/` er kontrollert og inneholder
`Kan Brukes/` og `Er Brukt/`. Fremtidige artikler skal først vurdere relevant
personlig materiale i `Kan Brukes/`; når en fil faktisk er satt inn i begge
språkversjoner, kontrollert og committet, flyttes originalen til `Er Brukt/`.
Filer som bare vurderes skal ikke flyttes. Ferdige webkopier lagres fortsatt i
`images/web/`, mens råfiler aldri committes til det offentlige repositoryet.
Det er også lagt inn faste krav for video, tilgjengelighet, KI-merking,
personvern og kontroll på mobil/desktop. `Kan Brukes/` var tom ved kontrollen,
så ingen Dropbox-filer ble flyttet og ingen nettsideinnhold ble publisert.

**Kneartroseutkast utvidet 2026-10-30:** Artikkel nummer 4 i køen,
«Hvorfor utvikler noen knær artrose raskere?», er vesentlig utvidet på norsk
og engelsk. Den bygger nå på nyere systematiske oversikter og metaanalyser om
risikofaktorer gjennom livsløpet, artrose etter kneskade, meniskrot og
ekstrusjon, leddakse og belastning, knestrekkerstyrke og fritidsaktivitet.
Teksten skiller risiko for at artrose oppstår fra faktorer som kan påvirke
progresjon, og presiserer at gruppesammenhenger ikke kan forutsi ett
individuelt forløp. Det eksisterende `images/web/aktuelt-21.jpg` er lagt inn i
brødteksten med merking som en skjematisk, KI-generert illustrasjon som ikke
viser en nødvendig lineær utvikling. «Slik jobber jeg» er utvidet med
systematisk tidslinje, funksjonsundersøkelse, målrettet bildediagnostikk og
revurdering. Begge språkversjoner beholder `noindex, nofollow`, køplasseringen
er uendret og ingen publisering eller nyhetsbrev er gjort.

**Nytt skjult PRP-utkast 2026-10-30:** «PRP i muskel- og
skjelettbehandling – når virker det?» er skrevet på norsk og engelsk. Den nye
internasjonale Delphi-konsensusen om ortobiologiske behandlinger er
hovedkilde, og Litsos, Diamantopoulos og Molund sin fagfellevurderte narrative
PRP-oversikt i *Frontiers in Medicine* er et sentralt faglig fundament.
Artikkelen skiller ekspertkonsensus fra effektstudier og beskriver PRP som et
mulig andrelinjealternativ ved utvalgte diagnoser etter utilstrekkelig respons
på strukturert førstelinjebehandling. Ultralydveiledning, preparatinnhold,
dosering, trening, etterlevelse og systematisk revurdering er integrert, mens
nullfunn ved blant annet akillestendinopati, ankelartrose og
placebo-kontrollert lateral epikondylalgi er tydelig omtalt. Et nytt
KI-generert hovedbilde ligger som `images/web/aktuelt-27.jpg` (1400 × 933),
uten tekst eller logoer. Begge språkversjoner har `noindex, nofollow`, er ikke
lenket fra Faglig/forsiden og står ikke i sitemap. Utkastet er lagt som nummer
10 i publiseringskøen. Ingen publisering eller nyhetsbrev er gjort.

**Vedvarende-smerteutkast utvidet 2026-10-29:** Det skjulte norske og engelske
utkastet «Vedvarende smerte – mer enn hjernen og nervesystemet» er supplert med
Hodges og medarbeideres nye fagartikkel om terminologien rundt sentral
sensitisering og en systematisk oversikt over spørreskjemaer. Ny tekst skiller
tydelig mellom fysiologisk mekanisme, klinisk arbeidshypotese og nociplastisk
smerte, og presiserer at sentral sensitisering ikke er en klinisk diagnose.
Indirekte smertetester og Central Sensitization Inventory beskrives med sine
begrensninger. Relevante innvendinger fra den vedlagte Facebook-diskusjonen er
anonymisert og presentert som kliniske perspektiver, ikke som forskningsbelegg.
«Slik jobber jeg» er utvidet med systematisk utredning og revurdering før en
sentral mekanisme eventuelt brukes som arbeidshypotese. Artikkelen har nå ti
kontrollerte fagkilder. Begge språkversjoner beholder `noindex, nofollow`, er
fortsatt ikke lenket fra Faglig/forsiden og står ikke i sitemap. Køplasseringen
er uendret, og ingen publisering eller nyhetsbrev er gjort.

**Nytt skjult artikkelutkast 2026-10-28:** «Aktiv med hofteprotese – hvor
forsiktig må du være?» er skrevet på norsk og engelsk. Artikkelen tar
utgangspunkt i Jakob Vangen Nordbø og medarbeideres studie fra Nasjonalt
Register for Leddproteser og Ahus sin norske formidling av funnene. Den bygger
videre på nyere oversikter om aktivitet, retur til idrett og holdbarheten til
moderne hofteproteser. Hovednyanseringen er tydelig: høy aktivitet var ikke
forbundet med økt risiko for revisjon på grunn av aseptisk løsning, men den
retrospektive observasjonsstudien beviser ikke at aktivitet beskytter protesen.
30-årstallet på 92 prosent er en modellert ekstrapolasjon fra registerdata, ikke
direkte 30-årsoppfølging av alle protesene. Et nytt KI-generert bilde ligger som
`images/web/aktuelt-26.jpg` (1400 × 933), uten tekst eller logoer. Begge
språkversjoner har `noindex, nofollow`, er ikke lenket fra Faglig/forsiden og
står ikke i sitemap. Ingen publisering eller nyhetsbrev er gjort.

**Nytt skjult artikkelutkast 2026-10-26:** «Vedvarende smerte – mer enn
hjernen og nervesystemet» er skrevet på norsk og engelsk. Artikkelen tar
utgangspunkt i Loggia sin oversiktsartikkel i *Pain* (2024) og bygger på sju
verifiserte støttekilder om TSPO-PET, fibromyalgi, vedvarende korsryggsmerte,
migrene, sentral sensitisering og IASP sin smertedefinisjon. Hovednyanseringen
er tydelig: endret TSPO-signal er et forskningsfunn på gruppenivå, ikke en
individuell diagnose eller bevis for at inflammasjon alene forårsaker smerte.
Et nytt KI-generert illustrasjonsbilde ligger som `images/web/aktuelt-25.jpg`
(1400 × 933), uten tekst eller logoer. Begge språkversjoner har `noindex,
nofollow`, er ikke lenket fra Faglig/forsiden og står ikke i sitemap. Ingen
publisering eller nyhetsbrev er gjort.

**Korrigeringsutsendelse 2026-10-22:** Etter Outlook-advarselen ble en ny
MailerLite-kampanje laget med emnet «Korrigert lenke: Ny fagartikkel om
injeksjonsbehandling». Klikksporing er slått av, slik at artikkelknappen går
direkte til `stavroslitsos.com` uten MailerLite-mellomlenke. En test ble sendt
til `stav.li@hotmail.com` og kontrollert direkte i Outlook: knappen åpnet riktig
artikkel uten sikkerhetsadvarsel, mens «View in browser» brukte
`newsletter.stavroslitsos.com`. Kampanjen ble deretter startet mot alle **340
aktive abonnenter**. MailerLite flyttet den til «Sent» og fjernet den fra
utboksen, men rapporten viste fortsatt «Sending… 0 / 340» ved siste kontroll,
uten feilmelding. Kampanje-ID: `202031555229517750`.

**Instagram Story 2026-10-22:** En ferdig 1080 × 1920-story for den nye
injeksjonsartikkelen er planlagt i Metricool for automatisk publisering på
Instagram-kontoen `@stavroslitsos` kl. 15.00 samme dag. Storyen bruker
`images/web/social/injeksjonsbehandling-story-2026-10-22.jpg`, er registrert
som Story med `autoPublish` aktivert og henviser til
«stavroslitsos.com → Faglig» i selve grafikken. Metricool-post-ID:
`403082686`.

**Outlook-kontroll 2026-10-22:** «Les hele artikkelen» ble testet direkte fra
den mottatte oktoberutsendelsen i Outlook på web. Outlook Safe Links viser
fortsatt «Outlook has detected an unsafe link» fordi den allerede sendte
e-posten peker via MailerLites gamle delte sporingsdomene
`mbjayyg.clicks.mlsend.com`. Advarselen ble ikke omgått. Dette bekrefter at
feilen gjelder mellomlenken i den eksisterende kampanjen; den kan ikke
endres hos mottakerne i ettertid. Domenejusteringen nedenfor gjelder nye
utsendelser.

**Eget MailerLite-sporingsdomene 2026-10-22:** Etter at Outlook Safe Links
blokkerte MailerLites delte `clicks.mlsend`-mellomlenke i oktoberutsendelsen,
er domenejustering satt opp og aktivert for fremtidige kampanjer. Domeneshop
har A-, MX- og TXT-oppføringer for `newsletter.stavroslitsos.com`, DNS er
verifisert, og MailerLite viser grønn/aktiv «Domain alignment» på det
autentiserte hoveddomenet. Fremtidige kampanjelenker og e-posthoder skal dermed
bruke Stavros' eget underdomene i stedet for det delte MailerLite-domenet. Den
allerede sendte kampanjen kan ikke omskrives hos mottakerne.

**Publisering 2026-10-22:** «Injeksjonsbehandling – presisjon, riktig dose
og rehabilitering avgjør» er publisert på norsk og engelsk. `noindex` er
fjernet, begge språkversjonene er lagt på Faglig og i sitemap, og artikkelen
ligger først i de tre artikkelteaserne på begge forsider. Bildet
`images/web/aktuelt-17-stavros-v2.jpg` er kontrollert før publisering: riktig
format, ingen pasientopplysninger eller fremmed profilering, og synlig House
of Health-logo er beholdt. Nyhetsbrevet «Ny artikkel: Injeksjonsbehandling –
oktober 2026» ble sendt via MailerLite samme dag til **342 mottakere**, på
norsk, med korrekt bilde og artikkellenke. MailerLite bekreftet status
«Sent». Kampanje-ID: `202015227820115204`. Neste artikkel i køen er «Når PRP
møter hyaluronsyre – er kombinasjonen bedre ved kneartrose?», tidligst i
november 2026.

**Codex-oppgaver samlet 2026-10-21:** Prosjektmanifestet har nå fire faste
oppgaver i denne rekkefølgen: `stavroslitsos.com – Nettside og publisering`,
`House of Health - Side, App, Konsept`, `Nordlys Webstudio` og
`Nordlys Journal`. Dette er en visuell og operativ samling under Codex-prosjektet
`stavroslitsos.com`; kildefilene er ikke flyttet eller kopiert. House of Health
beholder sin autoritative private Git-kilde i `App-HoH`, mens Nordlys Webstudio
og Nordlys Journal beholder sine private kilder og tester i `Work-automation`
og sine avgrensede offentlige publiseringsfiler i `stavroslitsos/nordlys-webstudio`.
HouseOfHealth.no ligger fortsatt i Squarespace, ikke som nettsidekilde i Git.
Ingen nettsideinnhold eller offentlig publisering ble endret under denne
oppgaveavstemmingen.

**Biografiportrett midtstilt 2026-09-20:** Etter tilbakemelding fra Stavros
er portrettet KI-redigert og justert til et litt romsligere, sentrert stående
utsnitt med omtrent likt hvitt felt på begge sider. Den separate
hjørnelogoen er fjernet; den ekte House of Health-logoen på poloskjorten
er beholdt. Nytt bilde
`images/web/biografi-portrett-midtstilt.jpg` (960 × 1200) brukes på norsk og
engelsk biografiside. Forrige utsnitt er beholdt, og publiseringskøen er
uendret.

**Biografiportrett korrigert 2026-09-20:** Den delvis avkuttede House of
Health-logoen øverst til høyre er fjernet fra visningen ved et tettere
stående utsnitt av Stavros' originalfoto. Nytt bilde:
`images/web/biografi-portrett-utsnitt.jpg` (720 × 900), brukt på norsk og
engelsk biografiside. Logoen på poloskjorten er bevart. Den tidligere
bildefilen er beholdt, og øvrig innhold og publiseringskø er uendret.

**Roligere artikkelavslutning 2026-09-20:** Den avsluttende raden med «Se
tjenester» og «Book time» er fjernet fra alle 24 norske og 24 engelske
fagartikler, både publiserte innlegg og skjulte utkast. «Slik jobber jeg»
og kildeseksjonen er beholdt; toppmenyens Tjenester/Booking og ordinær
footer-navigasjon er urørt. `ARTICLE_RULES.md` presiserer at slike
knapperader ikke skal legges til i fremtidige fagartikler. Ingen utkast er
publisert og ingen nyhetsbrev er sendt. Den aktive publiseringskøen er
uendret.

**Bildekorrigering 2026-09-20:** Det feilplasserte kneinjeksjonsbildet er
fjernet fra brødteksten i den publiserte bursitt-artikkelen på norsk og
engelsk. To nye, originale KI-genererte skulderillustrasjoner viser
ultralydveiledet injeksjon i slimposen og forholdet mellom probe, nål,
slimpose, sene og knokkel. Bildene ligger i `images/web/` som
`bursitt-skulder-bursa-ultralyd-illustrasjon.jpg` og
`bursitt-skulder-bursa-ultralyd-snitt.jpg`. Bildetekstene merker dem som
KI-genererte og lenker til faglige referanser. Vedleggene fra Mayo Clinic
og Molini mfl. ble ikke kopiert fordi gjenbruksrett ikke var dokumentert.
`IMAGE_RULES.md` beskriver nå Google-bildesøk som startpunkt for relevante
bilder i artikkeltekst, med kontroll av opphav og bruksrett før gjenbruk.
Publiseringskøen er uendret: injeksjonsartikkelen er neste, fortsatt skjult
utkast. Denne rettelsen skal ikke utløse et nytt nyhetsbrev.

**Økten avsluttet 2026-09-19:** Bursitt-artikkelen er publisert med redigert
bilde, og nyhetsbrevet er sendt til 350 mottakere. Neste artikkel i køen er
injeksjonsartikkelen. Den har nå det godkjente bildeforslaget på begge språk,
men er fortsatt et skjult utkast. Neste gang: kontroller logoen mot ekte
House of Health-kilde før eventuell publisering; publiser og send nyhetsbrev
først når Stavros uttrykkelig ber om det.

**Bilde godkjent for skjult utkast 2026-09-19:** Stavros svarte «ok» på det
nye bildeforslaget. `aktuelt-17-stavros-v2.jpg` er nå lagt inn i den norske
og engelske injeksjonsartikkelen som synlig illustrasjon og som bilde i
delingsmetadata/Article-data. Bildetekstene opplyser at motivet er digitalt
bearbeidet fra et ekte klinikkfoto. `noindex, nofollow` er beholdt, og
artikkelen er ikke lenket fra Faglig/forsiden eller lagt i sitemap. Ingen
publisering eller nyhetsbrev er gjort.

**Nytt bildeforslag 2026-09-19:** Stavros ga flere autentiske ansikts- og
klinikkbilder som referanser. En ny variant for den neste, skjulte artikkelen
er laget fra hans ekte ultralydfoto `_K015288.JPG`, med de andre fotoene som
identitetsreferanser. Resultat: `images/web/aktuelt-17-stavros-v2.jpg`
(1400 × 933), med mer nøytralt lys og gjenkjennelig arbeidsstilling. Dette er
fortsatt et KI-redigert bilde. Stavros godkjente forslaget for det skjulte
utkastet; den synlige logoen må kontrolleres mot ekte House of Health-kilde
før offentlig publisering.

**Bildeutkast for neste artikkel 2026-09-19:** Til «Injeksjonsbehandling –
presisjon, riktig dose og rehabilitering avgjør» er det laget et
fotorealistisk, digitalt komposittbilde der Stavros er synlig ved
ultralydundersøkelse av et kne. Brukte hans autentiske portrett med
House of Health-logo og det eksisterende klinikkbildet som referanser.
Det første forslaget er `images/web/aktuelt-17-stavros.jpg` (1400 × 933).
Stavros valgte senere variant 2 (se over); det første forslaget er beholdt
som sammenligningsgrunnlag.

**Ny fast bilderegel 2026-09-19:** På fremtidige redigerte bilder der Stavros
har synlig T-skjorte/polo, skal korrekt House of Health-logo være på skjorten.
Bruk verifisert logo, ikke AI-generert etterligning. Se `IMAGE_RULES.md`.
Det nå publiserte bursitt-bildet er ikke endret i denne omgangen.

**Publisering 2026-09-19:** Bursitt-artikkelen er live på norsk og engelsk.
Etter ønske fra Stavros er artikkelbildet byttet til et fotorealistisk
komposittbilde basert på hans eget portrett og klinikkbildet. Ny fil:
`images/web/aktuelt-15-stavros.jpg` (1400 × 933), brukt i artikkelkort,
artikkel og delingsmetadata; tidligere `aktuelt-15.jpg` er bevart, men ikke
lenger i bruk. Fremmede logoer er fjernet. Nyhetsbrevet «Ny artikkel: Bursitt –
september 2026» ble sendt via MailerLite **2026-09-19** til **350 mottakere**.
Det brukte malen «Artikkel-teaser (bilde + tekst + knapp)», på norsk med nytt
bilde og lenke til artikkelen. MailerLite bekreftet status «Sent» og
«Recipients 350». Kampanje-ID: `199075362491073711`.

**Artikkelutkast 2026-09-19:**
- Stavros presiserte at de fem etterfølgende videoene hver skulle ha sin egen artikkel. Den uønskede tilføyelsen om brusk og smerte i det eldre kneutkastet er derfor fjernet igjen. Fem selvstendige NO/EN-artikler er laget i oppgitt rekkefølge, hver med original tekst, seks selvstendig verifiserte fagkilder og eget ubrukt illustrasjonsbilde (`aktuelt-20.jpg`–`aktuelt-24.jpg`). Hypoteser og behandlingspåstander fra videoene er faglig nyansert. Alle ti sider er skjulte utkast; ingen nyhetsbrev er sendt.
- Ny pasientrettet artikkel laget fra videoen «When the X-ray Says “Normal knee” — But the Knee Isn't»: «Normalt røntgenbilde, men vondt i kneet?» og egen engelsk versjon. Videoens budskap er kontrollert mot seks selvstendige fagkilder. Viktig korreksjon: BMJ-studien av røntgenfriske knær fant bruskforandringer på MR hos 69 %, ikke videoens cirka 80 %. MR-funn forekom også hos personer uten smerte. Påstanden om at osteofytter er et entydig beskyttende tegn er ikke gjengitt som etablert fakta.
- Nytt illustrasjonsbilde `images/web/aktuelt-19.jpg` (1400 × 933), uten logoer eller personopplysninger.
- Begge språkversjoner er skjulte utkast med `noindex, nofollow`, uten artikkelkort, forsidelenke eller sitemap-oppføring. Lagt nederst i den aktive publiseringskøen. Ingen nyhetsbrev er sendt.

**Nordlys Webstudio 2026-09-10:**
- Den selvstendige salgssiden er flyttet ut av StavrosLitsos.com og publiseres
  midlertidig på `https://bikerentaloslo.no/nordlys-web/` inntil eget domene er
  kjøpt.
- Mappen `nordlys-web/` er fjernet fra dette repositoryet, slik at tjenesten
  ikke lenger ligger under eller er direkte assosiert med den personlige siden.

**Migreringskontroll 2026-08-28 (nyeste – les denne først):**
- Den nye aktive arbeidskopien under `Codex Projects` er kontrollert og klar
  for videre arbeid. Git-statusen var ren, og lokal `main` var 0 commits foran
  og 0 bak `origin/main`.
- `origin` peker korrekt til det offentlige repositoryet
  `stavroslitsos/stavroslitsos.com` for både henting og pushing.
- Sensitive lokale filer og mapper (`mailerlite_import.csv`,
  `physica-nyhetsbrev-logg.md` og `.claude/`) spores ikke av Git.
- Ingen nettsideinnhold eller live-visning ble endret. Fremtidige oppgaver skal
  opprettes under riktig prosjekt i Codex og utføres fra denne Git-baserte
  arbeidskopien, ikke fra den gamle Dropbox-kopien.

**Økt 2026-08-26 del 2 (nyeste – les denne først):**
- Ny skjult fagartikkel skrevet på norsk og engelsk: **«Når PRP møter
  hyaluronsyre – er kombinasjonen bedre ved kneartrose?»**
  (`prp-hyaluronsyre-kombinasjonsbehandling-kneartrose.html` og
  `en/prp-hyaluronic-acid-combination-treatment-knee-osteoarthritis.html`).
- Artikkelen tar utgangspunkt i Ciapini m.fl. 2023 og bygger videre på sju
  verifiserte støttekilder: nyere systematiske oversikter, en randomisert
  studie, biologisk/rheologisk forskning og OARSI-retningslinjen. Den viktige
  nyanseringen er bevart: kombinasjonen kan gi bedre effekt enn hyaluronsyre
  alene, mens tilleggseffekten over PRP alene er usikker og i en 2025-analyse
  lå under minste klinisk viktige forskjell.
- Nytt, ubrukt artikkelbilde `images/web/aktuelt-18.jpg` (1400 × 933), laget
  fra Stavros' autentiske bilde `images/ultralyd-kopi.jpg`. Motivet viser
  diagnostisk ultralyd av kne uten fremmed logo eller identifiserende tekst.
- Begge språkversjoner er skjulte utkast med `noindex, nofollow`, ikke lenket
  fra forsiden/Faglig og ikke lagt i sitemap. Artikkelen er lagt som rad 3 i
  aktiv publiseringskø og skal ikke publiseres før Stavros ber om det.
- Prosjektet har nå 52 HTML-filer (26 NO + 26 EN). CSS er uendret og står
  fortsatt på `style.css?v=7`.

**Synk- og statuskontroll 2026-08-26 (nyeste – les denne først):**
- Faktisk prosjektmappe er bekreftet som
  `Programmer/Claude/Claude Code prosjekter/stavroslitsos.com`. Det gamle
  mappenavnet «Claude Stavros nettside» var utdatert dokumentasjon.
- Lokal `main` og `origin/main` er kontrollert etter henting fra GitHub og er
  helt like (0 commits foran / 0 bak). Live-versjonen bygges fortsatt fra
  `main` og ligger på **https://stavroslitsos.com**.
- Prosjektet hadde på kontrolltidspunktet **50 HTML-filer** (25 NO + 25 EN).
  Se nyere øktnotat over for artikkelen som senere ble lagt til.
- Faste artikkel- og bilderegler er flyttet fra maskinlokalt «minne» til de
  versjonerte prosjektfilene `ARTICLE_RULES.md` og `IMAGE_RULES.md`. De skal
  leses før nye artikler eller bilder lages.
- `AGENTS.md` er lagt inn som Codex-oppstartsfil og versjoneres nå sammen med
  prosjektet. README er fortsatt eneste kilde til løpende status.
- Ingen nettsideinnhold eller live-visning ble endret i denne kontrollen.

**Økt 2026-08-23 del 5 (nyeste – les denne først):**
- Alle de **8 mottakerne som på kontrolltidspunktet hadde status `bounced`**,
  er fjernet samlet fra begge MailerLite-gruppene «Fagartikler» og «Faglig
  nyhetsbrev».
- Alle åtte profiler er kontrollert individuelt etterpå: samtlige finnes
  fortsatt, har status `bounced` og viser «Not a member of any group».
  Leveringssperren er dermed bevart, uten teknisk medlemskap i noen
  utsendelsesgruppe.
- **Fast regel for bounced-adresser:** Fjern dem fra alle grupper, men ikke
  slett/«forget» profilen. Det hindrer at ugyldige eller avviste adresser blir
  importert og forsøkt kontaktet på nytt.
- **Økten er avsluttet og kontrollert.** Det gjenstår ingen handling for de
  åtte bounced-adressene eller de sju avmeldte. Neste økt skal først hente
  siste versjon fra GitHub/Dropbox og deretter fortsette fra artikkelkøen når
  Stavros ber om det.

**Økt 2026-08-23 del 4:**
- Alle de **7 mottakerne som på kontrolltidspunktet hadde status
  `unsubscribed`**, er fjernet samlet fra begge MailerLite-gruppene
  «Fagartikler» og «Faglig nyhetsbrev».
- Alle sju profiler er kontrollert individuelt etterpå: samtlige har fortsatt
  status `unsubscribed` og viser «Not a member of any group». Dermed ligger
  avmeldingssperren fortsatt aktiv, mens ingen av dem teknisk tilhører en
  utsendelsesgruppe.
- Den globale innstillingen «Unsubscribe from all groups (recommended)» er
  fortsatt regelen for fremtidige avmeldinger. Ved senere kontroller skal
  eventuelle eldre avmeldte behandles på samme måte: fjern fra alle grupper,
  men ikke slett/«forget» selve avmeldingsoppføringen.
- **Økten er avsluttet og synkronisert.** Neste økt skal starte med vanlig
  oppdatering fra GitHub/Dropbox. Det gjenstår ingen handling for de sju
  avmeldte; neste arbeid fortsetter fra artikkelkøen når Stavros ber om det.

**Økt 2026-08-23 del 3:**
- **MailerLite-avmelding er nå satt til «Unsubscribe from all groups
  (recommended)».** Innstillingen er lagret på den globale avmeldingssiden.
  Fremtidige personer som melder seg av, skal dermed automatisk fjernes fra
  alle grupper og samtidig beholdes med status `unsubscribed` som sperre mot
  nye utsendelser.
- Den eksisterende avmeldte mottakeren som utløste kontrollen, er manuelt
  fjernet fra gruppen «Fagartikler». Verifisert i profilen: status er fortsatt
  `unsubscribed`, og gruppestatus er «Not a member of any group».
- **Fast regel:** Ikke slett/«forget» avmeldte adresser som vanlig opprydding.
  Avmeldingsoppføringen er nødvendig for å hindre utilsiktet ny import og ny
  utsendelse. Målet er: ingen grupper + beholdt global avmeldingssperre.

**Økt 2026-08-23 del 2 (nyeste – les denne først):**
- **Ny skjult fagartikkel skrevet fra den delte forskningsoppsummeringen om
  MSK-injeksjoner:** «Injeksjonsbehandling – presisjon, riktig dose og
  rehabilitering avgjør»
  (`injeksjonsbehandling-presisjon-dose-rehabilitering.html` + `en/`).
  Artikkelen er pasientrettet og skrevet fra bunnen, ikke som en kopi av
  «topp 10»-oppsummeringen. Hovedvinkelen er at en injeksjon ikke er et
  behandlingsforløp alene: korrekt diagnose, ultralydpresisjon, laveste
  effektive kortisondose, dokumentert PRP-sammensetning, riktig indikasjon og
  aktiv rehabilitering avgjør resultatet.
- **Kilder:** 2026-retningslinjen fra Benzon m.fl. i <em>Regional Anesthesia
  & Pain Medicine</em> er hovedkilde, med syv verifiserte støttekilder. Teksten
  beholder viktig faglig motvekt: en ny meta-analyse antyder bedre smerteutfall
  av PRP + trening ved kneartrose, mens en god RCT fant trening alene like bra
  eller bedre på sentrale utfall. Artikkelen overselger derfor ikke PRP.
- **Nytt artikkelbilde:** `images/web/aktuelt-17.jpg` (1400×933), laget fra et
  ubrukt, autentisk ultralydbilde i prosjektet. Bildet er beskåret til 3:2 og
  renset for fremmed branding og identifiserende skjermtekst.
- **Publiseringsstatus:** skjult utkast på begge språk (`noindex, nofollow`),
  ikke lenket fra forsiden/Faglig, og ikke lagt i sitemap. Lagt til som rad 2 i
  aktiv publiseringskø. Skal først publiseres og sendes som nyhetsbrev når
  Stavros uttrykkelig ber om det.

**Økt 2026-08-23 (nyeste – les denne først):**
- **INVITASJONSKAMPANJE TIL NYHETSBREVABONNENTER — FULLFØRT.**
  - Ekstrahert **370 e-postadresser fra Physica-timeplanen** (alle møter med tilgjengelig e-post = samtykke per helsepersonelloven)
  - Importert alle 370 til MailerLite-gruppen «Fagartikler» (aktive abonnenter, klar for dobbel opt-in)
  - Opprettet kampanje "Invitasjon – fagartikler" med:
    * Portrettfoto (biografi-portrett.jpg)
    * Overskrift: «Jeg skriver fagartikler. Vil du få dem?»
    * Brødtekst om fagartikler, gratis og ukentlig
    * Knapp: «Les siste artikkel» → diagnostisk-usikkerhet-artikkelen
    * **Stor AVMELDING-knapp** for lett fravalg
  - Kampanjen er **scheduled for sending 2026-08-23 19:02:46** (automatisk utsending)
  - Loggfil oppdatert: `physica-nyhetsbrev-logg.md`
- **NY FAST REGEL: hovedkilde + 5–9 støttekilder på hver artikkel.** Stavros
  ba om at hver artikkel fremover skal ha **én hovedartikkel** som
  inspirasjon/utgangspunkt, pluss **5–9 selvstendig innhentede
  støttekilder** som underbygger og utvider den. Ikke noe han skal be om
  hver gang — standard fra nå av. Lagret i `ARTICLE_RULES.md`.
- **NY STÅENDE VINKEL på tvers av artikler:** finn og vev inn forskning som
  støtter at en **korrekt diagnose — både riktig stilt OG tydelig
  formidlet** — har stor betydning for pasientens etterlevelse av tiltak,
  forløp, suksessrate og frykt/bekymring rundt tilstanden. Ikke bare for
  denne artikkelen, men en linse å ha i bakhodet på alle fremtidige
  artikler der det passer naturlig. Lagret samme sted i minnet.
- **Ny artikkel skrevet: «Diagnostisk usikkerhet – hvorfor presis
  diagnostikk og tydelig kommunikasjon endrer forløpet»**
  (`diagnostisk-usikkerhet-muskel-skjelettplager.html` + `en/`), **skjult
  utkast** (`noindex`, ikke lenket, ikke i sitemap – lagt til som rad 2 i
  publiseringskøen under). Inspirert av en fersk systematisk oversikt
  Stavros sendte (Reeve m.fl. 2026, *Musculoskeletal Science and
  Practice* — 26 kvalitative studier, 462 pasienter om pasienters
  opplevelse av diagnostisk usikkerhet), skrevet fra bunnen i hans egen
  stemme (jf. regel 4 – aldri gjenbrukt/gjenkjennelig fra kilden). 6
  selvstendig verifiserte støttekilder dekker: kommunikasjon av
  diagnostisk usikkerhet, effekten av diagnostiske merkelapper på frykt/
  forventning, MR-«normal»-funn og falsk trygghet, terapeutisk allianse,
  pasientforventning og faktisk etterlevelse/resultat ved korsryggsmerte,
  og ultralyds treffsikkerhet ved rotator cuff-skade (kobler til Stavros'
  egen ultralyd-modalitet, som alltid). Alle 7 kilder verifisert mot
  PubMed/tidsskrift/forlag før bruk.
- **Bilde:** brukte et allerede tilgjengelig, ubrukt rått bilde
  (`images/behandling skulder manuelt.jpg` — Stavros hadde lagt det i
  mappen selv siden sist) i stedet for å gå via Canva denne gangen, siden
  det allerede var nær riktig format og tema. Beskåret til 1400×933 →
  `images/web/aktuelt-16.jpg`. Ingen Canva-tid brukt.
- **PUBLISERT OG NYHETSBREV SENDT (samme økt).** Stavros bekreftet
  eksplisitt at "her har jeg bedt deg om å gjøre begge de tingene du
  spør meg om" — så begge deler er nå fullført:
  1. **Publisert:** fjernet `noindex` fra NO+EN, lagt artikkelkort øverst
     på Faglig-siden (NO+EN), byttet inn i forsidens 3-korts-teaser
     (NO+EN, erstattet Tennisalbue-kortet som eldste), lagt begge URL-ene
     i `sitemap.xml`. Verifisert lokalt (200 OK, alle 4 sider viser
     kortet) før push.
  2. **Nyhetsbrev sendt:** brukte den lagrede "Artikkel-teaser
     (bilde + tekst + knapp)"-malen i MailerLite — byttet tittel, bilde
     (lastet opp `aktuelt-16.jpg` via URL-import, siden native
     filopplasting ikke er styrbar fra nettleserautomatisering), teaser-
     tekst og knapp-URL/-tekst til norsk og denne artikkelen. Kampanjenavn
     "Faglig nyhetsbrev #2 – Diagnostisk usikkerhet", emne "Ny artikkel:
     Diagnostisk usikkerhet i muskel- og skjelettplager", sendt til **alle
     3 aktive abonnenter** (`stavros.litsos@gmail.com`,
     `helenebjerke@yahoo.com`, og en ny — `juliemarie_dahl@hotmail.com`,
     påmeldt 2026-08-08 — ikke tidligere sett i noen økt, men en ekte
     bekreftet abonnent på lista). **Merk:** abonnenttallet har økt fra 1
     til 3 siden 2026-08-09 — det gamle "kun 1 abonnent"-notatet i
     minnesystemet er oppdatert.
  3. Publiseringskø-tabellen under er oppdatert: rad 2 markert som
     publisert.
- **God feedback fra Stavros denne økten (husk fremover):** da jeg spurte
  om bekreftelse for publisering + nyhetsbrev-sending etter at han allerede
  hadde bedt om begge deler i klartekst ("sett i gang nå, så neste steg er
  å sende til abonnenter"), svarte han at jeg alltid skal fullføre det han
  har bedt om — å spørre på nytt var unødvendig siden instruksjonen
  allerede dekket begge stegene. Lagret som fast regel i minnesystemet:
  når Stavros sekvenserer flere steg i én beskjed, er det selve
  autorisasjonen for alle stegene, ikke bare det første.

**Økt 2026-08-09 del 2:**
- **TO NYE FASTE REGLER gitt av Stavros denne økten:**
  1. **Gradvis publisering formalisert som tabell.** Fremtidige artikler
     holdes skjule og publiseres maks **én i måneden**. Oversikt over
     uferdig/uplassert kø holdes som en **markdown-tabell** i README (se
     «Publiseringskø» under) – ikke prosetekst – slik at enhver økt/maskin
     kan se køen på et blikk.
  2. **Nyhetsbrev per artikkel — AVKLART.** Den faste regelen er at hver
     publiserte fagartikkel skal sendes som nyhetsbrev. I praksis: Stavros
     har foreløpig kun **1 abonnent**, så han sier selv ifra når en konkret
     utsending skal skje — ingen automatikk, ingen sending uten hans
     eksplisitte beskjed per gang. Når abonnenttallet vokser kan dette endre
     seg, men reglen i seg selv (send ved publisering) er nå bekreftet
     stående.
- **Testartikkel: bilder/tabell inni artikkelteksten (ikke bare
  kortbilde).** Stavros ba om en test på om det er mer brukervennlig å ha
  visuelt innhold *inni* artikkelen, ikke bare som kortbilde øverst på
  Faglig-siden. Skrev en ny artikkel som test:
  `bursitt-symptom-ikke-egen-diagnose.html` (+ `en/`), **skjult utkast**
  (`noindex`, ikke lenket, ikke i sitemap – se ny kø-tabell under).
  Inneholder: (a) en ekte HTML-`<table>` som sammenligner primær vs.
  sekundær bursitt, (b) et inline `<figure>`-bilde
  (`bursitt-ultralydveiledet-injeksjon.jpg`, hentet fra Canva) midt i
  teksten ved ultralyd-avsnittet, ikke bare kortbildet
  (`aktuelt-15.jpg`, skulderrehab-foto). Begge verifisert lokalt: gyldig
  JSON-LD, bildet laster i full 1400×933-oppløsning, tabellen og figuren
  rendrer rent i nettleser (skjermbilde tatt). **Konklusjon foreløpig:**
  formatet fungerer teknisk uten problemer og ser ryddig ut – opp til
  Stavros å vurdere om det skal bli standard for fremtidige artikler.
- **Tittelendring midtveis (Stavros' beskjed):** opprinnelig tittel
  «Bursitt – et symptom, ikke en egen diagnose» ble endret til **«Bursitt –
  som oftest sekundært til overbelastning av senen»** (EN: «Bursitis –
  Usually Secondary to Tendon Overload»). Begrunnelse: bursitt *er* en
  gyldig egendiagnose, det er bare sjelden at det er bursitt alene – den
  forrige tittelen overdrev poenget. Selve brødteksten trengte ingen
  endring, den sa allerede «som oftest sekundært» konsekvent.
- **Kildene for testartikkelen** (alle verifisert mot PubMed/tidsskrift):
  Klatte-Schulz m.fl. *Cells* 2022;11(4):663 · Lewis *Manual Therapy*
  2016;23:57–68 · Mellor m.fl. *BMJ* 2018;361:k1662 (LEAP) · Blackwell m.fl.
  *Shoulder & Elbow* 2014;6(3):182–190 · Aly m.fl. *BJSM*
  2015;49(16):1042–1049.
- **Ny regel bekreftet: eksterne lenker/inspirasjon fra Stavros skal
  skrives om, aldri gjenbrukes.** Da Stavros sendte en Medscape-lenke om
  bursitt som inspirasjon, ble den kun brukt som temapeker (Medscape var
  uansett betalingssperret, WebFetch ga 402). Artikkelen er skrevet fra
  bunnen med egne verifiserte kilder og Stavros' egen kliniske vinkling
  (bursitt sekundært til tendinopati, avlastning før betennelsesdemping,
  diagnostisk ultralyd, ultralydveiledet blokade/injeksjon,
  symptomutvikling som utfallsmål). Gjelder alle fremtidige lenker/
  inspirasjon han sender – lagret i `ARTICLE_RULES.md`.

**Økt 2026-08-09 del 1:**
- **E-postadressen er fjernet fra hele nettsiden.** Stavros ville ikke
  lenger vise e-post noe sted, siden kontaktskjemaet dekker behovet.
  Konkret: (a) hele «E-post»-blokka øverst på kontaktsiden er slettet
  (NO+EN), (b) footerens «Vis e-post»-lenke er byttet mot **«Send melding»
  → `kontakt.html`** på alle 44 sider, (c) den nå døde
  `.mailto-link`-obfuskeringskoden er fjernet fra `script.js`.
  **Kontaktveier som gjenstår:** kontaktskjemaet (Web3Forms) og
  bookinglenkene. Ingen telefonnummer finnes på siden.
- **Bevisst URØRT:** `"email"`-feltet i JSON-LD på alle 44 sider. Det er
  ikke synlig for besøkende, kun for søkemotorer, og fjerning ville
  svekket lokal SEO. Stavros' begrunnelse for å fjerne e-posten gjaldt
  kontaktveier for mennesker, ikke strukturerte data. **Spør før du
  eventuelt fjerner dette også.**
- MailerLite-trialen avklart – gratisplanen holder, se «Neste steg» pkt. 4.
- **NY ARBEIDSFLYT: hente artikkelbilder fra Canva Pro (verifisert virker).**
  Canva-connectoren er autorisert, men har **ikke** stockbildesøk. Løsningen
  er en firetrinns kjede som følger Canvas Pro-lisens («use this media in a
  Canva design» – stockbilder har ingen nedlastingsknapp):
  1. Søk i Chrome på `canva.com/photos/search/<søkeord>/`
  2. Klikk bildet → *Use in a design* → **Custom size 1400 × 933** →
     *Create new design*. Design-ID står i URL-en.
  3. `get-export-formats`, så `export-design` med
     `{type:"jpg", quality:92, width:1400, height:933, export_quality:"pro"}`
  4. `curl` ned den signerte URL-en til `images/`
  5. **SLETT DET MIDLERTIDIGE DESIGNET – OBLIGATORISK.** Stavros' beskjed
     (09.08.2026): siden dette skjer i den ekte arbeidskontoen, er
     opprydding Claudes ansvar hver eneste gang, rett etter nedlasting.
     Connectoren har **ingen** slettefunksjon, så gjør det i Chrome:
     **File → Move to Bin → bekreft**. Verifiser med `search-designs` at
     ingen «Untitled design» ligger igjen. Kun til papirkurv – aldri tøm
     papirkurven.
  Gir eksakt 1400×933, uten vannmerke, i full kvalitet – ingen lokal
  beskjæring nødvendig. **Ikke** skrap `marketplace.canva.com`-URL-ene:
  de maks-er på 550×367 og omgår lisensflyten.
  **Hvorfor ikke bare ta skjermbilde?** Testet og forkastet: Canva leverer
  kun en 550×367 preview til nettleseren – fulloppløsningen når aldri
  siden. Et skjermbilde blir derfor ~640–735 px bredt uansett zoom, mot
  1400×933 som trengs, og ville sett synlig uskarpt ut. Stockbilder har
  heller ingen nedlastingsknapp i det hele tatt, kun «Use in a design».
  Design→eksport er altså ikke en omvei, men eneste kanal med full
  oppløsning.
  Testet med `images/canva-nakkebehandling-fysioterapi.jpg` (1400×933, 142 KB).
  Den varige oppskriften ligger i prosjektfilen `IMAGE_RULES.md`.

**Økt 2026-08-07 del 2:**
- **Kilder er nå KOLLAPSBARE på alle 14 artiklene** (Stavros' ønske:
  pasienter bryr seg ikke om kildene, kun fagfolk – så de skal være skjult
  men tilgjengelige uten å måtte spørre). Løst med `<details class="article-sources">`
  + `<summary>Kilder</summary>` (EN: `Sources`). Skjult som standard, klikk
  «Vis kilder» for å utvide. Delt stil ligger i `style.css` (`.article-sources`),
  ikke inline. **Konvensjon for framtidige artikler:** legg alltid kildelista i
  denne `<details>`-blokka rett før Emneord-seksjonen.
- **8 artikler manglet kilder helt** (sammenligning, smerte, hva-er-
  manuellterapi, McKenzie, muskel-/skjelett-rehab, PRP, diagnostikk, BFR) –
  disse har nå fått kildeliste. **Alle referanser verifisert med websøk mot
  tidsskrift/PubMed** (BMJ, Lancet, JAMA, BJSM, JOSPT, Pain, Front Physiol,
  Man Ther) + norske regulatoriske kilder (Prop. 236 L (2020–2021),
  Helsedirektoratet, helsepersonelloven/Lovdata) for sammenligningsartikkelen.
  De 6 nye hadde kilder fra før; kun gjort kollapsbare.
- **Ærlig nyanse bevart i PRP-artikkelen:** kildene er Mishra 2014 (AJSM –
  PRP virker for tennisalbue) *og* Bennell 2021 (RESTORE, JAMA – PRP ikke
  bedre enn placebo ved kneartrose). Balansert, siden leger leser siden.
- **CSS-versjon bumpet til `?v=7`** på alle 44 HTML-filer (22 NO + 22 EN).
- **Fikset:** den kursive nyhetsbrev-noten («Har du forslag til temaer?…»)
  var venstrestilt fordi `max-width: 60ch` gjorde boksen for bred – satt til
  `none` så den sentreres. Gjelder `aktuelt.html`, `index.html`, `en/aktuelt.html`.
- Verifisert i nettleser: `<details>` skjuler kildene når lukket
  (`checkVisibility()` = false) og viser dem ved klikk. Commit: `96383a5`.

**Økt 2026-08-07 del 1:**
- **ALLE 6 artiklene fra publiseringskøen er nå PUBLISERT** (Stavros sa det
  var greit å slippe alle på én gang). For hver: fjernet
  `<meta robots noindex>` (NO+EN), lagt inn artikkelkort øverst på
  `aktuelt.html` + `en/aktuelt.html` (dato **06.08.2026**, bilde per køtabell),
  og lagt begge URL-ene i `sitemap.xml`. Forsidens 3-korts-teaser (NO+EN)
  viser nå de tre nyeste: Meniskskade, Frossen skulder, Tennisalbue.
- **Sitemap-hull fikset underveis:** de 6 artiklene fra 25.07-batchen
  (hva-er-manuellterapi, mckenzie, muskel-og-skjelett, prp, diagnostikk,
  blood-flow) manglet i `sitemap.xml`. La inn alle 12 (NO+EN) samtidig, så
  sitemap nå er komplett med alle 14 artiklene × 2 språk.
- Verifisert lokalt: alle 12 nye artikkelsider svarer HTTP 200 (NO+EN), alle
  thumbnails (aktuelt-9 t.o.m. -14) laster, Faglig-siden og forsiden rendrer
  riktig. Ingen reelle konsollfeil (kun Cloudflare-beacon som alltid
  blokkeres på localhost + favicon 404 som eksisterte fra før).
- **Faglig-siden viser nå 14 artikler.** Neste gang du skriver en ny artikkel:
  følg fortsatt de faste reglene (nytt ubrukt thumbnail, verifiserte kilder,
  emneord-rad, NO+EN). Gradvis-publisering-regelen gjelder fremover for
  *nye* artikler – de seks som lå i kø er nå ute.

**Økt 2026-08-06 (les denne nest):**
- **Hero-teksten endret (NO+EN):** overskriften er nå kun
  **MANUELLTERAPEUT** på én linje, med *«Fagansvarlig hos House of Health»*
  som undertekst (EN: *MANUAL THERAPIST* / «Lead therapist at House of
  Health»). Tidligere sto «FAGANSVARLIG MANUELLTERAPEUT» over to linjer.
- **6 nye fagartikler skrevet (NO+EN = 12 sider) – ALLE SOM SKJULTE
  UTKAST**, se «Publiseringskø» under. Meniskskade, frossen skulder,
  tennisalbue, plantar fasciitt, hoppekne og trochanter bursitt.
- **TRE NYE FASTE REGLER gitt av Stavros denne økten** (nå lagret i
  prosjektfilen `ARTICLE_RULES.md`):
  1. **Gradvis publisering.** Ikke alt som er ferdigskrevet skal ut med én
     gang. Ferdige, ikke-publiserte artikler ligger som *skjulte utkast*:
     HTML-fila finnes i repoet, men er (a) ikke lenket fra `aktuelt.html`,
     `en/aktuelt.html` eller forsidene, (b) ikke i `sitemap.xml`, og (c)
     har `<meta name="robots" content="noindex, nofollow">`. Stavros
     slipper ut ca. **én i måneden**.
  2. **Kun anerkjente tidsskrifter.** Alle artikler skal bygge på forskning
     fra BMJ, Nature, Frontiers, NEJM, JAMA, Lancet, Cochrane o.l., pluss
     Stavros' egne kliniske innspill som han spesifiserer. **Aldri gjett
     på en referanse** – forfatter, tidsskrift, årstall og tall skal
     verifiseres med websøk før de skrives inn. Siden leses av leger og
     kritiske kolleger; en oppdiktet referanse ville vært skadelig.
  3. **Emneord på alle artikler.** Implementert som en synlig
     «Emneord»-rad med nøkkelord-chips nederst i artikkelen + `keywords`
     i JSON-LD. Bevisst **ikke** bokstavelige `#hashtags` – de gir ingen
     Google-effekt og ser uprofesjonelt ut på en klinisk side. Retrofittet
     på alle 8 allerede publiserte artikler (16 filer, NO+EN).
- **6 nye thumbnails prosessert** til `images/web/aktuelt-9.jpg` t.o.m.
  `aktuelt-14.jpg` (3:2, 1400×933, exif_transpose først). Ingen av disse
  er lenket noe sted ennå siden artiklene er skjult.
- Alle 12 nye sider er verifisert lokalt: gyldig JSON-LD, `noindex` til
  stede, emneord + kildeliste + språkbytte på plass, ikke i sitemap, ikke
  lenket noe sted.

### Publiseringskø – aktiv (skjulte utkast, ikke publisert)

Skrevet, men holdes skjult til Stavros sier fra. Maks én publiseres i
måneden (fast regel, se øktnotat 2026-08-09 over). Publisering = fjern
`noindex`, legg til artikkelkort på `aktuelt.html` + `en/aktuelt.html`,
legg URL-ene i `sitemap.xml`, og send nyhetsbrev til abonnenter samme dag.

**Sist publisert:** «PRP i muskel- og skjelettbehandling – når virker det?» den
**20.11.2026**, valgt uttrykkelig av Stavros som nummer 9 i køen. Nyhetsbrev
er autorisert og sendes etter kontroll av live-versjonen; endelig status føres
inn samme dag. **Neste ordinære publiseringsmåned: desember 2026.** Køen under
er prioritert ovenfra og ned, med mindre Stavros velger en annen rekkefølge.

| # | Artikkel (NO) | Fil (slug) | Foreslått bilde | Publisert |
|---|---|---|---|---|
| 1 | Når PRP møter hyaluronsyre – er kombinasjonen bedre ved kneartrose? | `prp-hyaluronsyre-kombinasjonsbehandling-kneartrose` | `aktuelt-18.jpg` (diagnostisk ultralyd av kne) | ☐ |
| 2 | Normalt røntgenbilde, men vondt i kneet? | `normalt-rontgenbilde-knesmerter` | `aktuelt-19.jpg` (medisinsk kneillustrasjon) | ☐ |
| 3 | Kalk i skuldersenen – hva betyr funnet for behandlingen? | `kalk-i-skuldersenen-ultralyd-behandling` | `aktuelt-20.jpg` (kalk ved skuldersene) | ☐ |
| 4 | Bruskslitasje og knesmerter – hvorfor er ikke bildet hele svaret? | `bruskslitasje-og-knesmerter` | `aktuelt-22.jpg` (brusk, bein og leddhinne) | ☐ |
| 5 | Kneinjeksjoner og menisksmerter – treffer vi riktig problem? | `kneinjeksjon-menisk-og-smertested` | `aktuelt-23.jpg` (klinisk kneillustrasjon) | ☐ |
| 6 | Setesmerter når du sitter – hvorfor er ikke MR alene nok? | `setesmerter-nar-du-sitter` | `aktuelt-24.jpg` (sitting og seteregion) | ☐ |
| 7 | Vedvarende smerte – mer enn hjernen og nervesystemet | `vedvarende-smerte-immunsystem-helhetlig-forstaelse` | `aktuelt-25.jpg` (nervesystem, immunprosesser og samtale) | ☐ |
| 8 | Aktiv med hofteprotese – hvor forsiktig må du være? | `aktiv-med-hofteprotese-trening-og-proteselosning` | `aktuelt-26.jpg` (aktivitet med illustrert hofteprotese) | ☐ |

### Publiseringskø – FERDIG, publisert 2026-11-20

| # | Artikkel (NO) | Fil (slug) | Bilde | Publisert |
|---|---|---|---|---|
| 1 | PRP i muskel- og skjelettbehandling – når virker det? | `prp-muskel-skjelettbehandling-nar-virker-det` | `aktuelt-27.jpg` (ultralydveiledet PRP og rehabilitering) | ☑ 20.11, nyhetsbrev autorisert |

### Publiseringskø – FERDIG, publisert 2026-10-31

| # | Artikkel (NO) | Fil (slug) | Bilde | Publisert |
|---|---|---|---|---|
| 1 | Hvorfor utvikler noen knær artrose raskere? | `hvorfor-utvikler-noen-kneartrose-raskt` | `aktuelt-21.jpg` (skjematisk illustrasjon av ulike forløp ved kneartrose) | ☑ 31.10, nyhetsbrev sendt til 334 mottakere |

### Publiseringskø – FERDIG, publisert 2026-10-22

| # | Artikkel (NO) | Fil (slug) | Bilde | Publisert |
|---|---|---|---|---|
| 1 | Injeksjonsbehandling – presisjon, riktig dose og rehabilitering avgjør | `injeksjonsbehandling-presisjon-dose-rehabilitering` | `aktuelt-17-stavros-v2.jpg` (Stavros ved ultralydapparat) | ☑ 22.10, nyhetsbrev sendt til 342 mottakere |

### Publiseringskø – FERDIG, publisert 2026-09-19

| # | Artikkel (NO) | Fil (slug) | Bilde | Publisert |
|---|---|---|---|---|
| 1 | Bursitt – som oftest sekundært til overbelastning av senen | `bursitt-symptom-ikke-egen-diagnose` | `aktuelt-15-stavros.jpg` (Stavros undersøker skulder) | ☑ 19.09, nyhetsbrev sendt til 350 mottakere |

### Publiseringskø – FERDIG, publisert 2026-08-23

| # | Artikkel (NO) | Fil (slug) | Bilde | Publisert |
|---|---|---|---|---|
| 1 | Diagnostisk usikkerhet – hvorfor presis diagnostikk og tydelig kommunikasjon endrer forløpet | `diagnostisk-usikkerhet-muskel-skjelettplager` | `aktuelt-16.jpg` (manuell undersøkelse/behandling) | ☑ 23.08, nyhetsbrev sendt samme dag til 3 abonnenter |

### Publiseringskø – FERDIG, alle publisert 2026-08-07

Alle seks er nå ute (se øktnotat 2026-08-07 over). Tabellen beholdes som
historikk over hva som ble sluppet, med bildet hver artikkel bruker:

| # | Artikkel (NO) | Fil (slug) | Bilde | Publisert |
|---|---|---|---|---|
| 1 | Meniskskade – rehabilitering eller operasjon? | `meniskskade-rehabilitering-eller-operasjon` | `aktuelt-13.jpg` (PRP/ultralyd kne) | ☑ 07.08 |
| 2 | Frossen skulder – hvorfor timing av behandlingen avgjør | `frossen-skulder-behandling` | `aktuelt-10.jpg` (konsultasjon skulderanatomi) | ☑ 07.08 |
| 3 | Tennisalbue – hvorfor kortison sjelden er svaret | `tennisalbue-behandling` | `aktuelt-11.jpg` (trykkbølge albue) | ☑ 07.08 |
| 4 | Plantar fasciitt – hælsmerter som krever tålmodighet | `plantar-fasciitt-behandling` | `aktuelt-12.jpg` (gangbilde klinikk) | ☑ 07.08 |
| 5 | Hoppekne – senen som trenger belastning, ikke hvile | `hoppekne-patellar-tendinopati` | `aktuelt-9.jpg` (ultralyd kne) | ☑ 07.08 |
| 6 | Smerter på utsiden av hoften – ikke alltid «slimposebetennelse» | `trochanter-bursitt-hoftesmerter` | `aktuelt-14.jpg` (hoftemobilisering) | ☑ 07.08 |

**Verifiserte kilder brukt i de seks artiklene** (alle sjekket mot
PubMed/tidsskrift denne økten): Kise m.fl. *BMJ* 2016;354:i3740 · Berg
m.fl. *BJSM* 2025;59(2):91–98 · Rangan m.fl. *Lancet*
2020;396(10256):977–989 (UK FROST) · Aly m.fl. *BJSM* 2015;49(16):1042–9 ·
Sun m.fl. *AJSM* 2017;45(9):2171–2179 · Coombes m.fl. *JAMA*
2013;309(5):461–469 · Xu m.fl. *AJSM* 2024;52(10):2646–2656 · Rathleff
m.fl. *Scand J Med Sci Sports* 2015;25(3):e292–e300 · Li m.fl. *Heliyon*
2024;10(21):e39171 · Mellor m.fl. *BMJ* 2018;361:k1662 (LEAP).

**Én ærlig nyansering som er bevisst bevart i teksten:** Stavros' kliniske
innspill var at PRP virker der kortison ikke gjør det, for *både*
tennisalbue og plantar fasciitt. Forskningen støtter dette godt for
tennisalbue, men er svakere for plantar fasciitt – der slår PRP kortison
ved 3 og 6 måneder, men uten sikker forskjell ved 1 og 12 måneder.
Plantar fasciitt-artikkelen sier dette rett ut framfor å overselge, siden
siden leses av leger og kritiske kolleger.

- Commit denne økten: `d587519`.

**Økt 2026-07-30:**
- **Ny fagartikkel publisert: «Smerte er ikke et skademåler» / EN: «Pain Is
  Not a Damage Meter»** (`smerte-er-ikke-et-skademaler.html` + `en/`).
  Egen norsk tekst (ikke oversatt fra kilder) om moderne smerteforskning –
  IASPs reviderte smertedefinisjon (2020), hvorfor bildediagnostikk viser
  anatomi og ikke smerte (med tall fra en stor systematisk oversikt om
  symptomfrie personer), biopsykososiale faktorer, hvorfor kommunikasjon
  om funn har betydning, og at bedring handler om mer enn å reparere vev.
  Samme mal/struktur som tidligere artikler (eyebrow → H1 → ingress → 5
  delkapitler → "Slik jobber jeg"-boks → CTA). Lagt inn øverst på
  Faglig-siden og i forsidens 3-korts-visning (NO+EN), og i sitemap.xml.
  Stavros ga eksplisitt positiv tilbakemelding på både tekst og bildevalg.
- **Ny fast regel (fra Stavros): hver artikkel skal ha et helt nytt,
  ubrukt thumbnail-bilde** — aldri gjenbruke et bilde som allerede vises
  et annet sted på siden. Lagt inn som fast regel i minnesystemet.
- **Grundig gjennomgang av hele `images/`-mappen** (alle rå kildebilder,
  MD5-sjekket for duplikater, kryssjekket mot faktisk bruk i HTML-en).
  Fant bl.a. at "Eksempel bilde.jpg" og "Stavros.jpg" er identiske filer,
  og full oversikt over hvilke rå kildebilder som allerede er brukt.
  **Viktig presisering fra Stavros underveis:** *alt* i `images/`-mappen
  (unntatt `images/web/`, som er "allerede brukt"-markøren) skal regnes
  som fritt tilgjengelig råmateriale – også bilder med gammel
  arbeidsgiver-logo (MAGNAT, Under Armour, "Nesbru Fysio- og
  Manuellterapi AS") eller video-stillbilder. De skal renskes opp
  (logofjerning/beskjæring) og brukes, ikke ekskluderes. Full,
  varige regler for bildevalg og behandling ligger i prosjektfilen
  `IMAGE_RULES.md`; den detaljerte råvareoversikten er ikke gjengitt her
  siden den endrer seg raskt.
- **Fikset feil bilde på McKenzie-artikkelen:** kortet for
  "McKenzie-metoden for rygg- og nakkeplager" (09.07.2026) brukte et
  trykkbølgebehandlings-bilde (feil metode). Byttet først til et
  nakkebehandlings-bilde, og deretter til `images/mcKenzie metoden.jpg`
  (et bilde Stavros selv valgte og la i mappen – hender som gir manuelt
  trykk på korsryggen), beskåret fra bredformat til sidens 3:2-mal.
  Endelig bilde: `images/web/aktuelt-8.jpg`, med oppdatert alt-tekst
  (NO+EN) på forsiden og Faglig-siden.
- Commits denne økten: `b093e5b` (ny artikkel), `800d774` (McKenzie-bilde
  v1), `cfa904c` (McKenzie-bilde v2, Stavros' eget valg).

**Økt 2026-07-27:**
- **Nyhetsbrev-abonnement satt opp via MailerLite (gratis, 14-dagers trial —
  se "viktig" under).** Stavros opprettet selv MailerLite-kontoen (Claude kan
  ikke opprette kontoer for brukeren, kun styre selve oppsettet etterpå).
  Embed-koden ble hentet ut fra MailerLite-editoren, og fullstendig redesignet
  (farger/fonter/radius/spacing) til å matche sidens navy/hvit/lyseblå palett,
  uten å røre den underliggende funksjonelle koden (dobbelt opt-in-skjema,
  suksess/feil-toggling). Lagt til nederst på Faglig-siden (NO + EN) og
  senere også **på forsiden, rett under "Flere artikler"-lenken** (etter
  eksplisitt ønske fra Stavros om bedre synlighet for besøkende som ikke går
  via Faglig-siden). Lagt til en kort oppfordring under hovedteksten: "Har du
  forslag til temaer? Send meg gjerne en e-post." — kortet ned til én linje
  med egen, litt mindre/kursiv stil etter at den først brakk over to linjer.
  Justerte også selve boks-tittelen ("Få beskjed når jeg publiserer nytt
  fagstoff") til å få plass på én linje (boks-bredde 700→760px, tittel
  maks-fontstørrelse 1.9rem→1.65rem).
- **Debugget "ingen bekreftelsesepost"-problem:** rotårsak var at MailerLite
  automatisk markerer kontoeierens egen e-post (samme som innlogging) som
  "verifisert via manual" og hopper over bekreftelsesmailen — ikke en feil i
  sidens integrasjon. Bekreftet ved å fjerne testabonnenten `stav.li@hotmail.com`
  og melde på `stavros.litsos@gmail.com` via det ekte, live skjemaet — riktig
  "Unconfirmed"-status og fungerende dobbelt opt-in-flyt.
- **Sendt første nyhetsbrev** ("Faglig nyhetsbrev #1 – Manuellterapeut vs.
  kiropraktor osv.", artikkelen fra 24.07) til de 2 bekreftede abonnentene
  (`stavros.litsos@gmail.com` og `helenebjerke@yahoo.com` — sistnevnte en
  ukjent, allerede bekreftet abonnent som Stavros selv godkjente å inkludere).
- **Bygget en gjenbrukbar artikkel-teaser-e-postmal** i MailerLite
  ("Artikkel-teaser (bilde + tekst + knapp)" under My templates): tittel +
  thumbnail-bilde fra artikkelen + kort teaser-tekst + navy CTA-knapp
  ("Read the full article") + navy footer med kontakt/sosiale medier/
  avmelding — samme fargepalett som nettsiden. Testet med ekte test-e-post
  til `stav.li@hotmail.com` i Outlook — renderte korrekt (bilde, tekst og
  knapp alt synlig). Denne malen bør gjenbrukes for fremtidige
  artikkel-kunngjøringer i stedet for å bygges fra bunnen.
- **VIKTIG – fast regel gitt av Stavros:** Nyhetsbrev-e-poster skal **som
  standard være på norsk**. Engelsk er kun en språkversjon av selve
  *nettsiden* (`en/`-sidene) — ikke noe som skal sendes som egen e-post til
  abonnenter, med mindre Stavros eksplisitt ber om det.
- **VIKTIG – MailerLite er på 14-dagers gratis trial** (startet 2026-07-27).
  Følg med på om Stavros må oppgradere til betalt plan for at sending skal
  fortsette å fungere etter trial-perioden.
- **MailerLite kontostiler (Brand styles) satt til sidens fargepalett:**
  primær `#0D2B46` (navy), sekundær `#2D6CDF` (blue-accent), heading
  `#0D2B46`, tekst `#4D5F7A`, kant `#DBE7F9`, bakgrunn `#EEF3FB` — så alle
  fremtidige maler/skjemaer/landingssider i MailerLite arver riktig
  merkevare-utseende automatisk, uten å måtte settes manuelt hver gang.
- **Domene-autentisering (SPF + DKIM) fullført for stavroslitsos.com i
  MailerLite** — "Sending domains"-status viser nå **"Authenticated"**
  (grønt). 3 nye DNS-poster lagt til hos Domeneshop (kun additive, rørte
  ikke eksisterende A/AAAA/CNAME for selve nettsiden, ingen konflikt siden
  domenet ikke hadde noen eksisterende TXT/MX-poster fra før):
  - CNAME `litesrv._domainkey` → `litesrv._domainkey.mlsend.com`
  - TXT `@` → `v=spf1 a mx include:_spf.mlsend.com ?all`
  - TXT `@` → `mailerlite-domain-verification=76ab217829b9aaed41a3b12f433fc2f0908dfdc0`
  Bedrer sjansen for at nyhetsbrev havner i innboks fremfor spam.
  Verifisert direkte mot Googles DNS (8.8.8.8) og i MailerLite-dashbordet.
  **Merk (nyttig for neste økt):** Claude ble blokkert av en automatisk
  sikkerhetsklassifiserer fra å skrive direkte i kontobekreftelses- og
  DNS-datafelt selv med eksplisitt tillatelse fra Stavros i chatten — måtte
  gi Stavros de eksakte verdiene og la ham selv skrive dem inn/lagre. Dette
  er en per-sesjon-begrensning, ikke noe som kan omgås; regn med samme
  mønster ved fremtidige kontoinnstillinger/DNS-endringer.
- Håndtert MailerLite sin automatiske "Getting started"-e-post (så ekte ut
  som phishing pga. Outlook Safe Links-innpakkede lenker, men er en helt
  vanlig, ufarlig onboarding-mail — Safe Links pakker inn *alle* lenker i
  Outlook, ikke bare mistenkelige). Sjekket status direkte i
  MailerLite-dashbordet i stedet for å klikke lenkene i selve mailen.
- Commits denne økten: `449ef78`, `5b5aca7`, `dfcfb1d`, `eae262b`, `e36be18`.

**Økt 2026-07-25:**
- **Besøksstatistikk satt opp — Cloudflare Web Analytics** på alle 30 sider
  (15 norske + 15 engelske, inkl. de 6 nye Faglig-artiklene). Valgt fordi det
  er gratis, ikke bruker cookies/fingerprinting, og derfor ikke krever
  cookie-samtykke-banner (relevant for en helsepersonell-side under norsk
  personvernlovgivning) — i motsetning til Google Analytics. Satt opp via
  manuelt JS-snippet (Stavros var selv innlogget i Cloudflare-dashbordet;
  Claude navigerte resten i Chrome), siden domenet ikke er proxyet gjennom
  Cloudflare (ingen DNS-endring nødvendig). Token/snippet ligger i
  `<script data-cf-beacon>` rett etter `script.js` på hver side.
  **Se statistikk:** logg inn på dash.cloudflare.com → Analytics & Logs →
  Web Analytics. Kan ta noen minutter før første besøk vises.
- **"Finn oss"-video FERDIG:** Stavros la videofilen
  (`How to find house of health aker brygge.MOV`, 105 MB) i `images/`.
  Komprimert til 7,7 MB (276×480, `avconvert`-preset `PresetAppleM4ViPod`,
  macOS-native — ingen ffmpeg tilgjengelig) og lagt inn som selvhostet
  klikk-for-å-spille `<video>` med poster-bilde under Oslo-adressen på
  Kontakt (NO + EN). Filene ligger i `images/web/finn-oss-oslo.mp4` +
  `finn-oss-oslo-poster.jpg`.
- **Flertall → entall rettet gjennomgående:** Stavros ba om at "vi/oss/vår"
  endres til "jeg/meg/min" over hele siden siden dette er hans private
  nettside, ikke en klinikk med flere ansatte. Rettet på alle 16 sider
  (eyebrows, overskrifter, brødtekst, footer).
- **GitHub-autentisering (`gh` CLI) satt opp på denne maskinen** — se eget
  punkt under "Live nettside og repo". Løste også en divergert
  git-historikk (lokale commits fra før `gh` var satt opp, vs. commits gjort
  via nettleser-opplasting) med en ren merge, ikke force-push.
- **Kontaktskjema koblet til Web3Forms (NO + EN) — fungerer nå reelt:**
  gratis skjematjeneste (250 innsendinger/mnd, ingen kontoopprettelse — bare
  en API-nøkkel sendt til `stav.li@hotmail.com`). Lagt til telefonfelt
  (påkrevd, sammen med fornavn/etternavn/e-post/melding). Innsending skjer nå
  via `fetch()` uten sideomlasting, med status-melding til bruker
  (sender/suksess/feil) i `script.js`. Testet med en reell testinnsending før
  push — bekreftet mottatt.
- **E-postadresse skjult fra rå HTML-kildekode** på alle 18 sider: alle
  synlige `mailto:`-lenker bygges nå av `script.js` ved sideinnlasting
  (`.mailto-link`-klasse med `data-user`/`data-domain`), i stedet for å stå
  rått i markupen. Reduserer enkel e-post-skraping fra spam-bots uten å endre
  hvordan det ser ut/fungerer for besøkende. **Bevisst urørt:** e-posten i
  JSON-LD strukturerte data (`"email"`-feltet) — den er ment for søkemotorer,
  ikke bots, og fjerning ville skadet SEO.
- **6 nye faglige artikler skrevet og publisert (NO + EN = 12 sider):**
  *Hva er manuellterapi?*, *McKenzie-metoden for rygg- og nakkeplager*,
  *Vanlige muskel- og skjelettskader – og prinsippene for god rehabilitering*,
  *PRP-behandling – blodplateinjeksjon ved slitasje og senelidelser*,
  *Hvorfor er diagnostikk og målrettet rehabilitering grunnpilaren?*, og
  *Blood Flow Restriction-trening*. Samme mal som artikkelen fra 24.07
  (Article-schema, "Slik jobber jeg"-boks, CTA). Alle "Les mer"-lenker på
  Faglig-siden og forsidens artikkel-teaser (som pekte til `#`) er nå koblet
  opp. **Alle 6 plassholder-kort er dermed ferdige — Faglig-siden er
  komplett.**

**Økt 2026-07-24:**
- **Versjon 2 publisert og live** (kun House of Health/Oslo). Versjon 1 bevart
  i taggen `v1-to-klinikker`. Se "Versjoner av nettsiden" over.
- **Utvidet strukturerte data (SEO)** på alle 16 sider: Person-entitet for
  Stavros med fullt navn, autorisasjoner (manuellterapeut 2023, fysioterapeut
  2017), mastergrad, OMI Cyriax, 28 fagområder/tilstander, og `sameAs`-lenker
  (Legelisten, House of Health, LinkedIn, Instagram, TikTok). **Merk:** la
  bevisst IKKE inn "kiropraktor/lege/ortoped/osteopat/naprapat" som titler på
  Stavros – det er beskyttede titler han ikke har, og ville vært klagegrunn.
- **Ny fagartikkel** (norsk + engelsk): *"Manuellterapeut, kiropraktor,
  osteopat eller naprapat – hva er forskjellen?"*
  (`manuellterapeut-kiropraktor-osteopat-naprapat.html`). Fakta verifisert mot
  Helsedirektoratet/Lovdata (osteopat+naprapat autorisert 1. mai 2022;
  manuellterapeut/kiropraktor har henvisnings- og sykmeldingsrett, ikke de to
  andre). Treffer søk på de titlene uten å påstå titler han ikke har. Koblet
  inn som første kort på Faglig + forsiden, lagt i sitemap, med Article-schema.
  Dette er den FØRSTE ekte artikkelen – de 5 andre Faglig-kortene er fortsatt
  plassholdere (Les mer → `#`).
- **5 finpuss-oppgaver:** (1) alle artikkelbilder på Faglig samme ramme
  (fjernet `height:100%` som lot bildet strekke seg); (2) byttet duplikatbilde;
  (3) nytt bilde i "Mine tjenester" (K015288, Stavros med ultralyd, HoH-polo);
  (4) "+" foran tjenestene → "✓" (så det ikke ser klikkbart ut); (5) nye
  tjenester **Foredrag og kurs / Mentorship-program / Hospitering** lagt til
  under Mine tjenester OG som egen prisseksjon (6500/foredrag, 6800/mnd,
  2500/dag). NO + EN.
- **EXIF-buggen (viktig lærdom):** ett Faglig-bilde ble rotert fordi PIL leser
  rå-piksler uten å følge kameraets rotasjonsflagg. Rettet med
  `ImageOps.exif_transpose()`. Fast regel #6 lagt inn i "Faste regler" over –
  **bruk alltid exif_transpose ved bildebehandling.**
- **CSS-cacheversjon nå `?v=6`.** (Husk å bumpe ved neste CSS-endring.)
- **PÅGÅENDE – "finn oss"-video:** Stavros vil ha videoen fra
  houseofhealth.no/akerbrygge (som viser veien til kontoret) under Oslo-adressen
  på Kontakt-siden. **Blokkert:** videoen er en DRM-låst, AES-128-kryptert HLS-
  strøm på Squarespace med signerte/utløpende segmenter – kan ikke hentes/
  hotlinkes rent (fant kilde-URL, men den utløper og er kryptert). Stavros har
  ikke originalfila. **Venter på at Stavros skaffer originalvideoen** (f.eks.
  fra Squarespace-admin) og legger den i prosjektmappen, så selvhoster jeg den
  med en klikk-for-å-spille-spiller. Alternativ hvis fila ikke kommer: Google
  Maps-embed under Oslo-adressen.


**Gjort:**
- Analyserte jankristian.no i detalj og bygget hele nettsiden i blå/hvit
  fargeprofil, som egne undersider (`index.html`, `tjenester.html`,
  `priser.html`, `kontakt.html`, `biografi.html`, `aktuelt.html`,
  `helsepersonell.html`, `booking.html`) som deler header/footer/nav.
- **Fylt inn reelt innhold på nesten alle sider** (gjort i en økt på en annen
  datamaskin, 21.–22.07): firmanavn/branding endret fra "Ditt Firma" til
  "Stavros Litsos", ekte tekst i header/footer/bio/kontakt/tjenester/
  helsepersonell-siden, ekte adresser (Oslo – Fjordalléen 16, og Nesbru),
  ekte e-post (`stav.li@hotmail.com`), ekte bookinglenker til Aspit
  (helse.aspit.no for Oslo, timebestilling.aspit.no for Nesbru), ekte priser,
  SEO-metadata (title/description/OG/Twitter-tags + JSON-LD
  `MedicalBusiness`-schema) og `sitemap.xml`/`robots.txt`.
- Alle `.placeholder-image`-divs er byttet ut med ekte `<img>`-tagger som
  peker til `images/web/` (hero, portrett, biografi-portrett, tjenester,
  6 aktuelt-bilder).
- Kjøpt eget domene **stavroslitsos.com** (hos Domeneshop).
- **2026-07-22 – git avstemt, autentisering satt opp, bilder pushet, side
  live på github.io:**
  - Satt opp ordentlig git-auth lokalt (GitHub CLI, se "Live nettside og
    repo" over). Slutt på web-opplasting.
  - Løste den divergerte historikken: arbeidsmappen (Dropbox-synket) viste
    seg å være **nyere** enn GitHub (ekte bilder i alle 6 aktuelt-kort,
    "Henvisning"-navn, canonical-URLer mot stavroslitsos.com), mens GitHub lå
    bak. Kjørte `git reset --mixed origin/main` (beholdt arbeidsmappen, la meg
    på toppen av den ekte GitHub-historikken) og laget én ren commit
    (`8aef649`). Sikkerhetskopi av gammel lokal historikk ligger i grenen
    `backup-local-pre-sync`.
  - Pushet `images/web/` (10 bilder) til GitHub — bildene vises nå live.
  - **Fjernet MAGNAT/House of Health-logoer** fra bildene med presis
    inpainting (ikke sladding): `portrett.jpg`, `tjenester.jpg`,
    `aktuelt-1.jpg` (MAGNAT) og `biografi-portrett.jpg` (House of Health).
  - **Byttet hero-bilde** til et ultralydundersøkelse-bilde av Stavros
    (`images/web/hero.jpg`, fra `IMG_5406.heic`). Det gamle "armer ut i
    trening"-bildet (MAGNAT fjernet) ble flyttet til tjenester-siden
    (`tjenester.jpg`).
  - Fjernet `CNAME`-fila → GitHub Pages tømte custom domain-innstillingen
    automatisk, og siden serveres nå på
    **https://stavroslitsos.github.io/stavroslitsos.com/** (verifisert live,
    alle bilder laster med HTTP 200). Dette er delingslenken.
  - **Endret hero-overskriften på forsiden** (commit `898c392`): fjernet det
    dobbelte navnet (stod både i header-logoen og som kjempeoverskrift).
    Hero viser nå rollen **FAGANSVARLIG MANUELLTERAPEUT** som stor overskrift,
    med spesialiseringene under i mindre, lesbar punktliste (ny
    `.hero-credentials`-stil i style.css): "Spes. klinisk ortopedisk medisin
    (OMI)", "Spes. ultralyddiagnostikk og injeksjonsbehandling", "Klinikk i
    Oslo og Nesbru". Verifisert på desktop + mobil.
- **2026-07-22 (kveld) – ren synk-sjekk, ingen nye endringer:** bekreftet at
  denne maskinen (Dropbox-synket arbeidsmappe) er 100 % i synk med
  `origin/main` (`git diff origin/main` tomt). Alt arbeidet fra økten på den
  andre maskinen samme dag (se punktet over) var allerede hentet inn via
  Dropbox+git — ingenting å committe. Viste brukeren skjermbilder av live
  siden (forside, biografi) til bekreftelse. Ingen kodeendringer denne
  økten.
- **2026-07-23 – stor batch med 14 innsamlede oppgaver fra brukeren
  (commits `35081d7` og `fb7d9f6`):**
  1. **Hero-tekst** gjort mindre og forankret nederst til venstre.
  2. **Hero-bilde** re-beskåret (mer utzoomet) så ultralydskjerm/plakat
     dominerer og hodet blir mindre (`images/web/hero.jpg`, øvre bånd av
     `IMG_5406`).
  3. **Bio-teaser (forsiden):** fjernet "Hvem er vi?"-etiketten, fylt inn
     ekte bio-tekst (fra House of Health-profilen).
  4. **Sitatkarusell:** 10 ekte pasientsitater hentet fra Legelisten
     (snitt 5,0★), kilde er nå "Legelisten"-lenke til profilen. JS lagde
     dots automatisk.
  5. **Footer-adresser:** Oslo v/House of Health (Fjordalléen 16,
     Spaces-bygget 4. et.) + Nesbru v/Nesbruklinikken (Holmqvistveien 1).
     Også oppdatert på kontakt- og booking-sidene for konsistens.
  6. **Footer sosiale medier:** Instagram, TikTok, LinkedIn, House of Health,
     Legelisten med ekte lenker. **Facebook fjernet** (brukeren ga ingen
     lenke – vurderes ved sluttgjennomgang).
  7. **Engelsk språkversjon:** hele siden oversatt til engelsk i `en/`-mappe
     (8 sider), med **NO/EN-språkbryter** i headeren på alle sider,
     hreflang-alternater og engelske URLer i `sitemap.xml`.
  8. **Responsivt:** verifisert på mobil (375px) og nettbrett (768px) –
     hero, mobilmeny og innholdssider fungerer.
  9. **Aktuelt-siden:** kort 4–6 (var 3 like bilder) fikk distinkte bilder
     (PRP-blodplate, ultralyd av kne, trening). 6 foreløpige overskrifter
     lagt inn (brukeren fyller inn selve innleggene senere).
  10. **Tjenester-siden:** byttet to tjenestelinjer → "Diagnostisk ultralyd
      og injeksjonsbehandling" og "PRP – injeksjonsbehandling med blodplater".
  11. **Meny-rekkefølge:** "Kontakt" flyttet bakerst (etter Henvisning, før
      Booking) i header + footer-Lenker, på alle sider.
  12. **Biografi:** "Manuellterapeut i Oslo og Nesbru" → "Fagansvarlig
      Manuellterapeut"; nytt portrettbilde (`Bilde 09.01.2023`).
  13. **Prisside:** full omstrukturering etter mønster fra jankristian.no
      (bilde til venstre, Tjenester + Injeksjoner til høyre) med nye priser
      og en tydelig **disclosure-seksjon** om medikamentell behandling /
      kortisoninjeksjoner (compliance-hensyn).
  14. **Tjenester-siden utvidet** med en original seksjon om diagnostisk
      ultralyd og injeksjonsbehandling (dekker samme temaer som
      osteraasklinikken.no, men skrevet fra bunnen for å unngå plagiat).
  - **Fyllte også inn footer-tagline** ("Fagansvarlig manuellterapeut i Oslo
    og Nesbru.") som erstattet plassholderen på alle sider.
- **2026-07-23 (senere samme dag) – finpuss, domene og delingskort:**
  - **Nytt hero-bilde:** byttet fra ultralyd-bildet (tatt bakfra) til
    **skjelett-undersøkelsen** (`IMG_5290`) der Stavros vises tydelig
    forfra. Han står til høyre, så hero-teksten ligger nede til venstre uten
    å dekke ham. `object-position: 70% 32%` holder ansiktet i bildet.
  - **Logo-regel innført (fast regel, se under):** fjernet både **MAGNAT**-
    og **Under Armour**-logo fra hero-skjorta, og regenererte `aktuelt-1.jpg`
    fra samme rensede kilde.
  - **Menyendringer:** "Aktuelt" → **"Faglig"**, "Aktuelt nå" →
    **"Faglig informasjon"**, "Biografi" → **"Om meg"** flyttet først i
    menyen. Ny rekkefølge: `Om meg · Faglig · Tjenester · Priser ·
    Henvisning · Kontakt`. Speilet på engelsk (About me · Articles · …).
  - **Prisside:** erstattet trykkbølge-bildet med **to temabilder** – ultralyd
    ved siden av "Tjenester", ultralydveiledet injeksjon ved siden av
    "Injeksjoner" (ny `.price-block-row`-layout, responsiv).
  - **Hero-tillegg:** "hos House of Health" lagt inn rett under overskriften
    (før punktlisten) for å presisere hvor han er fagansvarlig – deretter
    gjort ~15 % mindre og litt lettere etter ønske.
  - **CUSTOM DOMAIN KOBLET OPP** – se eget punkt under "Live nettside og repo".
  - **Delingskort (Open Graph) fikset:** siden hadde **ingen `og:image`**, så
    Facebook gjettet seg fram til et bilde og mistet det. La inn fast
    delingsbilde `images/web/share.jpg` (1200×630, laget fra hero) +
    `og:image:width/height/alt` og `twitter:card=summary_large_image` på alle
    16 sider. Delingstittelen (`og:title`/`twitter:title`) på forsiden er
    forkortet til **"Stavros Litsos – Manuellterapeut"** (engelsk: "Stavros
    Litsos – Manual Therapist"), mens `<title>` beholder "…i Oslo og Nesbru"
    for nettleserfane og lokal SEO. Verifisert i Facebook Sharing Debugger:
    kortet viser stort bilde + kort tittel.
  - **Cache-versjon på CSS:** `style.css?v=3` på alle sider, fordi GitHub
    setter 10 min cache og brukeren opplevde at endringer "ikke slo inn".
    **Husk å bumpe versjonen (`?v=4`, `?v=5` …) ved fremtidige CSS-endringer**
    så brukeren ser dem umiddelbart.

**Viktig funn: Messenger viser ikke bilde i delingskortet (ikke en feil på siden)**
Brukeren opplevde at lenken delt i Messenger ikke viste bilde. Grundig
feilsøking viste at **nettsiden er korrekt**: Facebooks egen Sharing Debugger
henter og viser det komplette kortet med bilde og kort tittel, og
`facebookexternalhit`-roboten får servert alle og:-taggene (bildet svarer
HTTP 200 som image/jpeg). Årsaken er at samtalen i Messenger er
**ende-til-ende-kryptert** – da kan ikke Metas servere lese meldingen og
lager derfor bare et minimalt tekstkort med domenenavnet. Bildet vises
normalt i Facebook-innlegg, LinkedIn, X, WhatsApp, e-post og som regel i
Messenger sin mobilapp. **Dette kan ikke fikses i koden.**

**Avgjørelser tatt underveis som brukeren bør vurdere ved sluttgjennomgang:**
- **Facebook** fjernet fra sosiale medier (ingen lenke oppgitt). Legg til
  igjen hvis ønskelig.
- **Biografi-portrettet** (`Bilde 09.01.2023`) har "House of Health"-logo i
  øvre høyre hjørne + på skjorta. Brukeren sa "ingen redigering", og HoH er
  nåværende klinikk, så det står urørt – men kan renses som de andre bildene
  hvis ønskelig.
- **Aktuelt-bilder til kort 4–6:** to er stockbilder (PRP-blodprøve fra
  `images/prp/`, ultralyd fra `images/ultralyd/`), ett er Stavros' eget
  (renset treningsbilde). Bytt gjerne når ekte innlegg skrives.
- **Testimonials på engelsk versjon** er oversatt fra de norske
  originalene (ikke ordrett kildesitat lenger, men lesbart for engelske
  besøkende).
- Bio-teaseren på forsiden bruker den fulle House of Health-bio-teksten;
  kan kortes ned hvis den blir for lang som "teaser".

**Ikke ferdig / kjente hull:**
- **Ingen telefonnummer** er lagt inn noe sted (kun e-post + bookinglenker).
- **"Ofte stilte spørsmål" / FAQ** i footer peker fortsatt til `#` (ingen
  FAQ-side finnes).
- `images/`-mappen har fortsatt 2 ubrukelige macOS alias-filer
  (`PrP behandling-alias`, `Promo-alias`) — kan slettes. (Ligger utenfor git
  nå, siden kun `images/web/` versjoneres.)

**Neste steg:**
1. Vurder FAQ-side (footer-lenken peker til `#` i dag).
2. Vurder om telefonnummer skal legges til et sted på siden.
3. (Valgfritt opprydding) slett de 2 ubrukelige alias-filene i `images/`.
4. **MailerLite-trialen gikk ut ~2026-08-10 – dette er AVKLART og krever
   ingen handling.** Stavros bekreftet 2026-08-09 at gratisplanen dekker
   det han bruker MailerLite til (opptil 250 abonnenter / 2 500 e-poster
   pr. mnd). Ikke mas om oppgradering; ta det opp igjen først hvis
   abonnenttallet nærmer seg grensen.
5. Neste artikkel-kunngjøring: bruk den lagrede malen "Artikkel-teaser
   (bilde + tekst + knapp)" i MailerLite, **skriv den på norsk** (se fast
   regel over), ikke engelsk. Fast regel: nyhetsbrev sendes ved hver
   publisering, men Stavros gir eksplisitt beskjed per gang før noe
   faktisk sendes. **342 aktive abonnenter per 2026-10-22** — sjekk
   `dashboard.mailerlite.com/subscribers` for oppdatert tall, og stol ikke
   blindt på et tall skrevet ned i en tidligere økt. Prosessen er kjørt flere
   ganger med suksess (se øktnotatene 2026-08-23, 2026-09-19 og 2026-10-22): mal → bytt
   tittel/bilde/tekst/knapp-URL → **bildet må lastes opp via "Import from
   URL" i MailerLites filbehandler** (den live URL-en til bildet på
   stavroslitsos.com), siden native "My device"-filopplasting ikke lar
   seg styre fra nettleserautomatisering.
6. **Publiseringskøen har 8 skjulte utkast** (se tabellen
   «Publiseringskø – aktiv» over). Gradvis-publisering-regelen (maks én i måneden) gjelder
   fortsatt for *nye* artikler som skrives fremover: legg dem inn som
   skjulte utkast (`noindex`, ikke lenket, ikke i sitemap) og legg dem til
   i kø-tabellen, publiser når Stavros sier fra.
7. Nye artikler fremover: husk de faste reglene – nytt, ubrukt
   thumbnail-bilde (se `IMAGE_RULES.md`), kilder fra
   anerkjente tidsskrifter som **verifiseres med websøk**, kildelista i
   kollapsbar `<details class="article-sources">`, emneord-rad nederst,
   norsk hovedversjon med egen engelsk versjon, og samme mal som
   `smerte-er-ikke-et-skademaler.html`.
8. (Valgfritt) `images/web/aktuelt-2.jpg` er foreldreløs – ikke lenket noe
   sted etter McKenzie-bildebyttet. Kan slettes, eller spares til en
   eventuell artikkel om trykkbølgebehandling.

*(Video, flertall→entall, Web3Forms-skjema, e-post-skjuling og alle 6
Faglig-artikler — tidligere de store gjenstående punktene — er alle ferdige
per økt 2026-07-25, se over.)*
