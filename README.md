# 🦫 Invasive Alien Species Impact — Isla Navarino, Chile

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://invasive-alien-species-impact.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Field observation — Puerto Williams, Isla Navarino, Chile**
Residency: March–October 2025 (8 months) · Updated Nov 2026
**Observer:** Amauri Almeida de Souza Junior · Environmental Management Technologist

---

## ❓ Research Question

> "How did the 1946 introduction of 20 Canadian beavers irreversibly transform the subantarctic ecosystem of Isla Navarino, and what are the field-visible signs of that impact observable during 2025 treks around Puerto Williams?"

**Answer:** The largest ecological disturbance to subantarctic forests since the last ice age, set in motion by a single human decision: twenty beavers released for a failed fur industry became a population above 110,000 with no natural predators.

---

## 📊 Data Summary

| Indicator | Value |
|---|---|
| Estimated beaver population (2025) | 110,000+ |
| Dams (2019 satellite survey, Argentine side) | 70,600 |
| Forest area destroyed | ~31,000 hectares |
| Area colonized | 69,900 km² |
| Estimated annual economic cost | US$ 66 million/year (Argentina) |
| Original introduction | 1946 · 20 Canadian beavers |

---

## 🔵 Key Findings

- **One 1946 decision reshaped an ecosystem:** beavers introduced for a fur trade that never materialised met no predators and trees with no evolved defences.
- **70,600 dams mapped by satellite** (2019 study, Argentine side), showing the scale of hydrological disruption.
- **~31,000 ha of forest destroyed** by flooding and felling, described in the literature as the largest subantarctic disturbance since the last glaciation.
- **US$66 million/year** estimated economic cost (Argentina).
- **Field evidence at two beaver-dam sites** near Puerto Williams ("Castoreira 1" near the town centre, "Castoreira 2" near Laguna Rosa), observed over 8 months of residency.

---

## 🔬 Methodology

1. **Residency and treks** in Puerto Williams (Mar–Oct 2025) with photo records of the two sites.
2. **3rd International CHIC Conference 2025**, attended as a guest, with conversations with visiting researchers.
3. **Cross-checking** personal field observation with published sources: National Geographic (2019), GEF Castor, University of North Texas (2016), Journal of Biogeography (2009).

---

## 🖥️ Dashboard Overview

Five tabs: **Map & Analysis** (ESRI satellite map with field points + impact heat map; population, forest-loss and invasion-cascade charts) · **Methodology & Pipeline** · **What We Found** · **In the Field** (8 photos) · **Sources & Credits**.

---

## 🌐 10 native languages

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Language selector at the top; the choice is kept in the URL (`?lang=xx`). Arabic is rendered right-to-left. All texts live in `translations.py`. A CARTO basemap is used when a key exists in Streamlit Secrets.

---

## ⚠️ Known Limitations / Transparency

- **On-screen notices:** charts built from illustrative or hand-entered data now carry a short note (ℹ️) in all 10 languages, so visitors do not have to open the README to know.
- **The two time series are illustrative.** The 1946–2025 beaver population and cumulative forest-loss curves are hand-entered anchor values interpolated between the literature figures (20 → 110,000 and 0 → 31,000 ha), not measured annual data.
- **The heat map is not a survey.** Its 17 points are hand-placed weights representing the literature's description of impact; they are not mapped dam locations.
- **Field-point coordinates are approximate** (Castoreira 1/2, base, conference).
- **70,600 dams** comes from a 2019 satellite study of the Argentine side; the headline card is now labelled "Dams mapped (Argentina, 2019)" so it is read as a regional figure, not a count for Navarino alone.
- **Headline figures** (110,000 beavers, 31,000 ha, US$66 M/yr) are taken from the cited literature and were not re-computed here.
- The author's own contribution is the field observation and photo record, not a population survey.
- Some narrative text may be machine-assisted in the non-core languages.

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit · Folium + streamlit-folium (ESRI satellite, HeatMap) · Plotly · Pandas / NumPy

---

## 📁 Repository Structure

```
invasive-alien-species-impact/
├── app.py              # Dashboard (5 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/       # 8 field photos (01_…jpg to 08_…jpg)
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/invasive-alien-species-impact.git
cd invasive-alien-species-impact
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [invasive-alien-species-impact.streamlit.app](https://invasive-alien-species-impact.streamlit.app/)

---

## 📚 References

- National Geographic (2019) · GEF Castor project · University of North Texas (2016) · Journal of Biogeography (2009), invasion cascade analysis · 3rd International CHIC Conference (Puerto Williams, 2025).

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2025–2026 · Amauri Almeida de Souza Junior · Independent Field Research · Portfolio Project
