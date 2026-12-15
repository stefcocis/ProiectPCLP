# Calculator de calorii și rețete

## 1. Descrierea proiectului

**Calculator de calorii și rețete** este o aplicație desktop dezvoltată în Python, care funcționează ca un jurnal nutrițional personal: fiecare utilizator își notează mesele (alimentul, gramajul, ziua și ora), iar aplicația calculează valorile nutriționale și afișează rezumatul fiecărei zile.

Valorile urmărite sunt, pentru fiecare aliment la 100 g și pentru fiecare masă: **valoarea energetică (kcal), proteinele, grăsimile, carbohidrații și fibrele**.

Aplicația este organizată pe trei straturi, astfel încât calculele să nu depindă de modul de afișare:
* **Logica aplicației (`logica.py`):** funcții fără `input()` și `print()`, care primesc date prin parametri, întorc un rezultat și ridică `ValueError` la date invalide (calcule nutriționale, validarea datelor, rezumate, parole).
* **Stocarea datelor (`stocare.py`):** bază de date relațională locală **SQLite** (`date.db`), gestionată de clasa `BazaDeDate`, creată automat la prima pornire.
* **Două interfețe pentru aceleași date:**
  * **aplicația în terminal** (`main.py`), cu meniuri numerotate;
  * **interfața grafică** (`interfata.py`), realizată cu biblioteca standard **`tkinter`**, cu calendar pentru alegerea datei și a orei și paletă de culori proprie.

Ambele interfețe folosesc aceeași logică și aceeași bază de date, deci un cont creat în terminal poate fi folosit și în interfața grafică.

> Aplicația este un instrument de evidență: nu conține planuri de slăbire sau de creștere în greutate și nu oferă recomandări medicale sau nutriționale.

---

## 2. Structura proiectului
```text
ProiectPCLP/
├── main.py                    # Aplicația în terminal (punctul principal de intrare)
├── interfata.py               # Interfața grafică Tkinter (logare, mese, calendar, rezumat)
├── logica.py                  # Logica aplicației: calcule, validări, rezumate, parole
├── stocare.py                 # Baza de date SQLite (clasa BazaDeDate) și citirea catalogului
├── alimente.json              # Catalogul comun: 56 de alimente cu valori reale la 100 g
├── verificari.py              # Verificări automate pentru logică și baza de date
├── exercitii_l3.py            # Exercițiile din laboratorul 3
├── verificari_exercitii.py    # Verificările pentru exercițiile din laboratorul 3
├── sarcini.py                 # Exercițiul cu lista de sarcini din laboratorul 2
├── Fisa_echipei.docx          # Fișa echipei (temă, cerințe, probe de acceptare)
├── Documentatie_proiect.docx  # Documentația proiectului
├── .gitignore                 # Fișierele care nu se urcă pe GitHub (.venv, date.db etc.)
└── README.md                  # Acest fișier
```

Fișierul **`date.db`** (baza de date cu conturile și mesele) se creează automat la prima pornire și **nu** este urcat pe GitHub, fiind trecut în `.gitignore`.

---

## 3. Instrucțiuni complete de rulare

### Cerințe preliminare
* **Python 3.13** instalat pe sistem (proiectul a fost dezvoltat și testat cu Python 3.13.16, pe Windows).
* Nu este necesară conexiunea la internet.
* **Nu există dependențe externe:** aplicația folosește doar module din biblioteca standard Python (`tkinter`, `sqlite3`, `json`, `hashlib`, `secrets`, `datetime`, `calendar`, `getpass`, `pathlib`).

### Pasul 1: Descărcarea proiectului
Clonează depozitul de pe GitHub și deschide folderul în **PyCharm** (sau într-un terminal):
```bash
git clone https://github.com/stefcocis/ProiectPCLP.git
cd ProiectPCLP
```

### Pasul 2: Crearea mediului virtual
În PyCharm: **Settings → Project → Python Interpreter → Add Interpreter → Add Local Interpreter → Virtualenv**, cu locația `.venv` în folderul proiectului și baza Python 3.13.

Din terminal (Windows), echivalentul este:
```bash
py -3.13 -m venv .venv
.venv\Scripts\activate
```
Nu este nevoie de `pip install`, deoarece proiectul nu are dependențe externe.

### Pasul 3: Verificarea proiectului (opțional)
Rulează verificările automate; fiecare fișier afișează un mesaj de confirmare dacă toate verificările trec:
```bash
python verificari.py
python verificari_exercitii.py
```
*(În PyCharm: click dreapta pe **`verificari.py` → Run 'verificari'**.)*

`verificari.py` lucrează pe o bază de date temporară, în memorie, deci nu modifică `date.db`.

### Pasul 4: Pornirea aplicației în terminal
```bash
python main.py
```
*(În PyCharm: click dreapta pe **`main.py` → Run 'main'**.)*

