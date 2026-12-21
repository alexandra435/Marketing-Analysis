# Analiză de Marketing: Performanța Canalelor Media și Optimizarea Bugetului de Promovare

Proiect de analiză de date de marketing concentrat pe evaluarea impactului canalelor de promovare (`TV`, `Radio`, `Social Media`) și al categoriilor de influenceri (`Influencer`) asupra vânzărilor (`Sales`), definirea KPI-urilor relevante, extragerea de insights de business și formularea de propuneri de dezvoltare.

---

## Sursa datelor și Disclaimer

> **Notă importantă (Disclaimer):** Acest proiect utilizează un **set de date sintetic (dummy)**, care **nu reprezintă date reale ale unei companii**. Setul de date a fost descărcat dintr-o sursă externă publică (Kaggle) și este folosit exclusiv în scop educațional, de analiză și portofoliu.

- **Sursă externă:** [Dummy Advertising and Sales Data — Kaggle (Harriman Saragih)](https://www.kaggle.com/datasets/harrimansaragih/dummy-advertising-and-sales-data)
- **Fișier utilizat:** `Dummy Data HSS.csv` (4.572 observații, 5 variabile)

### Descrierea variabilelor

| Coloană | Tip | Descriere |
| :--- | :--- | :--- |
| `TV` | Numeric | Bugetul de promovare alocat canalului TV *(verificați unitatea de măsură pe pagina Kaggle, ex. milioane)* |
| `Radio` | Numeric | Bugetul de promovare alocat canalului Radio |
| `Social Media` | Numeric | Bugetul de promovare alocat canalului Social Media |
| `Influencer` | Categorial | Tipul de influencer asociat campaniei (`Nano`, `Micro`, `Macro`, `Mega`) |
| `Sales` | Numeric | Vânzările înregistrate |

---

## Obiective și Întrebări de Business

<!-- De completat / ajustat după finalizarea Etapei 2 din analiza ta -->

1. Care canal de promovare contribuie cel mai mult la generarea vânzărilor și care este impactul marginal al fiecărui canal?
2. Care este eficiența generală a investițiilor în marketing (ROAS / ACoS) și există randamente descrescătoare la bugete mari?
3. Influențează semnificativ statistic categoria de `Influencer` nivelul vânzărilor sau eficiența campaniilor?
4. Există interdependențe (coliniaritate) sau efecte de interacțiune între canalele media?
5. Cum ar putea fi realocat un buget fix de marketing pentru a maximiza vânzările estimate?

---

## KPI-uri Principale

<!-- De completat cu valorile obținute în urma analizei tale -->

| KPI | Formulă | Valoare observată | Observații |
| :--- | :--- | :--- | :--- |
| **Total Ad Spend (mediu / campanie)** | `TV + Radio + Social Media` | `75.54` (mediană: `74.15`) | Ponderea medie în buget: TV `71.59%`, Radio `23.63%`, Social Media `4.77%` |
| **ROAS (Return on Ad Spend)** | `Sales / Total Ad Spend` | `2.55` (mediană: `2.55`) | În medie, 1 unitate investită generează `2.55` unități în vânzări |
| **ACoS (Advertising Cost of Sales)** | `(Total Ad Spend / Sales) × 100` | `39.78%` (mediană: `39.18%`) | Procentul mediu din vânzări absorbit de cheltuielile media |
| **Marginal ROAS (mROAS) — TV** | Coeficient $\beta_{\text{TV}}$ (regresie) | `[De completat]` | `[De completat]` |
| **Marginal ROAS (mROAS) — Radio** | Coeficient $\beta_{\text{Radio}}$ (regresie) | `[De completat]` | `[De completat]` |
| **Marginal ROAS (mROAS) — Social Media** | Coeficient $\beta_{\text{Social Media}}$ (regresie) | `[De completat]` | `[De completat]` |

---

## Metodologie

1. **Audit și curățare a datelor:** verificarea valorilor lipsă, a duplicatelor, a outlierilor și crearea variabilelor derivate (`Total_Spend`, `ROAS`, ponderi de buget).
2. **Analiză Exploratorie (EDA):** distribuții univariate, relații bivariate, matrice de corelație (Pearson/Spearman) și segmentare pe tipuri de influenceri.
3. **Testare statistică:** ANOVA / Kruskal-Wallis și teste post-hoc pentru evaluarea diferențelor între categoriile de influenceri.
4. **Modelare (Marketing Mix Modeling simplificat):** regresie liniară multiplă (OLS), diagnostic (VIF pentru multicoliniaritate, analiza reziduurilor), testarea efectelor neliniare și a interacțiunilor.
5. **Simulări „What-If”:** estimarea impactului realocării bugetului între canale.

---

## Insights Principale

<!-- De completat după finalizarea analizei; poți insera aici și 2-3 grafice din outputs/figures/ -->

- **Insight 1:** `[De completat — Observație + dovadă cantitativă + implicație de business]`
- **Insight 2:** `[De completat]`
- **Insight 3:** `[De completat]`
- **Insight 4:** `[De completat]`

---

## Propuneri de Dezvoltare și Recomandări

<!-- De completat după finalizarea analizei -->

### Quick Wins (0–3 luni)
- `[De completat — ex. recomandări de realocare a bugetului și monitorizare KPI]`

### Inițiative pe termen mediu (3–6 luni)
- `[De completat — ex. experimente A/B / geo-lift pentru validarea cauzalității, optimizarea colaborărilor cu influenceri]`

### Dezvoltare pe termen lung (6+ luni)
- `[De completat — ex. colectarea datelor temporale, costuri explicite pentru influenceri, date de funnel și marjă pentru calculul ROI real]`

---

## Limitări ale Analizei

- **Date sintetice (dummy):** rezultatele au rol demonstrativ și nu pot fi extrapolate direct la o piață sau industrie reală fără validare pe date proprii.
- **Lipsa dimensiunii temporale:** setul de date este transversal (fără date calendaristice), ceea ce nu permite modelarea sezonalității sau a efectelor întârziate (*adstock*).
- **Lipsa costurilor individuale pentru influenceri și a datelor de marjă:** eficiența este măsurată prin ROAS (venituri/buget media), nu prin profitabilitate netă (ROI).

---

## Structura Proiectului

```text
.
├── data/
│   ├── raw/
│   │   └── Dummy Data HSS.csv
│   └── processed/
│       └── marketing_clean.csv
├── notebooks/
│   └── 01_eda_and_cleaning.ipynb
├── outputs/
│   └── figures/
├── reports/
├── requirements.txt
└── README.md
```

---

## Tehnologii Utilizate & Rulare

<!-- Ajustează lista în funcție de uneltele pe care le folosești efectiv -->

- **Limbaj & biblioteci:** Python 3.x (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`, `scikit-learn`)
- **Mediu:** Jupyter Notebook / JupyterLab

### Pași de rulare locală

```bash
git clone <link-catre-repository>
cd <nume-folder-repo>
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook
```
