# Corpus statistics

Generated 2026-12-22T13:30:42Z by `collector/stats.py` from the corpus, the source manifests and the audit report. Every number is computed from files in this repository.

## Documents

The corpus holds 55,478 documents in 8 layers.

| layer | type | documents | sections (§) | words |
| --- | --- | ---: | ---: | ---: |
| fundamental | fundamental_law | 4 | 1,012 | 69,689 |
| sfs | act | 3,008 | 94,117 | 8,844,431 |
| sfs | ordinance | 6,626 | 102,596 | 6,961,808 |
| sfs | other_statute | 1,839 | 12,511 | 1,352,456 |
| sfs | treaty | 3,515 | 75 | 2,002,459 |
| agency | agency_regulation | 5,522 | 61,756 | 15,417,604 |
| case_law | case_report | 16,440 | 720 | 55,913,880 |
| case_law | case_notice | 76 | 5 | 118,178 |
| eu | eu_regulation | 40 | 0 | 2,194,342 |
| eu | eu_directive | 28 | 0 | 651,177 |
| eu | eu_decision | 2 | 0 | 14,266 |
| eu | eu_judgment | 606 | 35 | 3,656,195 |
| region | county_regulation | 11,760 | 14,368 | 11,064,847 |
| municipality | municipal_regulation | 5,946 | 49,389 | 13,549,445 |
| service | public_service | 66 | 0 | 2,980 |

Sections count paragraphs that open with a section number (`1 §`, `2 a §`); case law and EU documents have none.

## Issuers and places

| layer | distinct issuers |
| --- | ---: |
| agency | 77 |
| case_law | 20 |
| eu | 5 |
| fundamental | 1 |
| municipality | 286 |
| region | 21 |
| service | 12 |
| sfs | 208 |

County regulations cover 21 of 21 counties; municipal regulations cover 286 of 290 kommuner.

## Origins

Documents per host of their `source`, per layer (the ten largest).

### fundamental

| host | documents |
| --- | ---: |
| data.riksdagen.se | 4 |

### sfs

| host | documents |
| --- | ---: |
| data.riksdagen.se | 11,473 |
| regeringen.se | 3,515 |

### agency

| host | documents |
| --- | ---: |
| foreskrifter.riksarkivet.se | 1,366 |
| skolfs.skolverket.se | 965 |
| transportstyrelsen.se | 709 |
| lagrummet.forsakringskassan.se | 368 |
| regelverk.swedac.se | 189 |
| naturvardsverket.se | 169 |
| domstol.se | 163 |
| socialstyrelsen.se | 126 |
| fi.se | 121 |
| pensionsmyndigheten.se | 83 |
| 55 other hosts | 1,263 |

### case_law

| host | documents |
| --- | ---: |
| rattspraxis.etjanst.domstol.se | 16,516 |

### eu

| host | documents |
| --- | ---: |
| publications.europa.eu | 676 |

### region

| host | documents |
| --- | ---: |
| lansstyrelsen.se | 11,760 |

### municipality

| host | documents |
| --- | ---: |
| docs.netpublicator.com | 111 |
| boras.se | 72 |
| pitea.se | 66 |
| lillaedet.se | 60 |
| gallivare.se | 60 |
| karlshamn.se | 58 |
| trollhattan.se:443 | 56 |
| uddevalla.se | 54 |
| ale.se | 53 |
| lerum.se | 53 |
| 276 other hosts | 5,303 |

### service

| host | documents |
| --- | ---: |
| forsakringskassan.se | 20 |
| polisen.se | 14 |
| migrationsverket.se | 8 |
| transportstyrelsen.se | 7 |
| csn.se | 6 |
| skatteverket.se | 3 |
| 1177.se | 2 |
| naturvardsverket.se | 1 |
| boverket.se | 1 |
| skolverket.se | 1 |
| 3 other hosts | 3 |

## How the text was obtained

| layer | web page or API | PDF text layer | OCR of a scan | no text (metadata and link) |
| --- | ---: | ---: | ---: | ---: |
| fundamental | 4 | 0 | 0 | 0 |
| sfs | 14,431 | 257 | 35 | 265 |
| agency | 298 | 4,472 | 740 | 12 |
| case_law | 16,516 | 0 | 0 | 0 |
| eu | 676 | 0 | 0 | 0 |
| region | 428 | 10,869 | 429 | 34 |
| municipality | 205 | 5,278 | 301 | 162 |
| service | 66 | 0 | 0 | 0 |
| **all** | **32,624** (58.8 %) | **20,876** (37.6 %) | **1,505** (2.7 %) | **473** (0.9 %) |

