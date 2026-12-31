# Magistritöö ülesandepüstitus

- **Töö esialgne pealkiri** — Suurte keelemudelite rakendamise otsustusmudeli loomine fitnessirakenduse näitel
- **Üliõpilane** — Erik Allas
- **Õppekava ja maht** — TalTechi äriinfotehnoloogia (IABM), 30 EAP
- **Juhendaja** — Erki Eessaar

## Taust ja probleem

Arendusmeeskond peab otsustama, kas suure keelemudeli (ingl *large language model*, LLM) kasutamine annab konkreetses töövoos lisaväärtust ja milline lahendus vastab kasutusjuhu nõuetele. Tarkvaraarhitektuuri hindamisel aitab näiteks ATAM siduda arhitektuuriotsused äriliste eesmärkide ja kvaliteedinõuetega ning tuua esile nendevahelised kompromissid [1]. LLM-põhiste rakenduste puhul kasutatakse eri lähenemisi alates otsesest mudelipäringust kuni mitmest komponendist koosnevate lahendusteni. Maia ja kaasautorid kirjeldavad, kuidas LLM-i integreerimisest olemasolevasse töövoogu võivad kujuneda raskesti korratavad ja jälgitavad lahendused [2]. Üksik prototüübikatse võib näidata, et kasutusjuht on tehniliselt teostatav. Arhitektuuri valimiseks on vaja teada ka seda, kui sageli lahendus eksib, kui kaua vastus aega võtab ja mida lahenduse käigushoidmine nõuab.

Fitnessirakenduses saab näiteks kasutaja kaalu- või aktiivsustrendi selgitada etteantud reeglitega või LLM-i abil. Vale ajavahemiku või ühikuga vastus võib kasutajat eksitada ja vähendada tema usaldust tagasiside vastu. Lisapäringud võivad tõsta teenuse kulu ning uued andme- ja teenusesõltuvused suurendada hooldustööd. LLM-teenuste puhul on kvaliteedi ja päringukulu vahelist kompromissi uurinud näiteks Chen, Zaharia ja Zou [3]. Masinõppesüsteemide tehnilise võla käsitlus toob eraldi esile süsteemitaseme sõltuvused ja nende pikaajalise hooldusmõju [4].

**Esialgne uurimislünk.** Üldised arhitektuuri hindamise meetodid aitavad sõnastada nõuded ja riskid [1]. LLM-rakenduste taksonoomia aitab kirjeldada võimalikke integratsioonilahendusi [2] ning olemasolevad eksperimentaalsed tööd annavad eeskuju kvaliteedi ja kulu võrdlemiseks [3]. Nende käsitluste põhjal jääb lahtiseks, kuidas siduda andmepõhise tekstiloome puhul ühte jälgitavasse otsusesse reeglipõhine lähtevariant, LLM-variantide mõõdetud tulemused ning kasutusjuhu konkreetsed nõuded ja prioriteedid. Magistritöö uurib seda probleemi trendiselgituse näitel.

## Eesmärk ja uurimisküsimused

Magistritöö eesmärk on koostada ja hinnata otsustusmudelit, mis aitab arendusmeeskonnal valida andmepõhise tekstiloome töövoole sobiva lahenduse. Mudeli sisendiks on kasutusjuhu kirjeldus, nõuded, piirangud ja lahenduste hindamistulemused. Väljundiks on soovitus koos põhjendusega, millistest nõuetest, mõõtmistest ja eeldustest valik sõltub.

**Põhiuurimisküsimus** — Kuidas toetada otsustusmudeliga reeglipõhise ja suurel keelemudelil põhineva lahenduse valikut andmepõhises trendiselgituses?

1. Milliste kriteeriumide ja miinimumnõuete alusel hinnata lahenduste sobivust?
2. Kuidas erinevad reeglipõhine lahendus ja kaks LLM-i integratsioonivarianti faktitäpsuse, vastuse täielikkuse, vastamisaja, päringukulu ja hinnangulise hooldatavuse poolest?
3. Millal muutub mudeli soovitus kasutusjuhu nõuete ja prioriteetide muutmisel ning kuidas hindavad arenduspraktikud soovituse põhjenduse arusaadavust ja kasutatavust?

## Metoodika ja kavandatav panus

Töö lähtub disainiteaduse metoodikast [5]. Esmalt tuletatakse kirjandusest ja näidisjuhtumi nõuetest hindamiskriteeriumid. Mudel kontrollib seejärel, millised lahendused täidavad kasutusjuhu miinimumnõudeid. Nõuetele vastavate lahenduste võrdlemiseks hinnatakse analüütiliste hierarhiate meetodi (ingl *Analytic Hierarchy Process*, AHP) sobivust. Meetod võimaldab määrata kriteeriumide suhtelise tähtsuse paarisvõrdluste abil [6]. Selle rakendamise eeskujuks on Kea Karja andmelao arhitektuuri valiku uuring, kus hinnati ka soovituste tundlikkust kriteeriumide kaalude muutmise suhtes [7].

Mudeli koostamise peamine raskus on ühendada eri liiki tõendid. Vastamisaega ja päringukulu saab mõõta, hooldatavuse hindamisel tuleb aga arvestada näiteks muudetavate komponentide arvu, väliseid sõltuvusi ja hinnangu eeldusi. Mõõtmised, hinnangud ja kasutusjuhu prioriteedid dokumenteeritakse mudelis. AHP kasutamise korral kontrollitakse paarisvõrdluste kooskõla ning seda, kui palju mõjutab kaalude muutmine soovitust.

