**13 noiembrie 2026 — Explorarea imaginilor RMN**

Am organizat notebookul de clasificare și am adăugat titluri celor 8 celule.

Am folosit datasetul Brain Tumor MRI Dataset, publicat pe Kaggle de Masoud Nickparvar. Acesta conține clasele glioma, meningioma, notumor și pituitary.

Rezultatele rulării:

- Imagini în Training: 5600.
- Imagini în Testing: 1600.
- Forma batchului: `torch.Size([32, 3, 224, 224])`.
- Erori întâlnite: `SecretNotFoundError` la citirea tokenului Kaggle. Problema a fost rezolvată prin crearea secretului `rmn` și folosirea comenzii `userdata.get("rmn")`.

Preprocesarea configurată include redimensionarea la 224 × 224 pixeli, oglindire orizontală și rotire aleatoare pentru antrenare, transformarea în tensori și normalizarea. Imaginile sunt încărcate în batchuri de câte 32.

În această etapă am pregătit încărcarea datelor. Nu am antrenat încă o rețea neuronală.

Următoarea activitate: verificarea imaginilor corupte și a duplicatelor.


**14 noiembrie 2026 Verificarea datelor și pregătirea listelor pentru experimente**

Am extins notebookul cu celulele 9–13 pentru verificarea citibilității imaginilor, identificarea duplicatelor exacte, analizarea distribuției acestora și pregătirea listelor de fișiere.

Pentru identificarea duplicatelor am calculat amprente SHA-256 din conținutul fișierelor. Rezultatele obținute sunt:

- 153 de grupuri de duplicate exacte;
- 340 de fișiere implicate în aceste grupuri;
- 187 de copii suplimentare, dacă păstrăm un singur reprezentant pentru fiecare conținut;
- 0 grupuri de duplicate exacte comune între Training și Testing;
- 0 grupuri de duplicate exacte cu etichete diferite.

Distribuția rezultatelor este:

| Set | Fișiere inițiale | Conținuturi distincte SHA-256 | Copii suplimentare |
|---|---:|---:|---:|
| Training | 5.600 | 5.429 | 171 |
| Testing | 1.600 | 1.584 | 16 |
| Total | 7.200 | 7.013 | 187 |

Am generat în directorul `rapoarte` următoarele fișiere:

- `training_distinct.csv`: lista celor 5.429 de intrări distincte din Training;
- `testing_original.csv`: lista completă a celor 1.600 de intrări din Testing;
- `testing_distinct.csv`: lista celor 1.584 de intrări distincte din Testing.

Aceste liste conțin căile relative către imagini, setul original, clasa și amprenta SHA-256. Crearea lor nu a modificat sau șters imaginile originale. Loaderele existente citesc încă directoarele inițiale și vor trebui adaptate ulterior.

Verificarea SHA-256 identifică fișiere identice, dar nu identifică neapărat variante redimensionate, recomprimate sau transformate ale aceleiași imagini. De asemenea, nu demonstrează că imaginile provin de la pacienți diferiți.

În celula 13 am căutat fișiere suplimentare care ar putea conține metadate și am inspectat exemple de nume de imagini. Căutarea nu a găsit fișiere candidate, iar până în acest moment nu am identificat o asociere verificată între imagini și pacienți.

Am observat și nume care conțin marcajul `-aug-`. Acesta sugerează posibile imagini augmentate, însă proveniența și transformările lor nu au fost încă verificate.

Nu am separat încă setul de validare și nu am început antrenarea unei rețele.

Următoarele activități sunt clarificarea fișierelor cu marcajul `-aug-`, stabilirea protocolului de împărțire a datelor și adaptarea încărcării imaginilor pentru primele experimente de clasificare.
**21 noiembrie 2026 — Pregătirea seturilor și prima antrenare CNN**

Am continuat notebookul până la celula 24, adăugând împărțirea datelor, încărcarea imaginilor din listele CSV, definirea unui CNN simplu și prima antrenare.

În listele distincte SHA-256 am identificat 100 de intrări Training și 103 intrări Testing cu marcajul `-aug-`. Pentru primul experiment am păstrat separat cele 100 de intrări Training, proveniența variantelor marcate rămânând de clarificat. Imaginile originale au rămas în directoarele lor.

Din cele 5.429 de intrări Training distincte au rămas astfel 5.329 pentru împărțire. Am realizat o separare stratificată pe clase, aproximativ 80% pentru antrenare și 20% pentru validare, folosind `random_state=42`.

| Clasa | Train | Validation |
|---|---:|---:|
| glioma | 1.120 | 280 |
| meningioma | 1.029 | 257 |
| notumor | 1.025 | 256 |
| pituitary | 1.089 | 273 |
| **Total** | **4.263** | **1.066** |

Am verificat lipsa suprapunerilor SHA-256 între Train, Validation și Testing. Împărțirea este la nivel de imagine; independența pacienților între seturi nu este confirmată.

