# rigg/ – kjeden som kjører på GitHub Actions

Denne mappen gjør jobben kontor-PC-en gjorde: henter ACRON-eksporten fra Gmail,
dekoder den til hendelses-JSON og skriver dem rett i nettstedets `data/`.
Workflowen [`.github/workflows/rigg-hent.yml`](../.github/workflows/rigg-hent.yml)
kjører den hvert 15. minutt.

## Filer

| fil | hva |
|---|---|
| `hent_og_plott.py` | hent + dekod + del. **Endret kopi:** ny bryter `--json-dir` |
| `eksporter_hendelser.py` | UENDRET kopi (kanonisk verktøy) |
| `regenerer_acron_plott.py` | UENDRET kopi (kanonisk verktøy) |
| `requirements.txt` | `numpy`, `pandas`, `matplotlib` |
| `behandlet_epost.txt` | tilstand: Message-ID-er vi har hentet (committes) |
| `behandlet_filer.txt` | tilstand: SHA-256 per eksport (committes) |

## Slik virker det

1. Workflowen skriver `rigg/epost.cred` fra secrets (`GMAIL_USER`, `GMAIL_APP_PASSWORD`).
2. `python rigg/hent_og_plott.py --still --json-dir data`
   Da er `data/` **både kilden og resultatet**: hendelses-JSON, `index.json` og
   JS-tvillingene skrives dit. Ingen `json/`-mappe dupliseres. Regelen
   «større versjon vinner» sammenligner mot filene som alt ligger i `data/`.
3. Workflowen committer `data/` + de to `behandlet`-filene og pusher. Er det
   ingenting nytt, committes ingenting.

## Secrets som må ligge i repoet

Settings → Secrets and variables → Actions:

- `GMAIL_USER` – f.eks. `borrigg170@gmail.com`
- `GMAIL_APP_PASSWORD` – Gmails **app-passord** (roter det – det gamle var eksponert)

Uten disse feiler jobben med en tydelig melding i stedet for å gjøre noe halvveis.

## Utenfor repoet (ignorert i `.gitignore`)

`rigg/hentet/`, `rigg/arbeid/`, `rigg/plot/`, `rigg/logg_*.txt`, `rigg/*.cred`.

## Slå av kontor-PC-en

Den gamle oppgaven `JETLOGG 704 - kontor kjor alt` må fjernes når denne er
bekreftet, ellers kjører begge:

```
schtasks /delete /tn "JETLOGG 704 - kontor kjor alt" /f
```

Begge er idempotente, så en overlapp gjør ingen skade – bare dobbeltarbeid.

## Forskjell fra kontor-pc-kopien

- Ny bryter `--json-dir` (standard uendret: `json/`). Actions peker den på `data/`.
- `publiser_til_nett.py` er **ikke** med her – den trengs ikke når vi skriver
  rett i `data/`.
- Ingen `plot/`: grafene ligger på nettstedet, som før.

## Kjør lokalt (for prøving)

```
py -3 rigg/hent_og_plott.py --test --still --json-dir data
```

`--test` henter og endrer ingenting.

## Importere eldre eller større data

**Fra GitHub – maks 20 døgn.** Actions → *JETLOGG - importer zip (manuell)* →
**Run workflow**. Oppgi enten en sti til en zip i repoet (`import/fil.zip`)
eller en https-URL (en Release-asset tåler opptil 2 GB). Jobben sjekker vinduet
med `rigg/vindu.py` og **stopper før den dekoder noe** hvis eksporten er større
enn feltet `maks_dager` (standard 20 døgn).

**Fra PC-en – 200 døgn og mer.** Skriptet deler zippen i biter på 20 døgn,
dekoder hver bit og pusher:

```
rigg\import_del_opp.bat "C:\sti\stor.zip"
rigg\import_del_opp.bat "C:\sti\stor.zip" --dager 15
rigg\import_del_opp.bat "C:\sti\stor.zip" --test        (ingen commit/push)
```