OCR text is marked `text_source: ocr` in the frontmatter and may contain misread characters; the PDF stays the authoritative source.

## PDFs and OCR

Issuers whose documents rely on a PDF (the text comes from it, or only a PDF is linked), and how many of those PDFs are scans without a readable text layer.

| layer | issuers using PDF | documents | issuers with scans | scanned | read by OCR | still without text |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| agency | 75 | 5,446 | 12 | 743 | 740 | 3 |
| municipality | 282 | 5,847 | 148 | 363 | 301 | 62 |
| region | 21 | 11,698 | 15 | 463 | 429 | 34 |
| sfs | 3 | 293 | 1 | 36 | 35 | 1 |

### Issuers with scanned PDFs

| issuer | documents | scanned | read by OCR |
| --- | ---: | ---: | ---: |
| agency: Centrala studiestödsnämnden | 64 | 4 | 4 |
| agency: Försvarsmakten | 61 | 1 | 1 |
| agency: Konsumentverket | 23 | 1 | 1 |
| agency: Lantmäteriet | 21 | 2 | 1 |
| agency: Naturvårdsverket | 169 | 9 | 9 |
| agency: Polismyndigheten | 80 | 3 | 3 |
| agency: Riksarkivet | 1,366 | 707 | 705 |
| agency: Sametinget | 13 | 1 | 1 |
| agency: Sjöfartsverket | 48 | 7 | 7 |
| agency: Socialstyrelsen | 114 | 4 | 4 |
| agency: Statens energimyndighet | 72 | 3 | 3 |
| agency: Transportstyrelsen | 623 | 1 | 1 |
| municipality: Ale kommun | 53 | 10 | 5 |
| municipality: Alingsås kommun | 37 | 1 | 1 |
| municipality: Arjeplogs kommun | 49 | 8 | 7 |
| municipality: Askersunds kommun | 18 | 6 | 6 |
| municipality: Avesta kommun | 4 | 1 | 1 |
| municipality: Bergs kommun | 26 | 2 | 1 |
| municipality: Bodens kommun | 10 | 6 | 3 |
| municipality: Bollnäs kommun | 10 | 1 | 1 |
| municipality: Boxholms kommun | 20 | 1 | 1 |
| municipality: Bromölla kommun | 38 | 1 | 0 |
| municipality: Dals-Eds kommun | 5 | 1 | 1 |
| municipality: Danderyds kommun | 22 | 1 | 1 |
| municipality: Dorotea kommun | 14 | 1 | 1 |
| municipality: Eda kommun | 27 | 1 | 0 |
| municipality: Ekerö kommun | 35 | 7 | 3 |
| municipality: Eskilstuna kommun | 20 | 1 | 1 |
| municipality: Eslövs kommun | 32 | 3 | 0 |
| municipality: Essunga kommun | 32 | 5 | 4 |
| municipality: Fagersta kommun | 23 | 1 | 1 |
| municipality: Falköpings kommun | 31 | 2 | 2 |
| municipality: Falu kommun | 15 | 1 | 1 |
| municipality: Forshaga kommun | 13 | 3 | 3 |
| municipality: Gagnefs kommun | 4 | 1 | 1 |
| municipality: Gnesta kommun | 20 | 2 | 2 |
| municipality: Grästorps kommun | 19 | 1 | 1 |
| municipality: Gullspångs kommun | 42 | 1 | 1 |
| municipality: Gällivare kommun | 60 | 3 | 3 |
| municipality: Göteborgs Stad | 43 | 1 | 1 |
| municipality: Habo kommun | 7 | 1 | 1 |
| municipality: Hallsbergs kommun | 31 | 7 | 2 |
| municipality: Hallstahammars kommun | 41 | 6 | 6 |
| municipality: Halmstads kommun | 8 | 1 | 0 |
| municipality: Haninge kommun | 16 | 2 | 2 |
| municipality: Haparanda stad | 18 | 1 | 1 |
| municipality: Hedemora kommun | 32 | 2 | 2 |
| municipality: Helsingborgs stad | 10 | 1 | 1 |
| municipality: Herrljunga kommun | 13 | 1 | 1 |
| municipality: Huddinge kommun | 36 | 1 | 1 |
| municipality: Hällefors kommun | 9 | 1 | 1 |
| municipality: Härnösands kommun | 14 | 1 | 1 |
| municipality: Håbo kommun | 27 | 4 | 4 |
| municipality: Hörby kommun | 6 | 1 | 1 |
| municipality: Jokkmokks kommun | 31 | 6 | 6 |
| municipality: Järfälla kommun | 18 | 8 | 7 |
| municipality: Kalix kommun | 25 | 1 | 1 |
| municipality: Kalmar kommun | 39 | 2 | 2 |
| municipality: Katrineholms kommun | 37 | 1 | 1 |
| municipality: Kinda kommun | 14 | 3 | 3 |
| municipality: Klippans kommun | 16 | 1 | 0 |
| municipality: Kramfors kommun | 28 | 5 | 5 |
| municipality: Kristianstads kommun | 31 | 2 | 2 |
| municipality: Kristinehamns kommun | 19 | 4 | 2 |
| municipality: Kungälvs kommun | 37 | 3 | 3 |
| municipality: Kävlinge kommun | 25 | 3 | 3 |
| municipality: Köpings kommun | 7 | 1 | 1 |
| municipality: Laholms kommun | 51 | 8 | 3 |
| municipality: Landskrona stad | 29 | 3 | 3 |
| municipality: Laxå kommun | 6 | 1 | 1 |
| municipality: Leksands kommun | 20 | 1 | 1 |
| municipality: Lerums kommun | 53 | 9 | 5 |
| municipality: Lessebo kommun | 9 | 3 | 3 |
| municipality: Lidingö stad | 22 | 1 | 0 |
| municipality: Lindesbergs kommun | 8 | 1 | 1 |
| municipality: Ljungby kommun | 14 | 1 | 1 |
| municipality: Ljusdals kommun | 21 | 1 | 1 |
| municipality: Ljusnarsbergs kommun | 10 | 1 | 1 |
| municipality: Lomma kommun | 50 | 2 | 2 |
| municipality: Ludvika kommun | 19 | 4 | 4 |
| municipality: Luleå kommun | 12 | 3 | 2 |
| municipality: Lysekils kommun | 15 | 1 | 1 |
| municipality: Malung-Sälens kommun | 4 | 1 | 1 |
| municipality: Mariestads kommun | 24 | 1 | 1 |
| municipality: Markaryds kommun | 12 | 1 | 1 |
| municipality: Marks kommun | 25 | 1 | 1 |
| municipality: Mjölby kommun | 5 | 1 | 0 |
| municipality: Mora kommun | 29 | 2 | 2 |
| municipality: Motala kommun | 33 | 1 | 1 |
| municipality: Munkfors kommun | 6 | 2 | 2 |
| municipality: Mölndals stad | 24 | 3 | 3 |
| municipality: Nacka kommun | 19 | 1 | 1 |
| municipality: Norbergs kommun | 16 | 3 | 3 |
| municipality: Nordanstigs kommun | 8 | 1 | 1 |
| municipality: Norsjö kommun | 16 | 2 | 1 |
| municipality: Nykvarns kommun | 18 | 1 | 0 |
| municipality: Nyköpings kommun | 33 | 1 | 1 |
| municipality: Nynäshamns kommun | 39 | 3 | 3 |
| municipality: Osby kommun | 5 | 1 | 1 |
| municipality: Ovanåkers kommun | 6 | 3 | 3 |
| municipality: Piteå kommun | 66 | 1 | 1 |
| municipality: Rättviks kommun | 26 | 2 | 1 |
| municipality: Sala kommun | 31 | 1 | 1 |
| municipality: Salems kommun | 11 | 1 | 1 |
| municipality: Sjöbo kommun | 6 | 1 | 1 |
| municipality: Skövde kommun | 17 | 4 | 4 |
| municipality: Smedjebacken kommun | 39 | 2 | 2 |
| municipality: Sorsele kommun | 32 | 4 | 4 |
| municipality: Sotenäs kommun | 20 | 2 | 2 |
| municipality: Storfors kommun | 7 | 6 | 6 |
| municipality: Strängnäs kommun | 31 | 2 | 2 |
| municipality: Strömstads kommun | 48 | 4 | 4 |
| municipality: Strömsunds kommun | 9 | 1 | 0 |
| municipality: Sundsvalls kommun | 18 | 4 | 4 |
| municipality: Surahammars kommun | 35 | 2 | 2 |
| municipality: Svalöv kommun | 27 | 13 | 13 |
| municipality: Svenljunga kommun | 28 | 2 | 2 |
| municipality: Säffle kommun | 20 | 2 | 2 |
| municipality: Sävsjö kommun | 3 | 1 | 1 |
| municipality: Söderhamns kommun | 33 | 4 | 4 |
| municipality: Söderköpings kommun | 11 | 1 | 1 |
| municipality: Södertälje kommun | 10 | 1 | 0 |
| municipality: Sölvesborg kommun | 34 | 1 | 1 |
| municipality: Timrå kommun | 48 | 4 | 4 |
| municipality: Tingsryds kommun | 10 | 3 | 3 |
| municipality: Tjörns kommun | 15 | 1 | 1 |
| municipality: Tomelilla kommun | 26 | 1 | 1 |
| municipality: Torsås kommun | 4 | 1 | 1 |
| municipality: Trelleborgs kommun | 8 | 1 | 1 |
| municipality: Trollhättans stad | 56 | 20 | 13 |
| municipality: Tyresö kommun | 9 | 1 | 0 |
| municipality: Töreboda kommun | 15 | 1 | 1 |
| municipality: Ulricehamns kommun | 11 | 1 | 0 |
| municipality: Upplands Väsby kommun | 30 | 1 | 1 |
| municipality: Uppsala kommun | 24 | 1 | 1 |
| municipality: Vaggeryds kommun | 12 | 1 | 1 |
| municipality: Valdemarsviks kommun | 23 | 5 | 3 |
| municipality: Varbergs kommun | 42 | 2 | 1 |
| municipality: Vaxholms stad | 4 | 1 | 1 |
| municipality: Vilhelmina kommun | 24 | 1 | 1 |
| municipality: Vindelns kommun | 17 | 1 | 1 |
| municipality: Vänersborgs kommun | 38 | 1 | 1 |
| municipality: Värmdö kommun | 25 | 4 | 3 |
| municipality: Västerås stad | 23 | 2 | 1 |
| municipality: Vårgårda kommun | 21 | 4 | 4 |
| municipality: Ydre kommun | 13 | 2 | 2 |
| municipality: Ystads kommun | 14 | 1 | 1 |
| municipality: Älmhults kommun | 6 | 2 | 2 |
| municipality: Älvdalens kommun | 9 | 1 | 1 |
| municipality: Ånge kommun | 9 | 2 | 2 |
| municipality: Åre kommun | 31 | 3 | 3 |
| municipality: Årjängs kommun | 21 | 4 | 4 |
| municipality: Åstorps kommun | 29 | 2 | 2 |
| municipality: Ödeshögs kommun | 14 | 1 | 1 |
| municipality: Örebro kommun | 36 | 2 | 2 |
| municipality: Örkelljunga kommun | 10 | 1 | 1 |
| municipality: Örnsköldsviks kommun | 9 | 1 | 0 |
| municipality: Östhammars kommun | 22 | 3 | 3 |
| municipality: Överkalix kommun | 16 | 5 | 5 |
| municipality: Övertorneå kommun | 17 | 1 | 1 |
| region: Länsstyrelsen i Blekinge län | 983 | 123 | 112 |
| region: Länsstyrelsen i Dalarnas län | 575 | 23 | 22 |
| region: Länsstyrelsen i Gotlands län | 92 | 2 | 2 |
| region: Länsstyrelsen i Jämtlands län | 1,657 | 25 | 19 |
| region: Länsstyrelsen i Kalmar län | 1,422 | 86 | 81 |
| region: Länsstyrelsen i Kronobergs län | 365 | 81 | 80 |
| region: Länsstyrelsen i Norrbottens län | 752 | 2 | 2 |
| region: Länsstyrelsen i Södermanlands län | 365 | 44 | 44 |
| region: Länsstyrelsen i Uppsala län | 393 | 8 | 8 |
| region: Länsstyrelsen i Västerbottens län | 186 | 2 | 2 |
| region: Länsstyrelsen i Västernorrlands län | 548 | 14 | 14 |
| region: Länsstyrelsen i Västmanlands län | 165 | 5 | 5 |
| region: Länsstyrelsen i Västra Götalands län | 265 | 11 | 8 |
| region: Länsstyrelsen i Örebro län | 1,801 | 19 | 18 |
| region: Länsstyrelsen i Östergötlands län | 290 | 18 | 12 |
| sfs: Utrikesdepartementet | 286 | 36 | 35 |

