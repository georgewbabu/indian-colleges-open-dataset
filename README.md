# Indian Colleges Open Dataset (Verified Sample — 200 Institutions)

A clean, structured, spam-free open dataset of **200 verified Indian higher-education institutions** (Engineering, Medical, Architecture, Law, Pharmacy, and Management) curated from the **[CampusPathFinder](https://campuspathfinder.com)** Knowledge Graph (**2,817+ source-backed colleges · 25,318+ course pages · 975+ city-course hubs**).

> **Interactive Tools (Free, Zero Login, Zero Spam Calls):**
> - **[4-College Side-by-Side Comparison Matrix & EMI/ROI Planner](https://campuspathfinder.com/compare)**
> - **[Browse All Verified Colleges in India](https://campuspathfinder.com/colleges)**
> - **[Browse Courses After 10th, 12th & Graduation](https://campuspathfinder.com/courses)**

---

## Files Included

| File | Format | Records | Description |
| :--- | :--- | ---: | :--- |
| [`data/indian-colleges-200.json`](data/indian-colleges-200.json) | JSON | 200 | Structured JSON with metadata, NAAC grade, annual fee band, course count, and canonical verified profile URL |
| [`data/indian-colleges-200.csv`](data/indian-colleges-200.csv) | CSV | 200 | Spreadsheet-ready CSV for Python/Pandas, Excel, or BI analysis |

### Schema Fields
- `name`: Official institution name
- `slug`: Canonical URL slug
- `city` / `state`: Campus city and Indian state
- `ownership`: Government / Aided / Private / Deemed
- `stream`: Primary academic stream (`Engineering`, `Medical`, `Law`, `Architecture`, `Pharmacy`, `Management`, etc.)
- `naacGrade`: Verified NAAC accreditation grade (`A++`, `A+`, `A`, `B++`, etc.)
- `courseCount`: Number of verified degree/diploma programs offered
- `annualFeeINR`: Verified annual tuition fee band
- `verifiedProfileUrl`: Direct link to the full source-backed profile on [CampusPathFinder](https://campuspathfinder.com)

---

## Explore City-Wise & Course-Wise Hubs

Looking for deeper city-level fee comparisons, KCET / TNEA / KEAM / NEET / CLAT admission paths, and verified college shortlists?

- **[B.Tech CSE Colleges in Bengaluru](https://campuspathfinder.com/courses/b-tech-computer-science-and-engineering/cities/bengaluru)**
- **[B.Tech CSE Colleges in Chennai](https://campuspathfinder.com/courses/b-tech-computer-science-and-engineering/cities/chennai)**
- **[B.Tech CSE Colleges in Coimbatore](https://campuspathfinder.com/courses/b-tech-computer-science-and-engineering/cities/coimbatore)**
- **[B.Tech CSE Colleges in Kochi](https://campuspathfinder.com/courses/b-tech-computer-science-and-engineering/cities/kochi)**
- **[MBBS Colleges in India](https://campuspathfinder.com/courses/mbbs)**
- **[BA LL.B. (Hons.) Colleges in India](https://campuspathfinder.com/courses/ba-llb)**
- **[MBA Colleges in Bengaluru](https://campuspathfinder.com/courses/mba/cities/bengaluru)**
- **[MBA Colleges in Chennai](https://campuspathfinder.com/courses/mba/cities/chennai)**

---

## Quick Usage (Python)

```python
import json, pandas as pd

df = pd.read_csv("data/indian-colleges-200.csv")
print(df.groupby(["state", "naacGrade"]).size().unstack(fill_value=0))
```

---

## Data Sources & Methodology

All records are compiled from official statutory disclosures including **AICTE**, **NMC**, **CoA**, **BCI**, **NAAC**, **NBA**, **NIRF**, **KEA (KCET/PGCET)**, **TNEA**, and **CEE Kerala (KEAM)**, cross-checked against official institutional disclosures.

## License & Attribution

Released under **Creative Commons Attribution 4.0 International (CC-BY-4.0)**.  
You are free to share, adapt, and build on this dataset for research, apps, or student tools with attribution back to **[CampusPathFinder](https://campuspathfinder.com)**.
