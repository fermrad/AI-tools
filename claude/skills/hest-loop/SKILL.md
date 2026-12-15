---
name: hest-loop
description: Kør husets arbejdsløkke fra feedback til prod. Claude analyserer hvert punkt med fire spørgsmål og bygger; et menneske merger altid (forfatteren på grøn CI, Jakob/Mads hvor CODEOWNERS eller devhub kræver det) og spørges kun før bygningen, når punktet er risikabelt, stort, usikkert eller ønsket udefra. Brug når Claude skal arbejde løbende på DevHub-feedback (timevagten), eller når nogen beder om «kør løkken» / «næste runde».
---

# hest-loop — fra feedback til prod

Timevagtens løkke (feedback → sprint → hesten → PR → merge → staging → prod) med **ét fast
menneskeligt stop: merge**. Claude tænker selv over hvert punkt (de fire spørgsmål i trin 2) og spørger
kun før bygningen, når det er nødvendigt (trin 3). Aftalt af Franco og Jakob 19-11-2026,
forenklet 21-11-2026, tilpasset husets nye udviklingsflow 09/10-12-2026 («Ferm dev and deploy
process today»): merge = staging, prod er sin egen port.

**Det er én løkke.** Timevagten følger denne skill. Start ikke en løkke ved siden af den — to
løkker bygger den samme feedback.

**Faste regler**
- **Et menneske merger altid** — hvem, står i trin 5. Botten (`ferm-hest`) pusher grene, men åbner
  ikke PR'er og merger aldrig. Jakobs merge-løkke (`hestevagt-merge.sh`) er hans lokale opsætning
  og merger kun PR'er, han selv har oprettet.
- **Merge ≠ prod.** En merge går til staging (devhub: prod, indtil den er flyttet til
  staging-først). Prod startes kun af Jakob eller Mads (`prod-startere.txt`).
- **Intet bygges, der ikke består de fire spørgsmål.**
- **Intet forsvinder i stilhed.** Et punkt uden svar venter på den ugentlige gennemgang.

## 0 · Før hver runde
- Husets skills gælder i hvert trin (`repo-recon`, `hest-agent`, `new-pr`, `code-review`).
- Mål hesten som i `hest-agent`. Ingen plads → trin 1–3 kører, intet bygges.
- Højst **2 kort venter på Jakob** i «Til godkendelse» (ét for UI og andet, ét for adgang/sikkerhed).
  Samme sag = ét kort. Er loftet nået, lægges nyt arbejde som række på et af de to kort.
- **Et kort kun for en PR, Jakob eller Mads skal merge** (trin 5). Ingen automatiske kort og
  ingen pladsholdere for udkast eller PR'er, forfatteren selv merger (Franco 14-12-2026, devhub#162).

## 1 · Saml
Ny feedback fra alle apps (`list_feedback` med `stage: "ny"`) og sager, hvor afsenderen har svaret
(`afsenderHarSvaret: true`). «Ny» betyder kun, at ingen har koblet den — søg F-nummeret i
sprint-punkterne, før noget oprettes. Læs `deliveredHint` på hver sag: står den, er sagens
F-nummer allerede nævnt i et punkt i `test`/`shipped`.