## Public services

66 services (8 templates for every kommun or region) from the curated list `collector/data/services.json`.

| issuer | services |
| --- | ---: |
| Försäkringskassan | 20 |
| Polismyndigheten | 14 |
| Migrationsverket | 8 |
| Transportstyrelsen | 7 |
| Centrala studiestödsnämnden | 6 |
| Skatteverket | 3 |
| 1177 | 2 |
| Socialstyrelsen | 2 |
| Arbetsförmedlingen | 1 |
| Boverket | 1 |
| Naturvårdsverket | 1 |
| Skolverket | 1 |

| topic | services |
| --- | ---: |
| family | 15 |
| legal | 14 |
| work | 12 |
| social_support | 11 |
| education | 9 |
| health | 9 |
| migration | 9 |
| vehicles | 8 |
| business | 6 |
| housing | 3 |
| tax | 3 |
| environment | 1 |

### Source pages

66 source pages checked: 56 ok, 0 moved, 0 dead, 10 failed (`sources/services-manifest.json`, written by the weekly services sync). A moved page redirects elsewhere and its curated `source` should be updated; a dead page answers 404 or 410; a failed page could not be read. The corpus keeps the last text read from a page that is moved, dead or failed.

Failed:

- asyl: https://www.migrationsverket.se/robots.txt: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1035)> (https://www.migrationsverket.se/du-vill-ansoka/internationellt-skydd-asyl.html)
- forskola: https://www.skolverket.se/robots.txt: <urlopen error [Errno 101] Network is unreachable> (https://www.skolverket.se/styrning-och-ansvar/regler-och-ansvar/ansvar-i-skolfragor/ratt-till-forskola)
- framlingspass-resedokument: https://www.migrationsverket.se/robots.txt: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1035)> (https://www.migrationsverket.se/du-vill-ansoka/framlingspass-och-resedokument.html)
- hemtjanst: https://aldreguiden.se/robots.txt redirects to another host: https://www.aldreguiden.se/robots.txt (https://aldreguiden.se/mer-om-aldreomsorg/rattigheter/)
- permanent-uppehallstillstand: https://www.migrationsverket.se/robots.txt: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1035)> (https://www.migrationsverket.se/du-vill-ansoka/permanent-uppehallstillstand.html)
- svenskt-medborgarskap: https://www.migrationsverket.se/robots.txt: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1035)> (https://www.migrationsverket.se/du-vill-ansoka/svenskt-medborgarskap.html)
- uppehallstillstand-arbete: https://www.migrationsverket.se/robots.txt: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1035)> (https://www.migrationsverket.se/du-vill-ansoka/arbeta.html)
- uppehallstillstand-familj: https://www.migrationsverket.se/robots.txt: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1035)> (https://www.migrationsverket.se/du-vill-ansoka/bo-med-nagon.html)
- uppehallstillstand-studier: https://www.migrationsverket.se/robots.txt: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1035)> (https://www.migrationsverket.se/du-vill-ansoka/studera.html)
- visering-besok: https://www.migrationsverket.se/robots.txt: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1035)> (https://www.migrationsverket.se/du-vill-ansoka/besoka-sverige.html)

