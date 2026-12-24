# Două SCARA Epson T6 — simulare educațională în Webots

Model virtual al unei celule de ambalare cu două brațe SCARA, transportor comun și tăvi de sortare. Proiectul demonstrează coordonarea roboților și vizualizarea unei secvențe industriale într-un simulator Webots R2025a.

**[Deschide animația 3D în browser](https://sergiudanstan.github.io/dual-scara-cell-webots/dual_scara.html)**

![Previzualizare animație](site/dual_scara.jpg)

**Stadiu:** exemplu educațional și model de simulare. Nu este un controler pentru roboți/PLC fizici, nu este un produs Epson și nu reprezintă o validare a siguranței funcționale, a distanțelor de protecție, a opririlor sau a conformității unei instalații. Comportamentele de siguranță descrise mai jos există numai în model; nu se utilizează la operarea sau punerea în funcțiune a echipamentelor.

## Demo

Animația 3D este o înregistrare Webots existentă, cu orbită, panoramare, zoom și bară de redare. Viewer-ul folosește WebotsView R2025a de la Cyberbotics și are nevoie de acces la această resursă externă; nu este un simulator complet în browser. Pentru reproducerea integrală a modelului este necesar Webots.

## Conținutul proiectului

- Lume Webots cu două brațe virtuale și flux de ambalare.
- Controloare Python pentru modelul virtual și testare de coordonare.
- Animație HTML5 în folderul `site/`.
- Teste offline pentru modelul matematic, dispecerizare și generarea lumii.

## Pornire în simulator (nu echipamente fizice)

```
webots worlds/dual_scara_cell.wbt
```

Controloarele sunt Python 3, fără pachete suplimentare. La prima rulare Webots descarcă mesh-urile robotului din biblioteca R2025a.

Ca să refaci lumea după o modificare de layout:

```
python3 tools/gen_world.py
```

## Ciclu simulat

1. Banda merge spre nord cu 0,22 m/s. **B1** vede piesa de la opritor. **B5** vede coada plină și oprește alimentarea.
2. PLC-ul dă coloana de preluare robotului care a așezat mai puține piese. Celălalt poate să lucreze doar pe jumătatea lui.
3. Robotul coboară pe piesă, face vidul, ridică, iese din coloană prin punctul intermediar și raportează `clear`. Abia atunci celălalt poate intra.
4. Piesa ajunge într-o alveolă. După 6 piese, tava iese pe banda de nord, iar o tavă goală vine din magazie.
5. În afara celulei tava este golită (piesele se întorc în alimentator) și revine în magazie.

## Evenimente de siguranță simulate

Tabelul păstrează descrierea modelului; valorile și comportamentele nu sunt specificații de siguranță validate.

| Dispozitiv | Efect |
|---|---|
| Gard cu ușă interblocată pe latura de est | Ușa deschisă oprește totul și reține defectul. Închizi ușa și apeși **R**. |
| Tunel pe gura conveiorului | Nu se poate ajunge la robot prin deschiderea benzii. |
| Oprire de urgență | Roboții țin poziția, banda se oprește, defectul rămâne până la **R**. **R** este refuzat cât timp butonul e apăsat. |
| Scanner de zonă la ieșirea tavilor (nord) | Câmp de avertizare 1,4 m: viteză 40 %. Câmp de protecție 0,75 m: oprire de categoria 2, repornire automată la 1,5 s după eliberare. |
| Lampă de semnalizare | Verde = automat, galben = avertizare sau oprire de ciclu, roșu intermitent = defect. |

## Taste în Webots

Click în vederea 3D, apoi:

| Tastă | Acțiune |
|---|---|
| `E` | Oprire de urgență, apăsat / eliberat |
| `D` | Deschide / închide ușa |
| `R` | Reset |
| `P` | Operatorul traversează câmpurile scannerului și se întoarce |
| `S` | Oprire la sfârșit de ciclu / repornire |

Aceleași litere se pot scrie în câmpul `customData` al robotului `cell PLC`.

## Verificări offline și opționale

Evaluare locală (decembrie 2026): 6/6 teste offline au trecut; toate cele 12 surse Python au fost analizate sintactic fără executarea controllerelor. Generatorul a reprodus exact lumea versionată. Testul Webots complet nu a fost rulat în această evaluare.

```
python3 -m pytest -q tests        # or: python3 tests/test_cell.py
tests/run_smoke.sh
```

Testul din `tests/test_cell.py` nu pornește Webots. Verifică cinematica, că fiecare țintă a celulei e în spațiul de lucru, că traiectoriile nu trec pe jumătatea celuilalt robot și că dispecerul alternează preluarea. `tests/run_smoke.sh` rulează lumea în Webots, fără fereastră, și cere ca ambii roboți să așeze cel puțin o piesă, ca eroarea de model direct față de simulator să fie sub 2 mm și ca oprirea de urgență și scannerul să reacționeze.

Pe macOS 27, Webots R2025a raportează fals că porturile 1234–1244 sunt ocupate ([#6976](https://github.com/cyberbotics/webots/issues/6976), corectat în Webots după 3 octombrie 2026, PR 7032). `tests/run_smoke.sh` și `tools/build_site.sh` compilă `tools/webots_connect_fix.c` și îl încarcă cu `DYLD_INSERT_LIBRARIES`. Binarul `.dylib` nu se versiona.

## Program

```
lib/layout.py                 cote, un singur loc
lib/geom.py                   cadre și alegerea cotului
lib/dispatch.py               cine preia următoarea piesă
lib/motion.py                 interpolare în articulații și pe dreaptă
controllers/scara_robot/      același program pe ambii roboți
controllers/cell_plc/         secvențe, siguranță, bandă, tăvi
controllers/operator/         pietonul din câmpul scannerului
protos/ScaraT6Cell.proto      T6-602S; articulațiile pornesc de la 0, controlerul le duce acasă
tools/gen_world.py            scrie worlds/dual_scara_cell.wbt
tools/build_site.sh           înregistrează animația HTML5 din site/
controllers/animation_recorder/  pornește și oprește înregistrarea
controllers/demo_cues/        miniatura și traversarea operatorului
```

PLC-ul și roboții schimbă JSON prin Emitter/Receiver, canalele 1–2 pentru A și 3–4 pentru B.

## Versiuni și licență

Codul propriu păstrează licența MIT ([LICENSE](LICENSE)). Geometria și fișierul PROTO derivat de la Cyberbotics Webots R2025a `ScaraT6` păstrează licența Apache 2.0 ([text upstream reținut](licenses/Webots-R2025a-Apache-2.0.txt)). Sursa și modificările sunt indicate în [protos/ScaraT6Cell.proto](protos/ScaraT6Cell.proto); vezi și [sursa Webots R2025a](https://github.com/cyberbotics/webots/tree/R2025a/projects/robots/epson/scara_t6). Epson și T6-602S sunt mărci ale proprietarilor lor. Nicio licență sau atribuire nu se extinde la materiale terțe în afara termenilor proprii.

Modificările sunt în [CHANGELOG.md](CHANGELOG.md); contribuții în [CONTRIBUTING.md](CONTRIBUTING.md); vulnerabilități în [SECURITY.md](SECURITY.md).