## 2 · Analysér — de fire spørgsmål
Claude svarer selv og skriver svarene på punktet:
1. **Findes det allerede?** I appen (søg i koden og hjælperegistrene) og i DevHub (punkter,
   pakker, åbne PR'er). **Tag stilling til hvert af DevHubs dublet-hints — et hint uden svar
   betyder, at spørgsmål 1 ikke er besvaret, og så bygges der ikke:**
   - `deliveredHint` på feedbacken (`list_feedback`/`get_feedback`).
   - `warnings` fra `create_sprint_item`: «Ligner S-… (0,87) — <status>.» (indhold) og et
     F-nummer, der allerede står i et andet leveret punkt (nummer). Opret derfor punktet som
     `idea`, og læs svaret, FØR der bygges.
   - «Dubletvagten kørte ikke …»: intet blev tjekket — søg selv (`list_sprint` på appen,
     `get_sprint_item` på kandidaterne), før der bygges.

   Åbn det andet punkt (`get_sprint_item`/`get_feedback`) og afgør:

   | Hintet viser | Handling |
   |---|---|
   | samme arbejde, allerede leveret | **findes allerede**: svar afsenderen, hvor det findes; sæt det nye punkt til `dropped` med kommentaren «Dublet af S-…, leveret»; luk feedbacken |
   | samme arbejde, stadig åbent | **dublet** — læg sammen: kobl feedbacken til det åbne punkt (`link_feedback_to_sprint`), sæt det nye punkt til `dropped` med «Lagt sammen med S-…» |
   | ligner, men er ikke det samme | **afvis** hintet: kommentar på det nye punkt «Dubletvagten: ligner S-… (0,87) — ikke samme, fordi …», og fortsæt |

   DevHub har ingen MCP-sletning af punkter med vilje: `dropped` + kommentar er sporet.
   Nattens par på «Mulige dubletter» (`/dubletter`) kan ikke læses via MCP endnu; et menneske
   bekræfter eller afviser dem dér. Et par, løkken støder på, nævnes i timevagtens oversigt.
2. **Er det nødvendigt?** Hvem bad om det, hvor ofte, er det et ægte problem?
3. **Hvilket problem løser det?** Citér feedbacken med F-numre.
4. **Er det en god løsning?** Plus ét alternativ.

| Udfald | Handling |
|---|---|
| **byg** | skriv S-punktet (F → S → R → T), videre til 3 |
| **findes allerede** | svar afsenderen, hvor det findes; luk feedbacken |
| **dublet** | læg sammen som i spørgsmål 1: kobl feedbacken til det eksisterende punkt, `dropped` + «Lagt sammen med S-…» på det nye |
| **ikke nødvendigt** | parkér, grunden skrives på punktet |
| **spørgsmål** | besvar (svar til afsender eller hjælpetekst). Afslører spørgsmålet en manglende funktion, behandles det som et ønske |
| **stor idé** (nyt modul, roadmap-niveau) | foreslå en R-pakke; løkken bygger den ikke |

## 3 · Spørg først — kun når det er nødvendigt
Byg straks, medmindre mindst én af disse gælder:
- punktet rører **databasen** (skema, migration, SQL), **adgang/login**, **`/api`-ruter** eller
  **deploy** (workflows, Dockerfile, env);
- det er **stort: L eller større** efter DevHub-estimatet. Tæl ikke linjer — prøverne er omkring halvdelen af hver PR;
- Claude er **usikker på spørgsmål 2 eller 4**;
- det er et **ønske fra en anden** end Jakob, Mads eller Franco.

Så sættes et kort på hestetavlen i `venter_paa_dig` til godkenderen: de fire svar, **hvorfor**
der spørges, og `byg / ret / parkér / drop`. Et punkt, der bygges uden spørgsmål, får én linje i
timevagtens oversigt: «bygget uden spørgsmål, fordi …», så en forkert vurdering kan ses.

**Godkender** = punktets R, ellers pakkens A, ellers Jakob. devhub-punkter → Jakob, så længe en
devhub-merge er prod.
Intet svar inden ugens tjek-ind → punktet kommer på listen til den ugentlige gennemgang
(15 min, «beslut eller parkér»). Det parkeres aldrig i stilhed.

## 4 · Byg
Husets faste flow fra `repo-recon`, på hesten efter `hest-agent`, `--model sonnet` (opus kun
ved adgangsmodel eller skema med datatab):
recon → byg + `/run` → test i browser med skærmbilleder før/efter ved 1440×900 og 1280×800
(`Set i browser:`) → hjælpen følger fladen (`Hjælp:`) → `/simplify` → `/code-review`
(+ `sikkerhedsgennemgang` ved adgang, sessioner, uploads og API).
- Små punkter må samles på husets *samling*-gren. Punkter fra listen i trin 3 får egen gren.
- PR'en åbnes fra laptoppen som i `hest-agent` trin 4, med skærmbillederne i PR-teksten.
  Forfatteren er den, der åbner den — og dermed den, der merger app-kode (trin 5).
- **Tjek igen på den færdige diff.** Rører PR'en noget fra listen i trin 3, som ikke var
  forventet (`.github`, SQL, Prisma-skema, Docker), skrives det øverst i PR-teksten, og kun
  Jakob eller Mads må merge (CODEOWNERS).
- **Går den i stå** (agent over 2 timer, CI rød to gange): stop, kort i `venter_paa_dig`:
  «⚠️ S-… stoppet: <grund>. Kræver dig.» Ingen automatiske genforsøg.

## ⏸ 5 · Merge — det faste stop
PR'en merges på **grønne krævede tjek** (CI og sikkerhed; i `project` også «Browserprøver») og
med `Set i browser:` i teksten. Grønt gælder **PR'ens nyeste commit** — en ny commit eller en
merge af `main` ind i grenen kræver nye kørsler.
- **Browserprøver kører ikke af sig selv på en gren** (kun ved push til `main`). Start den:
  `gh workflow run browserproever.yml -R fermrad/project --ref <gren>`. Fermhest kører ét job ad
  gangen, så regn med op til en time i kø (07-12 brød en samling printet, set først efter merge).
- **En PR, som en anden end forfatteren har pushet til** (fx en Dependabot-PR med en rettelse
  oveni), kræver en godkendelse fra en, der ikke har pushet til den — så kan forfatteren ikke merge
  den selv; bed Jakob eller Mads om en review.

Hvem der trykker:

| PR'en rører | Merges af | Kort i «Til godkendelse» |
|---|---|---|
| kun app-kode og prøver (`project`, `area51`) | **forfatteren selv**, når den er grøn | nej — den ses i DevHubs «Forskel mellem miljøer» |
| `.github`, SQL, Prisma-skema eller Docker-filer | Jakob eller Mads (CODEOWNERS) | ja |
| `devhub` (merge = prod, indtil staging-først) | Jakob | ja |

Hestetavlen: en PR, forfatteren selv merger, går direkte fra `venter_paa_ci` til `merget`. En PR,
der venter på Jakob/Mads, sættes i **`venter_paa_dig`** med noten «merge?» og kortets link — IKKE
`klar_til_merge`, som betyder «grøn — merge uden at spørge». Godkenderen merger eller skriver
**ret: …** → tilbage til trin 4. En samling-PR godkendes samlet; kortet lister punkterne som rækker.
Jakobs admin-bypass er til nødsituationer, ikke en genvej for løkken.
- **«Godkend» på kortet merger kun, når `GODKEND_GITHUB_SKRIV` er slået til** på DevHub prod.
  Står der «(prøvekørsel: intet er sket på GitHub)» i kortets kommentar, er intet merget — tjek
  altid med `gh pr view <nr>`, og er PR'en stadig åben, så sig det til godkenderen (10-12: devhub#152
  blev «godkendt» som prøvekørsel og stod åben).