Csv-en **strømmes rett fra zippen** – den pakkes aldri ut som én stor fil og
lastes aldri helt inn i minnet. Hver bit blir en liten midlertidig zip som
dekodes og slettes med en gang. Kilden du peker på røres ikke.

## Disk – ingenting stort blir liggende
- `--slett-arbeid` fjerner utpakket csv etter hver kjøring. Både den daglige
  jobben og importjobben bruker den.
- Begge jobbene rydder i tillegg `rigg/arbeid` og `rigg/hentet` uansett utfall,
  og den lokale oppdeleren fjerner alt den har laget selv.
- Ingenting av dette committes – se `.gitignore` (`rigg/arbeid/`, `rigg/hentet/`,
  `rigg/import_tmp/`).

**Grenser å kjenne til:** Gmail tar ~18 MB zip per e-post (≈56 døgn). GitHub
avviser enkeltfiler over 100 MB i en push, men med ~1,8 MB JSON per døgn slår
den grensen først rundt 125 døgn. Det som faktisk begrenser én vanlig kjøring er
minne og tid: hold deg til **≤ 20 døgn per bit**.

## Pel som er logget under feil nummer

Riggen kan gå videre til neste pel uten at `PEL_NR`-feltet blir med. Da havner
arbeidet til neste pel under den forrige. `rigg/pel_overstyring.json` retter
slike tilfeller med tidsstempler, så rettelsen blir lik hver gang eksporten
dekodes på nytt:

```json
[
  {
    "fra": "2026-10-15T15:10:36",
    "til": "2026-10-15T23:59:59",
    "fra_pel": "k100",
    "pel": "k101",
    "grunn": "k101 ble boret, jettet og groutet mens loggen fortsatt sa k100"
  }
]
```

**Start/stopp-merket tåler tapte prøver.** Operatørens merke er den eneste
kilden til når arbeidet faktisk begynte og sluttet – men loggen mister
enkeltsamplinger (`ALOSS` gir tom celle). Før 11.12.2026 brøt hver tomme prøve
merket: K27 24.09.2026 hadde 238 tomme prøver mellom 09:30 og 10:40, og det ene
merket på 57 minutter ble delt i **17 biter**. Ingen bit var lang nok til å
brukes som vindu, så groutingen falt tilbake til signalbasert kutting og havnet
på slangetrekket 10:45–11:02 i stedet for 09:37:08–10:34:40. En tom celle arver
nå forrige verdi, så et merke bare brytes av en ekte 0-er.

Fire regler til gjelder i dekodingen:

- **Logging av = ikke arbeid.** Er `START_STOPP_LOGG` null for hele vinduet, blir
  det ingen hendelse. Det er slangetrekk og handtering, ikke boring eller
  jetting – uten denne reglen ble slike strekk til «hendelser» på noen
  sekunder.
- **Pilotboring måler hele strekket.** En boring som starter på −32 cm og ender
  på 100 cm er 132 cm, ikke 100 − 32 = 68. Prejet og grouting beholder
  «summen av seksjonene som teller med», som er tallet i plottets overskrift.
- **Prejet og grouting begynner på bunnen.** Vinduet rommer også nedkjøringen
  til bunnen. Ligger bunnen et stykke inn i vinduet, flyttes starten dit, så
  prejet og grouting for samme pel starter på samme dybde (f.eks. 164,2 og
  164,5 cm) i stedet for at prejet ser ut til å gå fra 0 cm.
- **Returen etter opptrekket holdes utenfor.** Når jettingen er ferdig kjøres
  slangen ofte ned igjen før neste metode. Blir den med, blir netto bevegelse
  nesten null og økten forsvinner helt (k103 16.10: prejet 90 → 49 → 91 cm).
  Hendelsen kuttes derfor ved det grunneste punktet. Er det fortsatt under
  5 cm igjen oppover etter kuttingen, lages ingen hendelse – da var det ingen
  jetting, bare en logget økt.

## Vakter mot umulige data

