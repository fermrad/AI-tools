---
name: hest-loop
description: Kør husets arbejdsløkke fra feedback til prod. Claude analyserer hvert punkt med fire spørgsmål og bygger; et menneske merger altid og spørges kun før bygningen, når punktet er risikabelt, stort, usikkert eller ønsket udefra. Brug når Claude skal arbejde løbende på DevHub-feedback (timevagten), eller når nogen beder om «kør løkken» / «næste runde».
---

# hest-loop — fra feedback til prod

Timevagtens løkke (feedback → sprint → hesten → PR → merge → udgivelse) med **én fast menneskelig
godkendelse: merge**. Claude tænker selv over hvert punkt (de fire spørgsmål i trin 2) og spørger
kun før bygningen, når det er nødvendigt (trin 3). Aftalt af Franco og Jakob 19-11-2026,
forenklet 21-11-2026: så få menneskelige stop som muligt, men intet når `main` uden et menneske.

**Det er én løkke.** Timevagten følger denne skill. Start ikke en løkke ved siden af den — to
løkker bygger den samme feedback.

**Faste regler**
- **Et menneske merger altid.** Botten (`ferm-hest`) pusher grene og åbner kladde-PR'er
  (⚠️ ÅBENT, trin 4), men merger aldrig. Merge-løkken (`hestevagt-merge.sh`) må ikke merge
  løkkens PR'er (⚠️ ÅBENT, trin 5).
- **Intet bygges, der ikke består de fire spørgsmål.**
- **Intet forsvinder i stilhed.** Et punkt uden svar venter på den ugentlige gennemgang.

## 0 · Før hver runde
- Husets skills gælder i hvert trin (`repo-recon`, `hest-agent`, `new-pr`, `code-review`).
- Mål hesten som i `hest-agent`. Ingen plads → trin 1–3 kører, intet bygges.
- Højst **3 PR'er venter pr. godkender**. Er loftet nået, bygges intet nyt til den person.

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

**Godkender** = punktets R, ellers pakkens A, ellers Jakob. DevHub-punkter → Jakob (merge = prod).
Intet svar inden ugens tjek-ind → punktet kommer på listen til den ugentlige gennemgang
(15 min, «beslut eller parkér»). Det parkeres aldrig i stilhed.

## 4 · Byg
Husets faste flow fra `repo-recon`, på hesten efter `hest-agent`, `--model sonnet` (opus kun
ved adgangsmodel eller skema med datatab):
recon → byg + `/run` → test i browser med skærmbilleder før/efter ved 1440×900 og 1280×800
(`Set i browser:`) → hjælpen følger fladen (`Hjælp:`) → `/simplify` → `/code-review`
(+ `sikkerhedsgennemgang` ved adgang, sessioner, uploads og API).
- Små punkter må samles på husets *samling*-gren. Punkter fra listen i trin 3 får egen gren.
- `ferm-hest` åbner kladde-PR'en (`gh-hest pr create`) med skærmbillederne i PR-teksten.
- **Tjek igen på den færdige diff.** Rører PR'en noget fra listen i trin 3, som ikke var
  forventet, skrives det øverst i PR-teksten, og kun Jakob eller Mads må merge.
- **Går den i stå** (agent over 2 timer, CI rød to gange): stop, kort i `venter_paa_dig`:
  «⚠️ S-… stoppet: <grund>. Kræver dig.» Ingen automatiske genforsøg.
> ⚠️ ÅBENT (Jakob): `hest-agent` siger i dag, at agenter aldrig åbner PR'er. Løkken kræver, at
> `ferm-hest` må oprette dem — ikke merge.

## ⏸ 5 · Merge — den faste godkendelse
Når CI er grøn, sættes kortet i **`venter_paa_dig`** med noten «merge?» og PR-linket — IKKE i
`klar_til_merge`: på hestetavlen betyder den tilstand «grøn — merge uden at spørge», og det er
præcis det, løkkens PR'er ikke må. Godkenderen læser PR'en (resumé, før/efter, CI, hjælp) og
- **merger selv** på GitHub — det kan gøres fra telefonen — eller
- skriver **ret: …** → tilbage til trin 4.

Efter merge → kortet i `merget`. En samling-PR godkendes samlet; kortet lister punkterne på den.
> ⚠️ ÅBENT (Jakob):
> - Merge-løkken (`hestevagt-merge.sh`, på Jakobs laptop) skal springe løkkens PR'er over.
>   Hvordan kendes de — en label, `ferm-hest` som forfatter, eller kortets tilstand?
> - `main` kræver i dag 0 godkendelser (code owners kun på skema, workflows og SQL). Skal «et
>   menneske merger altid» håndhæves af GitHub (1 krævet godkendelse) eller af reglen alene?
> - Må R merge sit eget punkt, når R også bad om det (fx Franco på sine egne S-punkter), eller
>   skal en anden godkende?

## 6 · Udgivelse
Som i dag: prod i slottene via `udgiv.yml`, op til nyeste PR med `prod-ja` fra Jakob eller
Mads. DevHub har ingen slots: merge = prod.

## 7 · Luk og forfra
Når health svarer den nye sha: S-punktet → `shipped`, afsenderen får et svar i klart sprog, og
feedbacken lukkes. Kortet → `i_prod` med `prodDato` (`upsert_horse_cards` afviser `i_prod`
uden). Derefter forfra fra trin 1.

## Senere — ikke nu
Teams-beskeder · preview-sider (`dev-deploy`, ingen vellykket kørsel siden august — skærmbilleder
i stedet) · timevagten på hesten (R-170) · et «hvem»-felt på hestetavlens kort.
