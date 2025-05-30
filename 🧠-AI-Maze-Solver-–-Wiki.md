Dobrodošli u Wiki stranicu projekta **AI Maze Solver**! Ovdje ćete pronaći detaljne informacije o funkcionalnostima, korištenim tehnologijama, načinu korištenja i strukturi projekta.

---

# 📌 Sadržaj 
- [O projektu](#-o-projektu)
- [Funkcionalnosti](#-funkcionalnosti)
- [Planiranje projekta](#%EF%B8%8F-planiranje-projekta)
- [Algoritmi](#-algoritmi)
- [Instalacija](#%EF%B8%8F-instalacija)
- [Korištenje](#%EF%B8%8F-korištenje)
- [Struktura projekta](#-struktura-projekta)
- [Tim i doprinosi](#-tim-i-doprinosi)
- [Kontakt](#-kontakt)

---

# 🧩 O projektu
**AI Maze Solver** je interaktivna edukativna aplikacija razvijena u sklopu kolegija *Programsko inženjerstvo*. Projekt omogućuje generiranje labirinata različitih težina te njihovo rješavanje korištenjem AI algoritama s vizualizacijom i analizom performansi.

---

# 🎯 Funkcionalnosti
- Generiranje nasumičnih labirinata s prilagodbom težine (easy, medium, hard)
- Rješavanje labirinta algoritmima:
  - BFS (Breadth-First Search)
  - DFS (Depth-First Search)
  - A* (A-star)
- Animirana vizualizacija korak-po-korak
- Prikaz statistike (vrijeme, broj koraka, posjećeni čvorovi)
- Grafičko korisničko sučelje izrađeno u Pygame-u

---

## 🗂️ Planiranje projekta

U sklopu planiranja korištene su dvije tehnike za organizaciju i praćenje zadataka:

### 📌 PERT dijagram
Dijagram prikazuje redoslijed zadataka, međuzavisnosti i kritični put razvoja projekta.

<p align="center">
  <img src="https://raw.githubusercontent.com/Krapic/AI-Maze-Solver/main/docs/PERT-tehnika.png" alt="PERT dijagram toka aktivnosti" width="700"/>
</p>

### 📌 Work Breakdown Structure (WBS)
WBS definira hijerarhijsku razradu svih aktivnosti i komponenti potrebnih za realizaciju projekta.

<p align="center">
  <img src="https://raw.githubusercontent.com/Krapic/AI-Maze-Solver/main/docs/WBS.png" alt="Hijerarhijska razrada zadataka (WBS)" width="700"/>
</p>


---

# 🧠 Algoritmi
## 🔵 BFS
Pretražuje u slojevima i garantira najkraći put.

## 🔴 DFS
Ide duboko u jedan smjer. Brz, ali ne jamči optimalnost.

## ⭐ A*
Kombinira stvarnu udaljenost i heuristiku (npr. Manhattan) za inteligentno usmjeravanje pretrage.

---

# ⚙️ Instalacija
1. Klonirajte repozitorij:
   ```bash
   git clone https://github.com/Krapic/AI-Maze-Solver.git
   ```
2. Preporučeno: kreirajte virtualno okruženje
   ```bash
   python -m venv venv
   source venv/bin/activate  # ili venv\Scripts\activate na Windowsu
   ```
3. Instalirajte ovisnosti:
   ```bash
   pip install -r requirements.txt
   ```

---

# 🕹️ Korištenje
1. Pokrenite aplikaciju:
   ```bash
   python src/main.py
   ```
2. Odaberite algoritam i težinu u sučelju.
3. Kliknite “Riješi” i pratite animaciju.
4. Pregledajte statistiku i usporedite učinkovitost.

---

# 📁 Struktura projekta
```
AI-Maze-Solver/
├── docs/                        # Dokumentacija i mediji (slike, GIF-ovi za prezentaciju)
│   ├── wbs.png                  # Hijerarhijska podjela svih projektnih zadataka
│   ├── pert-dijagram.png        # Pert dijagram s vremenskim prikazom zadataka
│   └── README.md                # Ovaj README dokument projekta 
├── requirements.txt             # Popis potrebnih Python paketa (ovisnosti)
├── README.md
├── src/                         # Izvorni kod aplikacije 
│   ├── main.py                  # Glavna skripta za pokretanje aplikacije 
│   ├── maze_generator/          # Kod za generiranje nasumičnih labirinata 
│   │   ├── __init__.py
│   │   ├── generator.py
│   ├── algorithms/              # Implementacije algoritama (BFS, DFS, A*)
│   │   ├── __init__.py
│   │   ├── bfs.py               # Implementacija BFS (Breadth-First Search)
│   │   ├── dfs.py               # Implementacija DFS (Depth-First Search)
│   │   ├── astar.py             # A* algoritam s heuristikama
│   ├── visualization/           # Kod za korisničko sučelje i vizualizaciju labirinta
│   │   ├── __init__.py
│   │   ├── pygame_ui.py         # Glavni modul za korisničko sučelje (UI) u Pygame-u
│   ├── performance/
│   │   ├── __init__.py
│   │   └── stats.py             # Funkcije za mjerenje vremena, broja posjećenih čvorova, duljine pronađenog puta
│   └── integration/             # Brine se da su sve komponente konzistentno povezane
│       ├── __init__.py
│       └── integrator.py
└── tests/                       # Sve testne skripte za validaciju projekta
    ├── test_generator.py
    ├── test_bfs_dfs.py
    ├── test_astar.py
    ├── test_visualization.py
    └── test_integration.py            
```
---

## 👥 Tim i doprinosi
Projekt AI Maze Solver rezultat je timskog rada i entuzijazma šestero studenata računarstva koji su udružili svoja znanja i vještine kako bi kreirali naprednu, vizualno privlačnu i edukativnu aplikaciju temeljenu na algoritmima umjetne inteligencije.

### 🔧 Članovi tima i njihove odgovornosti:
#### Frane Krapić
- Tehnički voditelj projekta i autor glavne aplikacijske logike koja povezuje sve komponente, od generiranja labirinta, pokretanja algoritama i upravljanja stanjima aplikacije, do integracije vizualizacije i prikaza statistike.
Razvio je kompletno interaktivno korisničko sučelje u Pygame-u, uključujući sustav izbornika, vizualizaciju stanja algoritma u stvarnom vremenu, te bočni panel sa živim i završnim statistikama (vrijeme izvršavanja, broj posjećenih čvorova, duljina puta).
Osigurao je robusnu strojnu logiku za upravljanje stanjima (FSM), obradu korisničkog unosa, rukovanje prekidima, kao i elegantno prebacivanje između težina labirinta i algoritama.
Posebno je pažnju posvetio vizualnom aspektu korisničkog iskustva, omogućujući animirano praćenje rada algoritama uz jasan prikaz svakog koraka – čime aplikacija postaje jednako edukativna i zabavna.
- Tehnologije: Python, Pygame, OOP, vizualizacija algoritama, upravljanje stanjima, performanse i UX dizajn

#### Leonardo Ilinović
- Autor sustava za generiranje nasumičnih labirinata, s prilagodljivom razinom težine (easy, medium, hard). Implementirao je naprednu varijantu Primovog algoritma za stvaranje povezane mreže prolaza unutar labirinta, uz posebnu pozornost na odabir početne i izlazne točke, osiguravajući pritom rješivost i raznolikost svake instance.
Dodatno je implementirao mehanizam za otkrivanje i automatsko rješavanje rubnih slučajeva – kada standardni izlaz ne postoji, izlaz se dinamički pozicionira na dostupnom rubu ili, u krajnjem slučaju, redefinira.
- Tehnologije: Python, Primov algoritam, algoritamski dizajn, obrada rubnih slučajeva, modularna arhitektura

#### Josip Bulić
- Zaslužan za razvoj sustava jediničnih testova (unittest) koji provjerava ispravnost generiranih labirinata kroz više razina:
  - Dimenzije i format labirinta
  - Postojanje prohodnog puta od početka do kraja
  - Povezanost svih prohodnih ćelija
  - Valjanost vrijednosti u matrici (samo 0 i 1)
- Implementirao je i algoritam za provjeru povezanosti putem BFS-a, osiguravajući da su svi dijelovi labirinta dostupni iz početne točke –> ključna pretpostavka za ispravnost algoritama pretraživanja.
- Osim testova, Josip je postavio automatsku CI integraciju koristeći GitHub Actions, konfiguriravši workflow koji uključuje:
  - Automatsku instalaciju ovisnosti
  - Analizu koda pomoću flake8
  - Pokretanje testova pomoću pytest
- Time je osigurao da svaki novi commit/pull request prođe kroz automatiziranu validaciju koda i funkcionalnosti, čime se povećava pouzdanost i profesionalnost razvoja.
- Tehnologije: Python, unittest, pytest, flake8, BFS validacija, GitHub Actions, CI/CD

#### Nika Nasteski
- Odgovorna za implementaciju BFS algoritma, koji je razvijen kao Python generator, omogućujući korak-po-korak izvođenje algoritma u stvarnom vremenu. Time je omogućena potpuna integracija s vizualizacijom u GUI-u, pri čemu svaki posjećeni čvor i trenutna putanja mogu biti prikazani tijekom pretrage.
Osim same logike pretrage, ugradila je i mehanizam za prekid algoritma nakon definiranog vremenskog limita, kao i sigurnu rekonstrukciju putanje korištenjem parent_map, što omogućuje lako praćenje i prikaz rješenja.
Kod je modularno strukturiran i spreman za testiranje, što je dodatno naglašeno kroz pisanje jediničnih testova za različite konfiguracije labirinta, uključujući slučajeve s nedostupnim ciljem.
- Tehnologije: Python, algoritmi grafova, generatori, vizualizacija stanja, testiranje vremenskih ograničenja

#### Viktor Švast
- Razvio je naprednu i visoko optimiziranu implementaciju A* algoritma za pretragu puta, koristeći Manhattan heuristiku i prioritetnu listu (min-heap) za efikasno upravljanje čvorovima otvorene liste.
Njegova implementacija podržava vizualizaciju pretrage u stvarnom vremenu, uz kontinuirano izvještavanje o trenutačnom čvoru, već posjećenim čvorovima i trenutnoj putanji, što omogućuje potpunu integraciju u animirani prikaz algoritma.
U kod je ugrađen detaljan statistički nadzor: broj posjećenih čvorova i ukupno trajanje izvođenja prate se u svakom trenutku, a podržano je i vremensko ograničenje za rješavanje, s preciznim rukovanjem time-out situacijama i bespovratnim pretragama.
Njegov rad ističe se i po modularnosti i čitljivosti koda, što omogućuje lako proširenje na dodatne heuristike (npr. euklidska udaljenost) i upotrebu u složenijim topologijama.
- Tehnologije: Python, A algoritam, heurističko pretraživanje, heapq, performanse i statistika algoritama

#### Damjan Antunović
- Zadužen za implementaciju DFS algoritma kao generativnog procesa koji omogućuje korak-po-korak izvođenje i interaktivnu vizualizaciju napretka kroz labirint. Njegova verzija DFS-a koristi eksplicitni stog, vlastitu parent mapu za kasniju rekonstrukciju puta i dinamičku kontrolu vremenskog ograničenja, čime se osigurava stabilno ponašanje i pri složenijim labirintima.
Implementacija podržava detaljno praćenje obilaska čvorova i nudi konzistentnu integraciju s grafičkim prikazom stanja algoritma. Posebna pozornost posvećena je učinkovitom rukovanju dubokim rekurzijskim putevima i slučajevima kada rješenje ne postoji.
Njegov kod odlikuje se jasnoćom i modularnošću, što omogućuje jednostavno testiranje, proširenje i ponovnu upotrebu u drugim AI sustavima temeljenim na grafovima.
- Tehnologije: Python, DFS algoritam, algoritmi grafova, vremensko upravljanje, generativni pristup

🔬 Kroz timsku suradnju, code review sesije i iterativni razvoj, projekt je razvijen u duhu najboljih praksi softverskog inženjerstva. Svaki član tima doprinio je specifičnim znanjem iz područja umjetne inteligencije, algoritama, vizualizacije, testiranja i automatizacije razvoja.

---

# 📬 Kontakt
Za pitanja ili sugestije obratite nam se putem GitHub Issues ili direktno autorima projekta.

---

Hvala na posjeti! 😊