# Продуктовый анализ и оценка A/B-теста обучающего онбординга (SollmaFin) | Fintech Onboarding Product Audit & A/B Test

### 🔗 Просмотр тетрадки / View Notebook
👉 [`sollmafin_onboarding_ab_test.ipynb`](./sollmafin_onboarding_ab_test.ipynb)

---

## 🇷🇺 Русский

### О проекте
Продуктовое исследование и оценка результатов A/B-теста в международном инвестиционном приложении **SollmaFin** (рынки Латинской Америки: `BR`, `MX`, `AR`, `CO`). 
Команда внедрила обновлённый обучающий онбординг с разбором рисков финансовых активов, чтобы снизить отток новичков после убыточных сделок с высокорисковыми инструментами (`high risk`).

### Стек и методы
`Python` (`Pandas`, `NumPy`, `SciPy`, `Statsmodels`, `Matplotlib`, `Seaborn`), воронковый анализ, сегментация по странам, платформам и уровням риска, `Z-тест` для долей, `t-тест` Уэлча, оценка стабильности `p-value` во времени, **бутстрап-анализ 25-го, 50-го и 75-го перцентилей** депозитов (`ARPPU`).

### Ключевые результаты
* **Исторический аудит (`41 032` пользователя):** главный провал воронки — переход от первого депозита к покупке актива (теряется `44,4%` пользователей). Новички, выбравшие `high risk` активы, возвращались за вторым депозитом почти вдвое реже (`26,36%`), чем консервативные инвесторы (`46,41%`).
* **Итоги A/B-теста (`9 415` пользователей):**
  * Конверсия из первого депозита во второй выросла на **`+60,95%`** (с `20,26%` до `32,61%`, `p < 0.0001`), а среди инвесторов в `high risk` — в **1,66 раза** (с `27,66%` до `46,00%`, `p < 0.0001`).
  * `ARPPU` вырос на **`+4,35%`** (с `135.50` д `141.40`, `p = 0.040`), однако ключевой `ARPU` статистически не изменился (`+2,46%`, `p = 0.338`) из-за просадки конверсии на этапе завершения нового онбординга (`-9,3` п.п. к контролю).
* **Бутстрап перцентилей выявил поляризацию аудитории:** медианный чек (`50-й` перцентиль) снизился с `118` до `94` (массовый сегмент стал осторожнее), тогда как `75-й` перцентиль вырос с `159` до `179.5` (крупные инвесторы стали вкладывать больше).
* **Рекомендация:** внедрить **контекстный (гибридный) онбординг** — убрать жёсткие предупреждения со старта для массовых клиентов и показывать обучение рискам только при открытии карточек `High Risk` активов.

---

## 🇬🇧 English

### Overview
Product analytics case study and A/B test evaluation for **SollmaFin**, an international retail investment app operating in Latin America (`BR`, `MX`, `AR`, `CO`). 
The product team introduced an educational onboarding explaining asset classes and investment risks to prevent new user churn caused by losses in `high-risk` assets.

### Tech Stack & Methods
`Python` (`Pandas`, `NumPy`, `SciPy`, `Statsmodels`, `Matplotlib`, `Seaborn`), funnel analysis, segmentation by country, platform, and risk level, two-proportion Z-test, Welch's t-test, p-value stability tracking, and **bootstrap confidence intervals for 25th, 50th, and 75th deposit percentiles** (`ARPPU`).

### Key Findings
* **Historical Audit (`41,032` users):** the largest funnel drop-off occurred between `first_deposit` and `asset_purchase` (`44.4%` loss). Users whose first investment was `high-risk` converted to a second deposit nearly half as often (`26.36%`) as `low-risk` investors (`46.41%`).
* **A/B Test Results (`9,415` users):**
  * Conversion from 1st to 2nd deposit surged by **`+60.95%`** (`20.26%` → `32.61%`, `p < 0.0001`), and jumped **1.66x** within the `high-risk` segment (`27.66%` → `46.00%`, `p < 0.0001`).
  * `ARPPU` increased by **`+4.35%`** (`135.50` → `141.40`, `p = 0.040`), while overall `ARPU` remained flat (`+2.46%`, `p = 0.338`) due to a `-9.3 pp` completion drop during the longer onboarding flow.
* **Bootstrap Percentile Shift:** revealed audience polarization — the median deposit (`50th` percentile) dropped from `118` to `94` as cautious retail users lowered entry amounts, while the `75th` percentile rose from `159` to `179.5` as confident investors committed larger sums.
* **Recommendation:** replace the upfront flow with **contextual onboarding** — keep initial registration frictionless for conservative users and trigger risk education only when viewing `High Risk` assets.
