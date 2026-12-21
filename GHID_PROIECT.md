# Ghid Pas-cu-Pas: Proiect de Analiză de Marketing

Acest ghid îți oferă un plan structurat, de la început până la publicarea pe GitHub, pentru a realiza analiza de marketing pe setul de date `Dummy Data HSS.csv`. Nu conține rezultatele analizei — scopul este să execuți tu fiecare etapă, să interpretezi cifrele și să formulezi concluziile.

---

## 0. Pregătirea mediului și structura recomandată a proiectului

Înainte de a începe analiza, organizează folderul proiectului astfel încât să arate profesionist într-un repository GitHub.

### Structură sugerată

```text
marketing-analysis/
├── data/
│   ├── raw/
│   │   └── Dummy Data HSS.csv          # Datele originale, nemodificate
│   └── processed/
│       └── marketing_clean.csv         # Datele curățate (generate de tine)
├── notebooks/
│   ├── 01_eda_and_cleaning.ipynb       # Explorare, curățare, KPI-uri
│   └── 02_modeling_and_scenarios.ipynb # Regresie/MMM, teste statistice, simulări
├── outputs/
│   └── figures/                        # Graficele finale exportate (.png)
├── reports/
│   └── executive_summary.md            # (Opțional) Raport de business / prezentare
├── .gitignore
├── requirements.txt
└── README.md
```

> **Sfat pentru GitHub:** Dacă nu vrei ca acest fișier (`GHID_PROIECT.md`) să apară în repository-ul public final, adaugă-l în `.gitignore` sau șterge-l după ce termini proiectul.

### Unelte recomandate