Am generat trei liste suplimentare în `rapoarte`:

- `train.csv`;
- `validation.csv`;
- `training_marcaj_aug_rezervat.csv`.

Am definit clasa `DatasetRMNCSV` și încărcătoare care folosesc aceste liste. Imaginile sunt convertite în RGB și încărcate în batchuri de până la 32, cu dimensiunea de 224 × 224 pixeli. Augmentarea aleatoare este aplicată pentru antrenare, iar validarea folosește redimensionare și normalizare.

Am definit un CNN simplu cu trei straturi convoluționale, cu 16, 32 și 64 de filtre, urmate de straturi de clasificare și Dropout de 0,3. Modelul are 155.300 de parametri și produce patru scoruri pentru fiecare imagine.

Configurația primului experiment:

- funcție de pierdere: `CrossEntropyLoss`;
- optimizator: Adam;
- rata de învățare: `0.001`;
- număr de epoci: 10;
- seed PyTorch: 42;
- rulare pe GPU, prin CUDA.

Rezultatele raportate pentru epoca 10:

| Set | Loss | Acuratețe |
|---|---:|---:|
| Train | 0,3756 | 85,32% |
| Validation | 0,3538 | 87,71% |

Modelul a fost selectat după cea mai mică eroare pe Validation. În această rulare, modelul ales a fost cel din epoca 10. Eroarea de validare a scăzut de la 0,8751 la 0,3538 pe parcursul celor 10 epoci.

Am salvat parametrii modelului ales în `cnn_simplu_best.pth`, istoricul în `istoric.csv` și graficele în `curbe_antrenare.png`.

Aceste rezultate reprezintă primul experiment exploratoriu de clasificare la nivel de imagine. Setul Testing original, cu 1.600 de imagini, a fost păstrat pentru evaluarea finală și nu a fost încă folosit pentru calcularea performanței modelului.

Următoarea activitate: calcularea matricei de confuzie și a indicatorilor precision, recall și F1-score pe Validation, pentru identificarea claselor pe care modelul le confundă.

**21 - 28 noiembrie 2026 — Reluarea CNN-ului și antrenarea ResNet18**

Am repetat antrenarea CNN-ului simplu pentru 10 epoci. Modelul selectat a fost cel din epoca 10, cu loss de validare 0,3623 și acuratețe de 86,49%. Prima rulare obținuse 87,71% pe Validation. Aceste rezultate aparțin unor rulări diferite și le păstrez separat.

Am adăugat un al doilea model de clasificare, ResNet18, pornind de la greutățile preantrenate pe ImageNet, varianta `IMAGENET1K_V1`. Am înlocuit stratul final pentru cele patru clase: glioma, meningioma, notumor și pituitary.

Am reutilizat listele `train.csv` și `validation.csv`, cu 4.263 de imagini pentru antrenare și 1.066 pentru validare. La încărcarea listelor am verificat amprentele SHA-256 ale imaginilor și lipsa duplicatelor exacte comune între cele două liste. Am păstrat transformările folosite în experimentul CNN.

Configurația experimentului ResNet18:

- ajustarea parametrilor tuturor straturilor;
- funcție de pierdere: `CrossEntropyLoss`;
- optimizator: Adam;
- rata de învățare: `0.0001`;
- număr de epoci: 10;
- batchuri de până la 32 de imagini;
- seed PyTorch: 42;
- rulare pe GPU, prin CUDA.

Rezultatele ResNet18 la epoca selectată:

| Set | Loss | Acuratețe |
|---|---:|---:|
| Train | 0,0170 | 99,46% |
| Validation | 0,0521 | 98,22% |

Am selectat modelul după cea mai mică eroare pe Validation. Modelul ales a fost cel din epoca 10. Cea mai mare acuratețe de validare observată în timpul antrenării a fost 98,31%, la epoca 8, însă criteriul de selecție a rămas eroarea de validare.

Am continuat evaluarea prin calcularea indicatorilor precision, recall și F1-score pe clase și prin generarea matricei de confuzie. Am salvat raportul în `raport_validation.txt`, predicțiile în `predictii_validation.csv`, cazurile clasificate greșit în `erori_validation.csv` și matricea de confuzie în formatele PNG și CSV.

Rezultatele ResNet18 sunt păstrate în folderul `resnet18_20261128_203746_505578_UTC`, împreună cu modelul `resnet18_best.pth`, istoricul antrenării și copiile listelor Train și Validation.

Rezultatele rămân exploratorii, pe o împărțire la nivel de imagine. Independența pacienților între seturi nu este confirmată, iar verificarea SHA-256 nu exclude variante transformate ale aceleiași imagini. Setul Testing nu a fost încă folosit pentru calcularea performanței modelelor.

Următoarea activitate: compararea rezultatelor pe clase ale CNN-ului simplu și ResNet18 și completarea verificărilor privind suprapunerea datelor înaintea evaluării finale.