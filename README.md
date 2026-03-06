# 🏠 Analýza cen a spokojenosti hostů na Airbnb — Investiční pohled

![Dashboard](dashboard.png)

## 📌 Cíl projektu

Cílem projektu je identifikovat **nejlepší investiční příležitosti** na evropském trhu krátkodobého pronájmu (Airbnb). Analýza hledá odpověď na otázku: **ve kterém městě, s jakým typem ubytování a v jaké lokalitě je nejlepší poměr ceny a hodnocení** — tedy kde může investor očekávat vysoké výnosy při současně vysoké spokojenosti hostů.

## 📊 Dataset

Zdrojová data pocházejí z veřejně dostupného datasetu [Airbnb Prices in European Cities](https://www.kaggle.com/datasets/thedevastator/airbnb-prices-in-european-cities) na platformě Kaggle.

**Rozsah:** 41 714 inzerátů z **9 evropských měst** (Amsterdam, Athény, Barcelona, Berlín, Budapešť, Lisabon, Paříž, Řím, Vídeň)

**Klíčové sloupce:**

| Sloupec | Popis |
|---|---|
| City | Město |
| Price | Cena za noc (€) |
| Day | Typ dne (Weekday / Weekend) |
| Room Type | Typ ubytování (Entire home/apt, Private room, Shared room) |
| Guest Satisfaction | Hodnocení spokojenosti hostů (0–100) |
| City Center (km) | Vzdálenost od centra města |
| Superhost | Zda je hostitel Superhost |
| Cleanliness Rating | Hodnocení čistoty |
| Bedrooms | Počet ložnic |
| Attraction / Restaurant Index | Indexy blízkosti atrakcí a restaurací |

## 🔧 Postup práce v Excelu

Celý projekt je zpracován v jednom sešitu s pěti listy, které odpovídají logickým krokům analýzy.

### 1. List `data` — Surová data

Obsahuje původní neupravený dataset se všemi 41 714 záznamy a 19 sloupci. Data jsou uložena v **excelové tabulce** (formátovaný rozsah), což umožňuje strukturované odkazy ve vzorcích a snadnou filtraci.

### 2. List `cleaned_data` — Čištění dat

Na tomto listu proběhlo hlavní datové předzpracování:

- **Kontrola chybějících hodnot** — dataset neobsahuje žádné `NULL` hodnoty, úpravy tohoto typu nebyly potřeba.
- **Vytvoření nového sloupce `city_center_bins`** — vzdálenost od centra města byla kategorizována do 6 zón pomocí vnořené funkce `IF`:

```
=IF([City Center (km)]<=1, "0-1 km",
  IF([City Center (km)]<=2, "1-2 km",
    IF([City Center (km)]<=3, "2-3 km",
      IF([City Center (km)]<=5, "3-5 km",
        IF([City Center (km)]<=10, "5-10 km", "10+ km")))))
```

Tato binace umožňuje porovnávat ceny a hodnocení podle vzdálenostních zón místo spojitých hodnot, což je pro investora přehlednější a v dashboardu srozumitelnější.

- **Filtrování extrémních hodnot (outlierů)** — pomocí filtrů excelové tabulky byly odstraněny záznamy s cenou nad **99. percentil** (cca 1 044 €/noc). Tím se počet záznamů snížil z 41 714 na 41 290. Extrémně drahé nemovitosti (např. 18 545 €/noc) by zkreslily průměry a znemožnily smysluplné srovnání měst.

### 3. List `EDA` — Explorační analýza dat

Obsahuje souhrnné statistiky **před a po filtraci** outlierů, vypočítané přímo excelovými vzorci:

| Metrika | Před filtrací | Po filtraci |
|---|---|---|
| Počet inzerátů | 41 714 | 41 290 |
| Min. cena | 34,78 € | 34,78 € |
| Max. cena | 18 545,45 € | 1 043,52 € |
| Průměrná cena | 260,09 € | 244,43 € |
| Medián ceny | 203,82 € | 202,48 € |


Použité funkce: `COUNTA`, `UNIQUE`, `MIN`, `MAX`, `AVERAGE`, `MEDIAN`, `PERCENTILE.INC` a `AGGREGATE` (pro výpočty na filtrovaných datech, kde funkce `AGGREGATE` automaticky ignoruje skryté řádky).

### 4. List `data_for_dashboard` — Podkladová data pro dashboard

Obsahuje **6 kontingenčních tabulek (Pivot Tables)**, které připravují agregovaná data pro vizualizaci:

- Průměrná cena za noc podle měst (seřazeno vzestupně)
- Průměrná spokojenost hostů podle měst (seřazeno sestupně)
- Matice cena vs. hodnocení podle měst (pro bodový graf) — včetně pomocných sloupců s mediánem ceny a průměrem hodnocení pro referenční čáry
- Průměrná cena podle vzdálenostních zón od centra
- Průměrná spokojenost podle vzdálenostních zón od centra
- Souhrnné KPI: průměrná cena, spokojenost, počet hostů, vzdálenost od centra (napojené přes `GETPIVOTDATA`)

### 5. List `dashboard` — Interaktivní dashboard

Finální vizualizace obsahuje:

- **Sloupcový graf** — průměrná cena za noc podle měst
- **Bodový graf (scatter plot)** — matice „Cena vs. Hodnocení" podle měst s referenčními čárami (medián ceny, průměr hodnocení), které rozdělují města do čtyř kvadrantů
- **Vodorovný pruhový graf** — průměrná cena podle vzdálenostních zón od centra
- **Sloupcový graf** — průměrná spokojenost hostů podle měst
- **Vodorovný pruhový graf** — průměrná spokojenost podle vzdálenostních zón
- **KPI karty** — cena/noc, počet hostů, spokojenost, vzdálenost od centra
- **Průřezy (slicery)** — typ ubytování, typ dne, město — umožňují interaktivní filtrování celého dashboardu


## 💡 Klíčová zjištění

### Matice „Cena vs. Hodnocení" — interpretace kvadrantů

Bodový graf rozděluje města pomocí referenčních čar (medián ceny a průměr hodnocení) do čtyř kvadrantů:

| Kvadrant | Význam | Města |
|---|---|---|
| **Pravý horní** (vysoká cena + vysoké hodnocení) | ⭐ Investiční ideál — vysoké výnosy při spokojených hostech | **Amsterdam**, **Berlin**, **Vídeň**|
| Levý horní (nízká cena + vysoké hodnocení) | Hosté spokojeni, ale nízká výnosnost za noc | Athény, Budapešť |
| Pravý dolní (vysoká cena + nízké hodnocení) | Vysoká cena, ale riziko nižší obsazenosti | Paříž, Barcelona, Lisabon |
| Centrům (medián ceny + průměrné hodnocení) | Zlatý střed |  Řím |

**Klíčové závěry pro investora:**

| Město | Ø cena/noc | Ø hodnocení | Komentář |
|---|---|---|---|
| **Amsterdam** | 573,11 € | 94,51 | ⭐ Nejvyšší výnos + vysoké hodnocení — nejlepší investice, pokud vstupní náklady nejsou překážkou |
| **Berlín** | 244,58 € | 94,32 | ⭐ Silný kompromis — solidní cena s nadprůměrným hodnocením |
| **Vídeň** | 241,58 € | 93,73 | Dobrý poměr — cena blízko mediánu, hodnocení nad průměrem |


### Vzdálenost od centra

- **Cena klesá s rostoucí vzdáleností** — zóna 0–1 km: 279,73 €/noc vs. 10+ km: 186,79 €/noc
- **Spokojenost naopak roste** — zóna 0–1 km: 92,70 vs. 10+ km: 94,95
- Zóna **3–5 km** představuje kompromis mezi cenou (254,67 €) a spokojeností (93,14) — pro investora je to vzdálenost, kde jsou hosté spokojení a cena je stále dostatečně vysoká.

### Typ dne

- Mezi pracovními dny a víkendy **není významný rozdíl** ani v ceně (260,09 €), ani v hodnocení (93,10) — poptávka je stabilní.

## 📋 Doporučení pro investora

1. **Amsterdam** je nejlukrativnější trh — nejvyšší cena za noc (573 €) při vysokém hodnocení (94,5). Ideální volba pro investora, který disponuje vyšším vstupním kapitálem.
2. **Berlín** a **Vídeň** nabízejí nejlepší kompromis — solidní cena za noc s nadprůměrným hodnocením a nižšími vstupními náklady než Amsterdam.
3. **Zóna 2–5 km od centra** nabízí optimální poměr ceny a spokojenosti — dostatečně blízko k atrakcím, ale výrazně levnější pořizovací náklady nemovitosti než v samotném centru.
4. **Typ ubytování „Entire home/apt"** je standardem na Airbnb a umožňuje nastavit vyšší cenu za noc.
5. **Stabilní poptávka** jak o víkendech, tak přes pracovní dny, naznačuje nižší riziko sezónních výkyvů.

## 🛠️ Použité nástroje

- **Microsoft Excel** — čištění dat, EDA, kontingenční tabulky, vizualizace, interaktivní dashboard se průřezy

## 📁 Struktura souboru

```
airbnb_data.xlsx
├── data                  # Surová data (41 714 záznamů, 19 sloupců)
├── cleaned_data          # Vyčištěná data + sloupec city_center_bins (20 sloupců)
├── EDA                   # Explorační analýza — statistiky před/po filtraci
├── data_for_dashboard    # Kontingenční tabulky pro dashboard (6 pivotů)
└── dashboard             # Interaktivní dashboard s průřezy
```

## 👤 Autor

Jekaterina Gainullina