- **Opțiunea principală (recomandată pentru analiză statistică + portofoliu):** Python + Jupyter Notebook (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`, `scikit-learn`).
- **Opțiune complementară (pentru vizualizare interactivă):** Power BI, Tableau sau Looker Studio folosind fișierul curățat `marketing_clean.csv` (poți adăuga capturi de ecran ale dashboard-ului în `README.md`).

### Pași inițiali de configurare

1. Mută `Dummy Data HSS.csv` în `data/raw/` (păstrează fișierul original intact; nu îl suprascrie).
2. Creează un fișier `.gitignore` (exclude `.venv/`, `__pycache__/`, `.ipynb_checkpoints/`, fișiere temporare și eventual `GHID_PROIECT.md`).
3. Creează un `requirements.txt` cu bibliotecile pe care le folosești efectiv.

---

## Etapa 1: Înțelegerea contextului de business și a datelor

Înainte să scrii cod de analiză, înțelege exact ce reprezintă fiecare coloană și care sunt limitele setului de date.

### Ce ai în `Dummy Data HSS.csv`

Setul de date conține **4.572 de înregistrări** (4.573 linii cu header) și **5 coloane**:

| Coloană | Tip probabil | Semnificație |
| :--- | :--- | :--- |
| `TV` | Numeric | Bugetul de promovare TV |
| `Radio` | Numeric | Bugetul de promovare Radio |
| `Social Media` | Numeric | Bugetul de promovare Social Media |
| `Influencer` | Categorial | Categoria de influencer asociată campaniei (`Nano`, `Micro`, `Macro`, `Mega` — verifică lista completă în date) |
| `Sales` | Numeric | Vânzările generate (variabila țintă) |

### Ce trebuie să faci în această etapă

1. **Verifică pagina sursă de pe Kaggle** pentru a confirma unitățile de măsură (de regulă bugetele și vânzările sunt exprimate în milioane — verifică descrierea exactă și notează-o în notebook și în `README.md`).
2. **Documentează limitările setului de date încă de la început** (un analist bun recunoaște explicit ce *nu* poate deduce din date):
   - Datele sunt sintetice (*dummy*), nu provin dintr-o companie reală.
   - **Lipsește dimensiunea temporală** (nu există dată/lună/săptămână) → nu poți analiza sezonalitatea, trendurile în timp sau efectele întârziate (*adstock / carry-over*).
   - **Lipsește costul explicit al influencerilor** → știi doar categoria (`Influencer`), nu cât s-a plătit pentru acea colaborare.
   - **Lipsesc date despre produs, preț, marjă de profit și funnel** (impresii, click-uri, conversii, clienți noi vs. recurenți) → poți calcula **ROAS** (bazat pe vânzări/venituri), nu **ROI real** (care necesită profitul net), decât dacă faci o ipoteză explicită de marjă.

---

## Etapa 2: Definirea întrebărilor de business

Nu începe analiza cu „hai să fac câteva grafice”. Pornește de la **5–7 întrebări clare de business**, formulate ca pentru un Marketing Manager sau CMO, la care datele pot răspunde.

### Teme din care să îți formulezi întrebările

1. **Eficiența și contribuția canalelor:**
   - Care canal media (`TV`, `Radio`, `Social Media`) are cel mai puternic impact real asupra vânzărilor?
   - Este canalul cu cea mai mare corelație simplă și cel care are cel mai mare impact atunci când controlăm simultan toate celelalte canale?
2. **Randamentul investițiilor (ROAS & eficiență marginală):**
   - Care este randamentul mediu al investițiilor în publicitate (ROAS) la nivel de campanie?
   - Există semne de **randamente descrescătoare** (*diminishing returns*) — adică peste un anumit prag de buget, fiecare unitate suplimentară investită aduce mai puține vânzări?
3. **Rolul influencerilor:**
   - Există diferențe semnificative statistic ale vânzărilor sau ale ROAS-ului între categoriile de influenceri (`Nano`, `Micro`, `Macro`, `Mega`)?
   - Tipul de influencer amplifică efectul bugetului de `Social Media` (efect de interacțiune), sau diferențele aparente provin de fapt din diferențe de buget?
4. **Structura actuală a bugetului și dependențe între canale:**
   - Cum este distribuit bugetul total între `TV`, `Radio` și `Social Media`?
   - Canalele sunt finanțate independent sau tind să crească împreună (coliniaritate)?
5. **Optimizare și decizie:**
   - Pentru un buget fix de promovare, cum ar trebui realocat mixul între canale pentru a maximiza vânzările estimate?

### Livrabilul acestei etape

Scrie lista ta finală de 5–7 întrebări în primul capitol al notebook-ului și în `README.md`. Fiecare grafic și test pe care îl faci mai departe trebuie să răspundă direct la cel puțin una dintre aceste întrebări.

---

## Etapa 3: Definirea KPI-urilor relevante

Construiește un **dicționar de KPI-uri** (tabel cu: *Nume KPI*, *Formulă*, *Ce măsoară*, *Atenționări/Limitări*).

### KPI-uri de bază (la nivel de campanie și agregat)

1. **Total Ad Spend (Buget total de promovare)**
   - Formulă: `TV + Radio + Social Media`
   - Rol: măsoară efortul financiar total al campaniei.
2. **Channel Budget Share (%) (Ponderea fiecărui canal în buget)**
   - Formulă: `(Buget_Canal / Total_Ad_Spend) × 100`
   - Rol: arată unde se duc banii în prezent.
3. **ROAS — Return on Ad Spend**
   - Formulă: `Sales / Total_Ad_Spend`
   - Rol: câte unități de vânzări se generează la 1 unitate investită în publicitate.
4. **Advertising Cost of Sales (ACoS / Cost Share %)**
   - Formulă: `(Total_Ad_Spend / Sales) × 100`
   - Rol: inversul ROAS; ce procent din vânzări este absorbit de cheltuielile de marketing.

### KPI-uri avansate (din segmentare și modelare)

5. **Marginal ROAS (mROAS) per canal**
   - Formulă: coeficientul $\beta_i$ al fiecărui canal dintr-un model de regresie multiplă ($\Delta \text{Sales} / \Delta \text{Spend}_i$).
   - **De ce este esențial:** Să calculezi simplu `Sales / TV` este **greșit metodologic**, deoarece atribuie unui singur canal vânzări generate simultan și de celelalte canale. `mROAS` izolează contribuția incrementală a fiecărui canal.
6. **Contribuția incrementală estimată per canal (%)**
   - Formulă: `(\beta_i × Suma_Buget_Canal_i) / Suma_Vânzări_Estimate × 100`
   - Rol: permite compararea directă între **cât buget alocăm** unui canal (`Budget Share %`) și **câte vânzări aduce efectiv** (`Contribution Share %`).
7. **Performanța per categorie de Influencer**
   - Indicatori: Media și mediana `Sales`, media și mediana `ROAS`, dispersia (IQR / deviația standard) și media `Total_Ad_Spend` per categorie (`Nano`, `Micro`, `Macro`, `Mega`).

---

## Etapa 4: Auditul, curățarea și pregătirea datelor

Execută pașii de mai jos în ordine și **documentează fiecare decizie** (de ce ai ales acea variantă, nu doar codul):

### Checklist de audit al calității datelor

1. **Inspecție generală:**
   - Verifică numărul de rânduri/coloane, tipurile de date (`dtypes`), primele/ultimele rânduri și statisticile descriptive (`min`, `max`, `mean`, `median`, `std`, quartile).
2. **Valori lipsă (`NaN`):**
   - Calculează numărul exact și procentul de valori lipsă pe fiecare coloană.
   - Verifică dacă rândurile cu valori lipsă au un tipar anume (de ex., apar mai des la o anumită categorie de `Influencer` sau la valori mari/mici de `Sales`?).
   - Alege și justifică strategia de tratare:
     - *Opțiunea A:* Eliminare (`dropna`) — acceptabilă dacă procentul de valori lipsă este foarte mic (< 1–5%) și distribuția nu se distorsionează.
     - *Opțiunea B:* Imputare (mediană sau imputare bazată pe relația cu celelalte variabile) — atenție la riscul de a introduce bias artificial în regresie dacă imputarea folosește variabila țintă `Sales`!
   - **Best practice:** Rulează un scurt *sensitivity check* — verifică dacă concluziile principale rămân aceleași indiferent dacă elimini sau impuți valorile lipsă.
3. **Duplicate și valori imposibile:**
   - Verifică rândurile duplicate exacte.
   - Verifică dacă există valori negative sau egale cu `0` în `TV`, `Radio`, `Social Media` sau `Sales`.
4. **Curățarea coloanei categoriale (`Influencer`):**
   - Verifică valorile unice (`value_counts(dropna=False)`), eventuale spații albe, greșeli de scriere sau diferențe de majuscule.
5. **Detectarea outlierilor:**
   - Folosește metoda IQR (`Q1 - 1.5*IQR`, `Q3 + 1.5*IQR`) și vizualizări boxplot pentru fiecare variabilă numerică.
   - **Important:** Nu șterge automat outlierii! Verifică dacă sunt erori evidente de înregistrare sau campanii legitime cu bugete mari/mici. Dacă decizi să îi păstrezi sau să îi excluzi, motivează alegerea.
6. **Feature Engineering (crearea coloanelor derivate):**
   - Creează coloanele `Total_Spend`, `ROAS`, `ACoS_Pct`, `TV_Share`, `Radio_Share`, `Social_Share`.
   - Opțional: creează segmente de buget (`Spend_Tier`: ex. Low / Medium / High pe baza tertilelor sau quartilelor) pentru a analiza eficiența pe niveluri de investiție.
7. **Salvează dataset-ul curățat** în `data/processed/marketing_clean.csv`.

---

## Etapa 5: Analiza Exploratorie a Datelor (EDA) și Testare de Ipoteze

### 5.1. Analiza univariată (distribuții individuale)

- Creează **histograme + curbe de densitate (KDE)** și **boxplot-uri** pentru `TV`, `Radio`, `Social Media`, `Sales`, `Total_Spend` și `ROAS`.
- Notează forma fiecărei distribuții: simetrică, asimetrică (*skewed*), uniformă, bimodală? (Acest detaliu te ajută să alegi corect între medie vs. mediană și teste parametrice vs. neparametrice).
- Creează un **bar chart** pentru `Influencer` și verifică dacă cele 4 categorii sunt echilibrate numeric.

### 5.2. Analiza bivariată (relații între variabile)

- **Scatter plots** cu linie de regresie:
  - `TV` vs. `Sales`
  - `Radio` vs. `Sales`
  - `Social Media` vs. `Sales`
  - `Total_Spend` vs. `ROAS` (crucial pentru a vedea dacă bugetele mari sunt mai eficiente sau mai puțin eficiente!)
- **Matricea de corelație (Heatmap):**
  - Calculează atât **Pearson** (relații liniare), cât și **Spearman** (relații monotone, robuste la outlieri).
  - **Uită-te atent la două lucruri:**
    1. Corelația fiecărui canal cu `Sales`.
    2. **Corelația dintre canale între ele** (ex: `TV` cu `Radio`, `Radio` cu `Social Media`, `TV` cu `Social Media`). Dacă două canale sunt puternic corelate între ele, corelația simplă cu `Sales` poate fi înșelătoare!
- **Analiză segmentată pe `Influencer`:**
  - Boxplot / Violin plot pentru `Sales` per categorie de `Influencer`.
  - Boxplot pentru `ROAS` și pentru `Total_Spend` per categorie de `Influencer`.
  - Tabel agregat (`groupby('Influencer')`) cu: număr campanii, buget mediu per canal, `Sales` mediu/median, `ROAS` mediu/median.

### 5.3. Testare statistică (verifică dacă diferențele sunt reale)

Nu afirma că „Influencerii X performează mai bine decât Y” doar uitându-te la o diferență mică de medie. Testează statistic:

1. Formulează ipoteza nulă ($H_0$: nu există diferență semnificativă a vânzărilor / ROAS între categoriile de influenceri) și ipoteza alternativă ($H_1$).
2. Verifică condițiile pentru **One-Way ANOVA** (normalitatea reziduurilor — ex. Shapiro-Wilk/Q-Q plot, și egalitatea varianțelor — testul Levene).
3. Aplică **ANOVA** (dacă ipotezele sunt îndeplinite) sau **Kruskal-Wallis** (alternativa neparametrică).
4. Dacă obții $p < 0.05$, aplică un test **post-hoc** (Tukey HSD pentru ANOVA sau testul Dunn pentru Kruskal-Wallis) ca să vezi *exact* între care perechi de categorii există diferențe.
5. Verifică suplimentar dacă `Total_Spend` diferă semnificativ între categoriile de influenceri (pentru a elimina un posibil *confounding factor*).

---

## Etapa 6: Modelare Analitică (Marketing Mix Modeling simplificat)

Scopul acestei etape nu este doar să prezici `Sales`, ci să **cuantifici impactul real al fiecărui canal** și să poți simula scenarii de buget.

### 6.1. Modelul de bază: Regresie Liniară Multiplă (OLS)

1. Codifică variabila categorială `Influencer` folosind **One-Hot Encoding** (`drop_first=True`, alegând o categorie de referință clară, ex. `Nano`).
2. Împarte datele în **Train (80%) și Test (20%)** (cu `random_state` fix pentru reproductibilitate).
3. Antrenează un model **OLS** (recomandat cu `statsmodels.api.OLS`, deoarece îți oferă tabelul complet cu coeficienți, erori standard, $t$-stat, $p$-values și intervale de încredere).
4. Evaluează performanța pe setul de test: **$R^2$**, **Adjusted $R^2$**, **RMSE** și **MAE**.

### 6.2. Diagnostic obligatoriu al modelului

Un proiect de portofoliu solid verifică **calitatea** modelului, nu doar scorul $R^2$:

1. **Multicoliniaritate (VIF — Variance Inflation Factor):**
   - Calculează VIF pentru `TV`, `Radio`, `Social Media` (și dummy-urile de `Influencer`).
   - Interpretare standard: VIF < 5 (ok), VIF 5–10 (atenție), VIF > 10 (multicoliniaritate severă — coeficienții individuali pot deveni instabili sau pot avea semne contraintuitive).
   - Dacă descoperi multicoliniaritate ridicată, **explică fenomenul** în analiză și testează:
     - eliminarea/compararea modelelor pe subseturi de variabile (verificând cât adaugă fiecare canal la $R^2$ și RMSE),
     - regresie regularizată (**Ridge** / **Lasso** cu standardizare) pentru stabilizarea coeficienților.
2. **Verificarea reziduurilor:**
   - Grafic *Residuals vs. Fitted Values* (verifică liniaritatea și homoscedasticitatea — varianța constantă a erorilor).
   - Histogramă + Q-Q plot al reziduurilor (verifică normalitatea erorilor).
3. **Testarea neliniarității și a interacțiunilor:**
   - Testează dacă adăugarea unor transformări (ex: termeni pătratici $X^2$ sau $\log(1+X)$) îmbunătățește semnificativ modelul → indică prezența sau absența *diminishing returns*.
   - Testează interacțiuni relevante de business (ex: `Social Media × Influencer` sau `TV × Radio`) și verifică dacă sunt semnificative statistic ($p < 0.05$) și dacă reduc RMSE pe setul de test.

### 6.3. Simulare de realocare a bugetului (What-If Analysis)

Folosește cel mai bun model validat (stabil și interpretabil) pentru a construi **2–3 scenarii practice**:

- Stabilește un buget fix de referință (de exemplu, bugetul mediu per campanie din dataset).
- **Scenariul 0 (Baseline):** alocarea medie actuală (`TV %`, `Radio %`, `Social Media %`) → estimează `Sales` și `ROAS`.
- **Scenariul 1 (Realocare conservatoare):** mută 10–20% din bugetul canalelor cu mROAS scăzut/nesemnificativ către canalul/canalele cu mROAS ridicat.
- **Scenariul 2 (Realocare agresivă, dar realistă):** păstrează bugetele în limitele valorilor observate în dataset (nu extrapola în afara intervalului minim–maxim real!) și calculează impactul estimat în vânzări (`+X% Sales`, `+Y ROAS`).
- **Atenție:** Explică explicit ipotezele simulării (de ex., presupune relație cauzală stabilă, fără efecte de saturație neobservate și fără pierdere de awareness pe termen lung).

---

## Etapa 7: Extragerea Insights-urilor și Propunerilor de Dezvoltare

Aceasta este partea care diferențiază un proiect tehnic mediocru de un **proiect excelent de analiză de marketing**.

### Cum formulezi un Insight solid

Evită formulările descriptive simple (ex: *„Media bugetului TV este X”*). Folosește structura în 3 pași:

1. **Observație (Ce arată datele):** afirmație clară susținută de grafic/test.
2. **Dovadă cantitativă (Cât de mult / cât de sigur):** cifre exacte, procente, $p$-value, interval de încredere sau diferență de ROAS.
3. **Implicație de business (De ce contează):** ce risc sau oportunitate înseamnă asta pentru buget și vânzări.

Formulează **4–6 insights majore**, ordonate de la cel mai mare impact de business la cel mai mic.

### Cum structurezi Propunerile de Dezvoltare

Grupează recomandările tale pe orizont de timp și completează pentru fiecare un mini-tabel/structură cu: **Acțiune concretă | Impact estimat | Efort | KPI de succes | Riscuri/Ipoteze**.

1. **Quick Wins (0–3 luni) — Optimizare operațională**
   - Recomandări de realocare a bugetului bazate pe simulările tale din Etapa 6.
   - Stabilirea unor praguri de monitorizare a ROAS / ACoS per campanie.
2. **Inițiative pe termen mediu (3–6 luni) — Validare și experimentare**
   - Rularea de **experimente controlate (A/B testing / geo-lift tests / holdout tests)** pentru a confirma cauzalitatea reală a canalelor (nu doar corelația din date istorice).
   - Reevaluarea strategiei de colaborare cu influencerii în funcție de ce au arătat testele tale (ex: dacă impactul este nesemnificativ, testează KPI-uri de brand awareness sau schimbă modul de atribuire prin coduri promoționale/UTM-uri).
3. **Dezvoltare strategică și maturitate de date (6+ luni) — Ce trebuie colectat pe viitor**
   - Propune îmbunătățiri ale infrastructurii de tracking (de ex.: introducerea datei zilnice/săptămânale pentru MMM dinamic cu *adstock* și sezonalitate, înregistrarea costului explicit al influencerilor, urmărirea funnel-ului complet: impresii → CTR → conversii → CAC → LTV, și colectarea datelor de marjă pentru a trece de la ROAS la ROI real).

---

## Etapa 8: Vizualizare, Storytelling și Publicare pe GitHub

### Reguli pentru grafice de calitate (portofoliu)

- **Titlu bazat pe concluzie (Action Title):** în loc de „TV vs Sales”, folosește un titlu care spune concluzia graficului (ex: „Investițiile în [Canal] prezintă cea mai puternică asociere liniară cu vânzările”).
- **Subtitlu cu context:** menționează numărul de observații ($N$) și unitățile de măsură.
- **Curățenie vizuală:** elimină elementele inutile (chenare superioare/dreapta, grile încărcate), folosește o paletă coerentă de 2–4 culori și evidențiază punctul cheie cu o culoare de accent sau o adnotare direct pe grafic.
- Exportă 3–5 dintre cele mai bune grafice în `outputs/figures/` la rezoluție mare (`dpi=300`) și integrează-le direct în `README.md`.

### Checklist final înainte de `git push`

- [ ] Notebook-urile rulează cap-coadă fără erori (*Restart & Run All*).
- [ ] Codul este curat, comentat și structurat cu titluri Markdown clare.
- [ ] Nu există date sensibile sau fișiere inutile în repo (`.gitignore` verificat).
- [ ] `README.md` este actualizat cu: întrebările finale, KPI-urile calculate, cele mai importante 3–5 grafice, insights-urile principale și propunerile de dezvoltare.
- [ ] Link-ul către Kaggle și disclaimer-ul privind caracterul sintetic (*dummy*) al datelor sunt prezente și vizibile în `README.md`.
- [ ] Commit-urile au mesaje clare și descriptive (ex: `feat: add EDA and data cleaning notebook`, `docs: update README with insights and recommendations`).