La prima pornire se creează automat fișierul **`date.db`**, împreună cu tabelele necesare, iar catalogul de 56 de alimente din `alimente.json` este copiat în baza de date.

### Pasul 5: Pornirea interfeței grafice
```bash
python interfata.py
```
*(În PyCharm: click dreapta pe **`interfata.py` → Run 'interfata'**.)*

### Pasul 6: Primul cont
Baza de date pornește fără conturi. Alege **„Cont nou”** (în terminal, opțiunea `2`; în interfața grafică, butonul **„Vreau cont nou”**) și introdu un nume de utilizator și o parolă de cel puțin 6 caractere. Contul rămâne salvat și poate fi folosit în ambele interfețe.

---

## 4. Funcționalități implementate

### 4.1. Logica aplicației (`logica.py`)
* **Calculul valorilor nutriționale:** `valori_pentru_cantitate` calculează valorile pentru orice gramaj, pornind de la valorile la 100 g (de exemplu, 200 g dintr-un aliment cu 50 kcal/100 g dau 100 kcal).

* **Validarea datelor:** gramajul (`citeste_grame` acceptă și virgula zecimală, de exemplu `150,5`), data și ora în formatul `AAAA-LL-ZZ HH:MM` (`citeste_data_ora`), ziua în formatul `AAAA-LL-ZZ` (`citeste_zi`), numele alimentelor și valorile nutriționale. Mesele cu dată din viitor sunt respinse.

* **Rezumate:** `total_pe_zi` adună valorile meselor dintr-o zi, iar `medie_zilnica` calculează media pe zilele care au cel puțin o masă (pentru o listă goală întoarce valori 0, fără împărțire la zero).

* **Rețete:** `valori_reteta` calculează valorile totale și valorile la 100 g pentru o listă de ingrediente cu gramaje.

* **Căutarea alimentelor:** `cauta_alimente` caută după o parte din nume, fără a ține cont de literele mari și mici.

### 4.2. Baza de date (`stocare.py`, clasa `BazaDeDate`)
* **Crearea automată a schemei SQLite:** la pornire se creează, dacă nu există, cele 3 tabele:
  * `utilizatori` (`id`, `nume`, `sare`, `hash`) – conturile utilizatorilor, cu nume unic;
  * `alimente` (`id`, `utilizator_id`, `nume`, `categorie`, `sursa`, `kcal`, `proteine`, `grasimi`, `carbohidrati`, `fibre`) – catalogul comun (`utilizator_id` gol) și alimentele proprii ale fiecărui utilizator;
  * `mese` (`id`, `utilizator_id`, `aliment_id`, `nume`, `grame`, `data_ora`, `kcal`, `proteine`, `grasimi`, `carbohidrati`, `fibre`) – mesele, cu valorile calculate în momentul adăugării.

* **Date separate pentru fiecare utilizator:** fiecare interogare filtrează după `utilizator_id`, deci un utilizator nu vede și nu poate șterge mesele sau alimentele altui utilizator.

* **Mesele își păstrează valorile:** fiecare masă salvează numele și valorile calculate, astfel încât ștergerea ulterioară a unui aliment propriu nu modifică istoricul meselor.

### 4.3. Autentificarea și securitatea conturilor (`logica.py`, `stocare.py`)
* **Crearea conturilor:** numele nu poate fi gol, parola trebuie să aibă cel puțin 6 caractere și trebuie confirmată, iar un nume deja folosit este refuzat (constrângerea `UNIQUE`).

* **Parolele nu sunt salvate în clar:** pentru fiecare cont se generează o „sare” aleatorie (`secrets.token_hex`), iar parola este transformată cu **PBKDF2-HMAC-SHA256** (100.000 de iterații, `hashlib.pbkdf2_hmac`). În baza de date ajung doar sarea și rezultatul (hash-ul).

* **Verificarea la autentificare:** parola introdusă este transformată din nou cu aceeași sare, iar rezultatul este comparat cu `secrets.compare_digest`. La date greșite se afișează mesajul „Utilizator sau parola gresita.”, fără a preciza care dintre ele e greșită.

### 4.4. Catalogul de alimente (`alimente.json`)
* **56 de alimente** grupate în 5 categorii: carne, pește și ouă (16); carbohidrați și cereale (16); lactate (9); grăsimi, nuci și semințe (8); fructe și legume (7).

* **Valori reale:** pentru alimentele generice, din baza **USDA FoodData Central**; pentru produsele care diferă după marcă (iaurt grecesc, skyr, brânzeturi, pâine, pudră proteică), de pe etichetele producătorilor. Sursa este trecută pentru fiecare aliment.

* **Carbohidrații sunt trecuți fără fibre**, ca pe etichetele din Uniunea Europeană; fibrele au coloana lor.

