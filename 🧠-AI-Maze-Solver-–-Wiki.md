
Dobrodošli u Wiki stranicu projekta **AI Maze Solver**! Ovdje ćete pronaći detaljne informacije o funkcionalnostima, korištenim tehnologijama, načinu korištenja i strukturi projekta.

---

# 📌 Sadržaj
- [O projektu](https://chatgpt.com/c/67da8f64-1894-800f-ac1b-cc0d2a823e2b?model=gpt-4o#o-projektu)
- [Funkcionalnosti](https://chatgpt.com/c/67da8f64-1894-800f-ac1b-cc0d2a823e2b?model=gpt-4o#funkcionalnosti)
- [Algoritmi](https://chatgpt.com/c/67da8f64-1894-800f-ac1b-cc0d2a823e2b?model=gpt-4o#algoritmi)
- [Instalacija](https://chatgpt.com/c/67da8f64-1894-800f-ac1b-cc0d2a823e2b?model=gpt-4o#instalacija)
- [Korištenje](https://chatgpt.com/c/67da8f64-1894-800f-ac1b-cc0d2a823e2b?model=gpt-4o#kori%C5%A1tenje)
- [Struktura projekta](https://chatgpt.com/c/67da8f64-1894-800f-ac1b-cc0d2a823e2b?model=gpt-4o#struktura-projekta)
- [Doprinos](https://chatgpt.com/c/67da8f64-1894-800f-ac1b-cc0d2a823e2b?model=gpt-4o#doprinos)
- [Kontakt](https://chatgpt.com/c/67da8f64-1894-800f-ac1b-cc0d2a823e2b?model=gpt-4o#kontakt)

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
   git clone https://github.com/korisnicko-ime/AI-Labirint-Project.git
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

# 🤝 Doprinos
Projekt je razvijen timski. Svi komentari su dobrodošli, poboljšanja i pull requestovi.

Ako želite doprinijeti:
1. Forkajte projekt
2. Kreirajte vlastitu granu
3. Napravite izmjene
4. Otvorite Pull Request

---

# ## 📬 Kontakt
Za pitanja ili sugestije obratite nam se putem GitHub Issues ili direktno autorima projekta.

---

Hvala na posjeti! 😊