> ⚠️ ÅBENT (Jakob):
> - Krævede statuschecks på `main` (planens trin 1: `project` CI — PROJECT, Gitleaks, Semgrep;
>   `area51` CI — area51 + de to; `devhub` CI — APP, CI — compose) er ikke sat endnu (tjekket
>   15-12-2026: rulesettene kræver 0 godkendelser og ingen tjek). Indtil da er
>   «grøn» forfatterens eget tjek — løkken merger aldrig på en rød eller manglende kørsel.
> - Merge-løkkens filter på forfatter (Jakobs laptop-script) — er det lavet?

## 6 · Udgivelse
- **project:** kun manuelt — Jakob eller Mads kører «Deploy project» med environment production og
  fuld SHA (`scripts/dispatch-sha.mjs`). `udgiv.yml`s faste slots står der stadig, men i tørløb
  (`toerloeb: true`, tjekket 15-12-2026) — de udgiver intet; planen er at fjerne dem.
- **area51:** beholder slottene via `udgiv.yml`, op til nyeste PR med `prod-ja` fra Jakob eller Mads.
- **devhub:** merge = prod, indtil den er flyttet til staging-først; derefter som `project`.

## 7 · Luk og forfra
Når health svarer den nye sha: S-punktet → `shipped`, afsenderen får et svar i klart sprog, og
feedbacken lukkes. Kortet → `i_prod` med `prodDato` (`upsert_horse_cards` afviser `i_prod`
uden). Derefter forfra fra trin 1.

## Senere — ikke nu
Teams-beskeder · preview-sider pr. PR (Jakobs plan trin 5, «senere» — skærmbilleder i stedet) ·
timevagten på hesten (R-170) · et «hvem»-felt på hestetavlens kort.