* **Alimente proprii:** fiecare utilizator își poate adăuga alimente cu valorile de pe etichetă (vizibile doar pentru el) și le poate șterge. Alimentele din catalogul comun nu pot fi șterse.

### 4.5. Aplicația în terminal (`main.py`)
* **Meniul de pornire:** Autentificare, Cont nou, Ieșire.

* **Meniul utilizatorului:**
  1. **Adaugă o masă** – căutarea alimentului după nume, alegerea lui din lista numerotată, gramajul și data/ora (Enter înseamnă momentul curent);
  2. **Rezumatul zilei** – tabelul cu ora, alimentul, gramajul și kcal pentru fiecare masă, apoi totalul zilei pentru toți nutrienții;
  3. **Adaugă un aliment nou** – cu valorile la 100 g;
  4. **Șterge un aliment adăugat de mine** – cu confirmare.

* **Datele greșite nu opresc programul:** orice `ValueError` din logică este afișat ca mesaj, iar meniul continuă.

* **Parola:** într-un terminal obișnuit nu apare pe ecran (`getpass`); în consola PyCharm, unde `getpass` nu funcționează, se citește normal.

### 4.6. Interfața grafică (`interfata.py`)
* **Autentificare în doi pași:** mai întâi alegerea între **„Am deja cont”** și **„Vreau cont nou”**, apoi formularul corespunzător, cu căsuța **„Arată parola”** și confirmarea parolei la contul nou. La o eroare, câmpurile de parolă se golesc și cursorul revine în câmpul de parolă.

* **Adăugarea unei mese (panoul din stânga):** căutare cu filtrare pe măsură ce scrii, lista alimentelor (cele proprii marcate cu ★), valorile la 100 g și sursa alimentului selectat, gramajul, data și ora (scrise manual, cu butonul **„Acum”** sau alese din calendar), plus butoanele **„Adaugă masa”**, **„Aliment nou…”** și **„Șterge alimentul meu”**.

* **Rezumatul zilei (panoul din dreapta):** tabelul meselor din ziua aleasă (ora, alimentul, gramajul și cei 5 nutrienți), totalul zilei, trecerea la ziua anterioară sau următoare, butoanele **„Calendar…”** și **„Azi”** și ștergerea mesei selectate.

* **Calendar propriu (clasa `AlegereDataOra`):** construit cu modulul standard `calendar`, cu navigare între luni, alegerea orei și a minutului; zilele din viitor nu pot fi selectate.

* **Aspect:** paletă de culori definită într-un singur loc (dicționarul `CULORI`) și aplicată prin stilurile `ttk` (funcția `aplica_stilul`): bej `#E9E4E0`, albastru închis `#172A39`, portocaliu `#FC563C`, gri `#6E7575`.

### 4.7. Verificări (`verificari.py`)
* **Intrări valide:** calculul pentru un gramaj, totalul pe zi, valorile unei rețete, verificarea parolei, încărcarea catalogului de 56 de alimente.
* **Intrări invalide:** gramaj negativ sau nenumeric, nume gol, dată în format greșit, masă în viitor, parolă prea scurtă sau greșită, fișier de catalog inexistent.
* **Cazuri-limită:** gramaj de exact 100 g, medie fără mese, zi fără mese, rețetă fără ingrediente, căutare fără rezultate.
* **Baza de date:** cont duplicat refuzat, autentificare corectă și greșită, izolarea datelor între doi utilizatori, adăugarea și ștergerea meselor și a alimentelor proprii.

---

## 5. Limitări cunoscute
* Rețetele se calculează în `logica.py`, dar nu pot fi create încă din aplicație; o rețetă se poate adăuga ca aliment propriu, cu valorile la 100 g.
* Media zilnică este calculată în `logica.py`, dar nu este afișată încă în aplicație.
* Baza de date este locală, deci conturile și mesele nu se sincronizează între calculatoare.

---

## 6. Autor, surse și instrumente
* **Autor:** Cociș Daniel-Ștefan (grupa 434Ba), proiect individual în cadrul disciplinei PCLP3 – Proiect Python.
* **Contribuția autorului:** ideea și cerințele aplicației (stabilite împreună cu coordonatorul), alegerea funcționalităților și a aspectului interfeței, selecția celor 56 de alimente, testarea aplicației pe Windows și organizarea depozitului Git (ramuri și pull requesturi).
* **Valorile nutriționale:** USDA FoodData Central și etichetele producătorilor (sursa fiecărui aliment este trecută în `alimente.json`).
* **Instrumente:** PyCharm, Git și GitHub, precum și un asistent AI, folosit la scrierea codului și a documentației pe baza cerințelor autorului. Detaliile sunt în `Documentatie_proiect.docx`.