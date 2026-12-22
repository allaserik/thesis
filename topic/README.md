# Magistritöö ülesandepüstitus

- **Töö esialgne pealkiri** — Tehisintellekti rakendamise otsustusmudeli loomine fitnessirakenduse näitel
- **Üliõpilane** — Erik Allas (üliõpilaskood lisada)
- **Õppekava ja maht** — TalTechi äriinfotehnoloogia (IABM), 30 EAP
- **Juhendaja** — Erki Eessaar

## Teemapüstitus

Arendusmeeskond peab tehisintellekti (TI) rakendamist kavandades otsustama, kas see annab konkreetses töövoos lisaväärtust ja milline tehniline lahendus vastab kasutusjuhu nõuetele. Näiteks saab fitnessirakenduses selgitada kasutaja kaalu- või aktiivsustrendi nii reeglipõhise kokkuvõtte kui ka suure keelemudeli (LLM) abil. Valikut mõjutavad vastuse kvaliteet, vastamisaeg ja kulu ning see, kuidas lahendus eksimuste korral käitub ja kui palju tööd nõuab selle hooldamine. Ülesanne on siduda need kaalutlused konkreetse kasutusjuhuga ja muuta arhitektuurivaliku põhjendus arendusmeeskonnale jälgitavaks. [1–3]

Magistritöö eesmärk on koostada ja hinnata otsustusmudelit, mis võtab sisendiks kasutusjuhu kirjelduse, nõuded ja piirangud ning annab põhjendatud soovituse TI kasutamise ja sobiva lahenduse kohta.

**Uurimisküsimus** — Kuidas hinnata, kas ja millisel viisil rakendada TI-d tarkvarasüsteemi konkreetses kasutusjuhus?

Töös lähtutakse disainiteaduse metoodikast. Kirjanduse põhjal määratletakse otsustuskriteeriumid ja koostatakse mudel. Kandidaatide võrdlemiseks kaalutakse analüütiliste hierarhiate meetodit ehk Saaty meetodit (AHP), mille rakendamise eeskujuks on andmelao arhitektuuri valiku uuring. Kavandatav panus on seostada TI kasutuselevõtu otsus võrreldavate lahenduste mõõtmistulemuste ja kasutusjuhu prioriteetidega ning kirjeldada, millistel tingimustel soovitus muutub. Võimalik uurimislünk täpsustatakse kirjanduse ülevaates. [4, 5]

Mudelit hinnatakse fitnessirakenduse Wellness App trendiselgituse töövoos. Võrreldakse reeglipõhist kokkuvõtet, eelnevalt koostatud struktureeritud andmekontekstiga LLM-i ja funktsioonikutsetega andmeid hankivat LLM-i. Korduskatsed tehakse samade sünteetiliste kasutajaprofiilide ja ülesannetega. Mõlemas LLM-variandis kasutatakse sama alusmudelit. Vastuste faktitäpsust ja vastamiskatvust hinnatakse ette määratud etalonvastuste alusel. Samuti mõõdetakse vastamisaega ja päringukulu. Hooldatavust hinnatakse dokumenteeritud kriteeriumide alusel ning kuluhinnangute eeldused esitatakse mõõdetud päringukulust eraldi. Tundlikkusanalüüsiga kontrollitakse, kas ja millal kvaliteedinõuete, vastamisaja piiri või kulueelduste muutmine muudab soovitust. Kui uurimise käigus leitakse teisi sobivaid projekte, simuleeritakse mudeli rakendamist ka nende kasutusjuhtudel ja hinnatakse, millised kriteeriumid vajavad kohandamist. [3, 5, 6]

## Kasutatud allikad

1. Amershi, S. jt (2019). *Guidelines for Human-AI Interaction*. CHI. [Täistekst](https://www.microsoft.com/en-us/research/wp-content/uploads/2019/01/Guidelines-for-Human-AI-Interaction-camera-ready.pdf)
2. Sculley, D. jt (2015). *Hidden Technical Debt in Machine Learning Systems*. NeurIPS. [Artikkel](https://proceedings.neurips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)
3. Zellinger, M. J. ja Thomson, M. (2025). *Economic Evaluation of LLMs*. arXiv:2507.03834. [Eelpublikatsioon](https://arxiv.org/abs/2507.03834)
4. Peffers, K., Tuunanen, T., Rothenberger, M. A. ja Chatterjee, S. (2007). *A Design Science Research Methodology for Information Systems Research*. Journal of Management Information Systems, 24(3), 45–77. [Artikkel](https://www.jmis-web.org/articles/765)
5. Karja, K. (2025). *Otsustusmudeli loomine andmelao arhitektuuri valikuks ärianalüüsi lahendustes*. Tallinna Tehnikaülikooli magistritöö. [TalTechi digikogu](https://digikogu.taltech.ee/et/Item/d275df40-388f-4ed1-911b-ffff23680705)
6. Min, S. jt (2023). *FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation*. EMNLP. [Artikkel](https://aclanthology.org/2023.emnlp-main.741/)