Töö kavandatav panus on otsustusmudel koos näidetega, mis seovad lahenduste mõõtmised konkreetse arhitektuurivalikuga. Andmelao uuringust võetakse üle kriteeriumipõhise valiku ja tundlikkusanalüüsi põhimõte [7]. Siinse töö eripära on reeglipõhise lähtevariandi kaasamine ning LLM-i genereeritud väidete täpsuse ja täielikkuse arvestamine valiku tegemisel. Tulemused peaksid aitama arendusmeeskonnal põhjendada, millistel tingimustel õigustab LLM-i kasutamine lisakulu ja keerukust.

## Valideerimine ja töö ulatus

Peamine uurimisjuhtum on **Wellness App**, autori kood/Jõhvi lõputööna valminud fitnessi- ja heaolurakendus. Rakendus võimaldab jälgida heaolunäitajaid ning küsida vestlusassistendilt oma andmete kohta. Katses võrreldakse reeglipõhist trendikokkuvõtet, eelnevalt koostatud struktureeritud andmekontekstiga LLM-i ja funktsioonikutsetega (ingl *function calling*) andmeid hankivat LLM-i.

- **Lahenduste võrdlus.** Korduskatsed tehakse samade sünteetiliste profiilide ja ülesannetega. Mõlemas LLM-variandis kasutatakse sama alusmudelit. Etalonvastuste põhjal hinnatakse, kui suur osa esitatud faktiväidetest on õiged ja kui suur osa ülesandes nõutud infost on vastuses olemas. Väitepõhise hindamise lähtekohaks on FActScore [8]. Lisaks mõõdetakse vastamisaega ja päringukulu. Hooldatavuse hinnangud koostatakse eelnevalt kirjeldatud kriteeriumide järgi.
- **Otsustusmudeli hindamine.** Mudelit rakendatakse Wellness Appis erineva vastamisaja, eelarve ja kvaliteedinõuetega stsenaariumidele. Tundlikkusanalüüsiga kontrollitakse, milliste eelduste muutumisel muutub soovitus. Kavandatud hindamisintervjuudes lahendavad arenduspraktikud näidisjuhtumi mudeli abil ja annavad tagasisidet kriteeriumide asjakohasuse, mudeli kasutatavuse ja valiku põhjenduse jälgitavuse kohta.

30 EAP töö põhiuuring hõlmab üht rakendust ja mitut selle kasutusstsenaariumi. Kui uurimise käigus lisandub projekt, mille kasutusjuhu, nõuete ja lahendusvariantide kohta on piisavalt infot, saab seda kasutada mudeli rakendamise lisasimulatsiooniks. See aitab hinnata, millised kriteeriumid kanduvad üle ja millised vajavad kohandamist.

## Kasutatud allikad

1. Kazman, R., Klein, M. H. ja Clements, P. C. (2000). *ATAM: Method for Architecture Evaluation*. Software Engineering Institute, Carnegie Mellon University, tehniline aruanne CMU/SEI-2000-TR-004. <https://sei.cmu.edu/library/atam-method-for-architecture-evaluation/>
2. Maia, P. H. M., Bandeira, A., Oliveira, G., Mendes, C. ja Mendonca, N. (2027, veebis avaldatud 2026). *LLM-native applications as a paradigm for AI-driven software architecture: Taxonomy, application families, and architecting practices*. Journal of Systems and Software, 245, 113183. <https://doi.org/10.1016/j.jss.2026.113183>
3. Chen, L., Zaharia, M. ja Zou, J. (2024). *FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance*. Transactions on Machine Learning Research. <https://lchen001.github.io/papers/2024_FrugalGPT_TMLR.pdf>
4. Sculley, D., Holt, G., Golovin, D., Davydov, E., Phillips, T., Ebner, D., Chaudhary, V., Young, M., Crespo, J.-F. ja Dennison, D. (2015). *Hidden Technical Debt in Machine Learning Systems*. Advances in Neural Information Processing Systems, 28, 2503–2511. <https://proceedings.neurips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html>
5. Peffers, K., Tuunanen, T., Rothenberger, M. A. ja Chatterjee, S. (2007). *A Design Science Research Methodology for Information Systems Research*. Journal of Management Information Systems, 24(3), 45–77. <https://doi.org/10.2753/MIS0742-1222240302>
6. Saaty, T. L. (1990). *How to make a decision: The analytic hierarchy process*. European Journal of Operational Research, 48(1), 9–26. <https://doi.org/10.1016/0377-2217(90)90057-I>
7. Karja, K. (2025). *Otsustusmudeli loomine andmelao arhitektuuri valikuks ärianalüüsi lahendustes*. Tallinna Tehnikaülikooli magistritöö. <https://digikogu.taltech.ee/et/Item/d275df40-388f-4ed1-911b-ffff23680705>
8. Min, S., Krishna, K., Lyu, X., Lewis, M., Yih, W.-t., Koh, P., Iyyer, M., Zettlemoyer, L. ja Hajishirzi, H. (2023). *FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation*. Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, 12076–12100. <https://doi.org/10.18653/v1/2023.emnlp-main.741>