Dybdekanalen er ikke en jevn måling. Den står stille lenge, hopper så
**80–100 cm på ett–to sekunder**, og går tilbake. Målt over hele datasettet har
406 av 477 hendelser slike hopp (største 133,7 cm), så det er ikke enkelthendelser
– det er slik loggen oppfører seg. Et stigningstall regnet tvers over et slikt
hopp er meningsløst: K27 23.09.2026 fikk 12 «seksjoner» med −88 til +92 cm/min,
mens rådataen viser at stanga sto og spant på stedet (5 cm på 15 minutter).

Tre vakter gjelder fra 11.12.2026 og er slått på som standard for alle nye
importer. De rører ikke data som allerede ligger i `data/`.

| Vakt | Standard | Hva den gjør |
|---|---|---|
| `--hopp-cm` | `15` | Dybde som hopper mer enn dette mellom to prøver (1 Hz) er et sprang i målingen, ikke bevegelse. **Fasene kuttes der**, så ingen `cm_min`, `r2` eller lengde regnes tvers over spranget. Hendelsen består – det er bare fasene som deles. `0` slår den av. |
| `--pilot-min-fremdrift` | `20` | En pilotboring som flytter strengen mindre enn dette er spinning, ikke boring, og publiseres ikke. `0` slår den av. |
| `--grout-andel`, `--grout-bar`, `--grout-flow`, `--grout-min-cm` | `0.10`, `5`, `5`, `20` | Prejet og grouting må ha grouttrykk ≥ 5 bar **eller** groutflow ≥ 5 l/min i minst 10 % av vinduet, **og** ha flyttet seg minst 20 cm oppover regnet over fasene (ikke over endepunktene). Ellers er det slangetrekk, spyling eller sprang – ikke jetting. |

Effekten er målt på `plant1_pro_20261210.zip` (5 døgn, 19 peler): **56 → 54
hendelser** – K27 24.09 «grouting» (33,9 → −71,4 cm i endepunktene, men fasene
nullet hverandre ut: netto 0 cm) og K77 28.09 «prejet» (8,7 cm nedover) faller
bort. Resten er uendret, bortsett fra at noen jetting-lengder blir litt mindre
fordi sprang ikke lenger telles som bevegelse (K83 grouting 202,5 → 172,6 cm).
Kjøretiden er den samme.

**Kjent begrensning:** lengden på en pilotboring regnes fortsatt fra endepunktene
(se regelen over), så K27 23.09.2026 står igjen med 109,6 cm selv om rådataen
ikke har mer enn 5 cm ekte bevegelse. Å skille «flere peler under samme nummer»
fra «ett langt strekk» kan ikke gjøres sikkert fra dybdekanalen alene – det må
rettes i `pel_overstyring.json` når man kjenner tidsstemplene.

## Null hendelser er ikke alltid en feil

Har operatøren ikke brukt start/stopp-knappen, kan vi ikke skille arbeid fra
slangetrekk – og da kan svaret «ingen hendelser» være riktig selv om riggen har
gått. Desember-eksportene 09.12 og 10.12.2026 hadde `START_STOPP_LOGG = 0` på
alle 345 601 rader, og den daglige jobben stoppet med feilkode 1 hver natt uten
at noe var galt.

Derfor skriver dekoderen to felt i JSON-en:

| Felt | Betyr |
|---|---|
| `start_stopp_brukt` | bruker operatøren knappen i det hele tatt i denne eksporten? Er den `false`, slår «logging av = ikke arbeid» seg selv av, så arbeid ikke blir kastet bare fordi knappen ikke er trykket. |
| `peler_i_loggen` | pelene som finnes i rådataen, uansett om de ga hendelser |

`hent_og_plott.py` bruker dem: **null hendelser + `start_stopp_brukt: false` er
en advarsel, ikke en feil** – eksporten merkes som behandlet og jobben går grønn.
Er knappen brukt og vi likevel står med null hendelser, er det en ekte feil i
dekodingen, og da feiler jobben som før.


