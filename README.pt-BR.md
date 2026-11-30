# 🦫 Impacto das Espécies Exóticas Invasoras — Isla Navarino, Chile

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://invasive-alien-species-impact.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Observação de campo — Puerto Williams, Isla Navarino, Chile**
Residência: março–outubro de 2025 (8 meses) · Atualizado em nov/2026
**Observador:** Amauri Almeida de Souza Junior · Tecnólogo em Gestão Ambiental

---

## ❓ Pergunta de pesquisa

> "Como a introdução de 20 castores canadenses em 1946 transformou de forma irreversível o ecossistema subantártico da Isla Navarino, e quais são os sinais visíveis desse impacto no campo, observáveis em trekkings ao redor de Puerto Williams em 2025?"

**Resposta:** o maior distúrbio ecológico em florestas subantárticas desde a última era do gelo, iniciado por uma única decisão humana: vinte castores soltos para uma indústria de peles que fracassou viraram uma população acima de 110.000, sem predadores naturais.

---

## 📊 Resumo dos dados

| Indicador | Valor |
|---|---|
| População estimada de castores (2025) | 110.000+ |
| Represas (levantamento por satélite de 2019, lado argentino) | 70.600 |
| Área de floresta destruída | ~31.000 hectares |
| Área colonizada | 69.900 km² |
| Custo econômico anual estimado | US$ 66 milhões/ano (Argentina) |
| Introdução original | 1946 · 20 castores canadenses |

---

## 🔵 Principais achados

- **Uma decisão de 1946 remodelou um ecossistema:** castores introduzidos para um comércio de peles que nunca se concretizou não encontraram predadores nem árvores com defesas evoluídas.
- **70.600 represas mapeadas por satélite** (estudo de 2019, lado argentino), mostrando a escala da ruptura hidrológica.
- **~31.000 ha de floresta destruídos** por alagamento e derrubada, descritos na literatura como o maior distúrbio subantártico desde a última glaciação.
- **US$ 66 milhões/ano** de custo econômico estimado (Argentina).
- **Evidência de campo em duas castoreiras** perto de Puerto Williams ("Castoreira 1", próxima ao centro; "Castoreira 2", próxima à Laguna Rosa), observadas ao longo de 8 meses de residência.

---

## 🔬 Metodologia

1. **Residência e trekkings** em Puerto Williams (mar–out 2025) com registro fotográfico dos dois locais.
2. **3ª Conferência Internacional CHIC 2025**, como convidado, com conversas com pesquisadores visitantes.
3. **Cruzamento** da observação de campo pessoal com fontes publicadas: National Geographic (2019), GEF Castor, Universidade do Norte do Texas (2016), Journal of Biogeography (2009).

---

## 🖥️ Visão geral do painel

Cinco abas: **Mapa e Análise** (mapa de satélite ESRI com pontos de campo + mapa de calor de impacto; gráficos de população, perda florestal e cascata de invasão) · **Metodologia e Pipeline** · **O que descobrimos** · **Em campo** (8 fotos) · **Fontes e créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Seletor de idioma no topo; a escolha fica na URL (`?lang=xx`). O árabe é exibido da direita para a esquerda. Todos os textos ficam em `translations.py`. Uma base CARTO é usada quando há chave nos Secrets do Streamlit.

---

## ⚠️ Limitações conhecidas / Transparência

- **Avisos na tela:** os gráficos feitos com dados ilustrativos ou digitados à mão agora trazem uma nota curta (ℹ️) nos 10 idiomas, para o visitante não precisar abrir o README para saber.
- **As duas séries temporais são ilustrativas.** As curvas de população de castores e de perda florestal acumulada (1946–2025) são valores-âncora digitados à mão e interpolados entre os números da literatura (20 → 110.000 e 0 → 31.000 ha), não dados anuais medidos.
- **O mapa de calor não é um levantamento.** Seus 17 pontos são pesos posicionados à mão, representando a descrição do impacto na literatura; não são localizações mapeadas de represas.
- **As coordenadas dos pontos de campo são aproximadas** (Castoreira 1/2, base, conferência).
- **As 70.600 represas** vêm de um estudo de satélite de 2019 do lado argentino; o cartão de destaque agora se chama "Represas mapeadas (Argentina, 2019)" para ser lido como número regional, não só de Navarino.
- **Os números de destaque** (110.000 castores, 31.000 ha, US$ 66 mi/ano) vêm da literatura citada e não foram recalculados aqui.
- A contribuição do autor é a observação de campo e o registro fotográfico, não um censo populacional.
- Parte do texto narrativo pode ser de tradução assistida nos idiomas não centrais.

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit · Folium + streamlit-folium (ESRI satellite, HeatMap) · Plotly · Pandas / NumPy

---

## 📁 Estrutura do repositório

```
invasive-alien-species-impact/
├── app.py              # Dashboard (5 tabs, 10 languages)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/       # 8 field photos (01_…jpg to 08_…jpg)
```

---

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/invasive-alien-species-impact.git
cd invasive-alien-species-impact
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [invasive-alien-species-impact.streamlit.app](https://invasive-alien-species-impact.streamlit.app/)

---

## 📚 Referências

- National Geographic (2019) · Projeto GEF Castor · Universidade do Norte do Texas (2016) · Journal of Biogeography (2009), análise da cascata de invasão · 3ª Conferência Internacional CHIC (Puerto Williams, 2025).

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2025–2026 · Amauri Almeida de Souza Junior · Pesquisa de campo independente · Projeto de portfólio
