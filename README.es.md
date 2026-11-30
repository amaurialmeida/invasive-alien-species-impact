# 🦫 Impacto de las Especies Exóticas Invasoras — Isla Navarino, Chile

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://invasive-alien-species-impact.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Observación de campo — Puerto Williams, Isla Navarino, Chile**
Residencia: marzo–octubre de 2025 (8 meses) · Actualizado en nov. 2026
**Observador:** Amauri Almeida de Souza Junior · Tecnólogo en Gestión Ambiental

---

## ❓ Pregunta de investigación

> "¿Cómo transformó de forma irreversible la introducción de 20 castores canadienses en 1946 el ecosistema subantártico de la Isla Navarino, y cuáles son las señales visibles de ese impacto en terreno, observables en caminatas alrededor de Puerto Williams en 2025?"

**Respuesta:** la mayor perturbación ecológica en bosques subantárticos desde la última era glacial, iniciada por una sola decisión humana: veinte castores liberados para una industria peletera fallida se convirtieron en una población superior a 110.000, sin depredadores naturales.

---

## 📊 Resumen de datos

| Indicador | Valor |
|---|---|
| Población estimada de castores (2025) | 110.000+ |
| Castoreras (relevamiento satelital 2019, lado argentino) | 70.600 |
| Superficie de bosque destruida | ~31.000 hectáreas |
| Superficie colonizada | 69.900 km² |
| Costo económico anual estimado | US$ 66 millones/año (Argentina) |
| Introducción original | 1946 · 20 castores canadienses |

---

## 🔵 Hallazgos principales

- **Una decisión de 1946 remodeló un ecosistema:** castores introducidos para un comercio peletero que nunca se concretó no encontraron depredadores ni árboles con defensas evolucionadas.
- **70.600 castoreras mapeadas por satélite** (estudio 2019, lado argentino), que muestran la escala de la alteración hidrológica.
- **~31.000 ha de bosque destruidas** por inundación y tala, descritas en la literatura como la mayor perturbación subantártica desde la última glaciación.
- **US$ 66 millones/año** de costo económico estimado (Argentina).
- **Evidencia de campo en dos castoreras** cerca de Puerto Williams ("Castorera 1", cerca del centro; "Castorera 2", cerca de la Laguna Rosa), observadas durante 8 meses de residencia.

---

## 🔬 Metodología

1. **Residencia y caminatas** en Puerto Williams (mar–oct 2025) con registro fotográfico de los dos sitios.
2. **3.ª Conferencia Internacional CHIC 2025**, como invitado, con conversaciones con investigadores visitantes.
3. **Contraste** de la observación de campo personal con fuentes publicadas: National Geographic (2019), GEF Castor, Universidad del Norte de Texas (2016), Journal of Biogeography (2009).

---

## 🖥️ Resumen del tablero

Cinco pestañas: **Mapa y Análisis** (mapa satelital ESRI con puntos de campo + mapa de calor de impacto; gráficos de población, pérdida de bosque y cascada de invasión) · **Metodología y Pipeline** · **Qué encontramos** · **En terreno** (8 fotos) · **Fuentes y créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Selector de idioma arriba; la elección se guarda en la URL (`?lang=xx`). El árabe se muestra de derecha a izquierda. Todos los textos están en `translations.py`. Se usa una base CARTO cuando hay clave en los Secrets de Streamlit.

---

## ⚠️ Limitaciones conocidas / Transparencia

- **Avisos en pantalla:** los gráficos hechos con datos ilustrativos o ingresados a mano ahora llevan una nota breve (ℹ️) en los 10 idiomas, para que el visitante no tenga que abrir el README para saberlo.
- **Las dos series temporales son ilustrativas.** Las curvas de población de castores y de pérdida de bosque acumulada (1946–2025) son valores ancla ingresados a mano e interpolados entre las cifras de la literatura (20 → 110.000 y 0 → 31.000 ha), no datos anuales medidos.
- **El mapa de calor no es un relevamiento.** Sus 17 puntos son pesos ubicados a mano que representan la descripción del impacto en la literatura; no son ubicaciones mapeadas de castoreras.
- **Las coordenadas de los puntos de campo son aproximadas** (Castorera 1/2, base, conferencia).
- **Las 70.600 castoreras** provienen de un estudio satelital de 2019 del lado argentino; la tarjeta destacada ahora se llama "Castoreras mapeadas (Argentina, 2019)" para leerse como cifra regional, no solo de Navarino.
- **Las cifras destacadas** (110.000 castores, 31.000 ha, US$ 66 M/año) vienen de la literatura citada y no se recalcularon aquí.
- El aporte del autor es la observación de campo y el registro fotográfico, no un censo poblacional.
- Parte del texto narrativo puede ser de traducción asistida en los idiomas no centrales.

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit · Folium + streamlit-folium (ESRI satellite, HeatMap) · Plotly · Pandas / NumPy

---

## 📁 Estructura del repositorio

```
invasive-alien-species-impact/
├── app.py              # Dashboard (5 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/       # 8 field photos (01_…jpg to 08_…jpg)
```

---

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/invasive-alien-species-impact.git
cd invasive-alien-species-impact
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [invasive-alien-species-impact.streamlit.app](https://invasive-alien-species-impact.streamlit.app/)

---

## 📚 Referencias

- National Geographic (2019) · Proyecto GEF Castor · Universidad del Norte de Texas (2016) · Journal of Biogeography (2009), análisis de la cascada de invasión · 3.ª Conferencia Internacional CHIC (Puerto Williams, 2025).

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2025–2026 · Amauri Almeida de Souza Junior · Investigación de campo independiente · Proyecto de portafolio