## Quality and accuracy

### Corpus audit

- Documents checked: 55,478
- Schema errors: 0; duplicate ids: 0; path mismatches: 0
- Text-quality flags: print_only 264, replacement_character 100, short_body 555
- Amendment references (`amended_by`, `amended_through`, `reprinted_by`) to documents not in the corpus: 40,270 of 40,331 (mostly older amending acts, which are not collected as documents of their own)

### SFS text against the official PDF

Riksdagen's text of each statute is compared word by word with the printed SFS PDF (`sources/sfs-pdf-verification.json`).

- Statuses: amended 513, differs 47, match 635, no_corpus_document 12,240, print_only 8, repealed 104
- Of 682 statutes printed in their current wording, 93.1 % match the print (word coverage at least 0.97).

### OCR accuracy

Measured on 47 official PDFs that have a text layer, read a second time by OCR and compared with the text layer (`sources/ocr-calibration.json`, 2026-10-31T17:37:02Z). Pages rendered from a text layer are cleaner than paper scans, so these numbers are an upper bound for the scanned PDFs read by OCR.

| measure | mean | median | lowest |
| --- | ---: | ---: | ---: |
| word recall (text-layer words OCR found) | 95.5 % | 95.9 % | 90.8 % |
| word precision (OCR words in the text layer) | 94.2 % | 94.6 % | 74.4 % |
| character similarity | 91.8 % | 97.0 % | 63.8 % |

