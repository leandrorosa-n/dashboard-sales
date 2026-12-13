<div align="center">

# 📊 Análise Financeira & Performance Global de Vendas

**Dashboard Executivo em Power BI para monitoramento de Receita Bruta, Vendas Líquidas, Lucratividade, Margens e Sazonalidade por País, Segmento e Produto.**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-0A66C2?style=for-the-badge&logo=databricks&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-2ea44f?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

</div>

---

## 📑 Índice

- [Visão Geral do Projeto](#-visão-geral-do-projeto)
- [Arquitetura e Fluxo de Dados](#-arquitetura-e-fluxo-de-dados)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Base de Dados e Dicionário](#-base-de-dados-e-dicionário)
- [Indicadores-Chave de Desempenho (KPIs)](#-indicadores-chave-de-desempenho-kpis)
- [Análise Detalhada por Dimensão](#-análise-detalhada-por-dimensão)
- [Estrutura dos Dashboards](#-estrutura-dos-dashboards)
- [Conclusões e Recomendações Estratégicas](#-conclusões-e-recomendações-estratégicas)
- [Roadmap de Melhorias](#-roadmap-de-melhorias)
- [Como Reproduzir este Projeto](#-como-reproduzir-este-projeto)
- [Autor](#-autor)

---

## 🎯 Visão Geral do Projeto

Este projeto apresenta uma solução completa de **Business Intelligence (BI)** desenvolvida a partir da base histórica `Financial Sample.xlsx`, consolidando **700 registros financeiros** distribuídos entre **setembro de 2013 e dezembro de 2014**. O objetivo central é transformar dados transacionais de vendas em inteligência acionável para a tomada de decisão executiva.

A análise investiga a relação entre volume de vendas, política de descontos, custo dos produtos vendidos (COGS) e geração real de lucro líquido em **5 países** (França, Alemanha, Canadá, Estados Unidos e México), **5 segmentos de mercado** e **6 linhas de produtos**. O painel permite identificar rapidamente gargalos de rentabilidade — como segmentos de alto faturamento com margem negativa — e oportunidades de expansão comercial.

> 💡 **Destaque Executivo:** Embora os **Estados Unidos** liderem em faturamento líquido ($25,03 Mi), a **França** ($3,78 Mi) e a **Alemanha** ($3,68 Mi) lideram em geração de lucro. Além disso, o segmento **Enterprise** registrou prejuízo líquido de **-$614,55 mil**, exigindo revisão imediata de precificação e custos.

---

## 🔄 Arquitetura e Fluxo de Dados

```mermaid
flowchart LR
    A[(Financial Sample.xlsx<br/>700 registros | 16 colunas)] --> B[Power Query / ETL<br/>Limpeza e Tipagem]
    B --> C[Modelagem de Dados<br/>Métricas e Agregações]
    C --> D[Power BI Desktop<br/>3 Páginas Analíticas]
    D --> E[Relatório Executivo<br/>Apresentação em PDF]
```

---

## 🗂️ Base de Dados e Dicionário

A tabela principal (`Sheet1`) contém **16 atributos** estruturados entre dimensões categóricas, métricas financeiras e calendário:

| Coluna | Tipo | Descrição |
| :--- | :---: | :--- |
| `Segment` | Texto | Segmento de atuação do cliente (*Government, Small Business, Channel Partners, Midmarket, Enterprise*) |
| `Country` | Texto | País da operação (*France, Germany, Canada, United States of America, Mexico*) |
| `Product` | Texto | Linha de produto comercializada (*Paseo, VTT, Amarilla, Velo, Montana, Carretera*) |
| `Discount Band` | Texto | Faixa de desconto aplicada (*None, Low, Medium, High*) |
| `Units Sold` | Numérico | Quantidade de unidades vendidas na transação |
| `Manufacturing Price` | Moeda | Custo unitário de fabricação |
| `Sale Price` | Moeda | Preço unitário de tabela (venda bruta) |
| `Gross Sales` | Moeda | Faturamento bruto (`Units Sold × Sale Price`) |
| `Discounts` | Moeda | Valor total de descontos concedidos |
| `Sales` | Moeda | Faturamento líquido (`Gross Sales - Discounts`) |
| `COGS` | Moeda | Custo das Mercadorias Vendidas (*Cost of Goods Sold*) |
| `Profit` | Moeda | Lucro líquido operacional (`Sales - COGS`) |
| `Date` / `Month` / `Year` | Data | Granularidade temporal da transação (09/2013 a 12/2014) |

---

## 📈 Indicadores-Chave de Desempenho (KPIs)

| Indicador | Valor Consolidado | Observação Analítica |
| :--- | :---: | :--- |
| **Receita Bruta (`Gross Sales`)** | **$127.931.598,50** | Volume bruto total antes de deduções |
| **Descontos Concedidos (`Discounts`)** | **$9.205.248,24** | Representa **7,20%** da receita bruta |
| **Receita Líquida (`Sales`)** | **$118.726.350,26** | Base líquida faturada no período |
| **Custo dos Produtos (`COGS`)** | **$101.832.648,00** | Absorve **85,77%** da receita líquida |
| **Lucro Líquido (`Profit`)** | **$16.893.702,26** | Resultado operacional consolidado |
| **Unidades Vendidas (`Units Sold`)** | **1.125.806 un.** | Volume físico distribuído em 5 países |
| **Margem Líquida Global** | **14,23%** | Relação `Profit / Sales` consolidada |

---

## 🔍 Análise Detalhada por Dimensão

### 1. Desempenho por País
| País | Unidades Vendidas | Vendas Líquidas ($) | Lucro Líquido ($) | Participação no Lucro | Margem Líquida |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 🇫🇷 **France** | 240.931 | $24.354.174,78 | **$3.781.020,78** | 22,38% | 15,53% |
| 🇩🇪 **Germany** | 201.494 | $23.505.340,82 | **$3.680.388,82** | 21,79% | **15,66%** |
| 🇨🇦 **Canada** | 247.429 | $24.887.654,89 | **$3.529.228,89** | 20,89% | 14,18% |
| 🇺🇸 **United States of America** | 232.628 | **$25.029.830,17** | $2.995.540,67 | 17,73% | 11,97% |
| 🇲🇽 **Mexico** | 203.325 | $20.949.352,11 | $2.907.523,11 | 17,21% | 13,88% |

### 2. Desempenho por Segmento
| Segmento | Unidades Vendidas | Vendas Líquidas ($) | Lucro Líquido ($) | Margem Líquida | Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Government** | 470.674 | $52.504.260,67 | **$11.388.173,17** | 21,69% | 🟢 Principal motor de lucro |
| **Small Business** | 153.139 | $42.427.918,50 | $4.143.168,50 | 9,77% | 🟡 Alto volume, margem moderada |
| **Channel Partners** | 161.264 | $1.800.593,64 | $1.316.803,14 | **73,13%** | 🟢 Altíssima eficiência operacional |
| **Midmarket** | 172.178 | $2.381.883,08 | $660.103,08 | 27,71% | 🟢 Margem saudável |
| **Enterprise** | 168.552 | $19.611.694,38 | **-$614.545,63** | **-3,13%** | 🔴 Operação deficitária |

### 3. Desempenho por Produto
| Produto | Unidades Vendidas | Vendas Líquidas ($) | Lucro Líquido ($) | Preço Médio (`Sale Price`) | Participação no Lucro |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Paseo** | **338.240** | **$33.011.143,95** | **$4.797.437,95** | $108,18 | **28,40%** |
| **VTT** | 168.783 | $20.511.921,02 | $3.034.608,02 | $138,59 | 17,96% |
| **Amarilla** | 155.315 | $17.747.116,06 | $2.814.104,06 | $128,68 | 16,66% |
| **Velo** | 162.425 | $18.250.059,47 | $2.305.992,47 | $115,24 | 13,65% |
| **Montana** | 154.198 | $15.390.801,88 | $2.114.754,88 | $117,10 | 12,52% |
| **Carretera** | 146.846 | $13.815.307,89 | $1.826.804,89 | $111,77 | 10,81% |

---

## 🖥️ Estrutura dos Dashboards

O relatório apresentado em `Apresentação dos gráficos.pdf` está organizado em **3 visões analíticas complementares**:

1. **Página 1 — Relatório de Vendas Considerando Produtos e Segmento:**
   - Filtros dinâmicos por **Ano (2013/2014)** e **Mês**.
   - Comparativo de `Média de Sale Price por Product` (destacando a paridade de preço médio em recortes específicos de *Amarilla* e *Velo*).
   - Distribuição de `Gross Sales` por mês e segmento.
2. **Página 2 — Relatório de Vendas Considerando Países e Lucro:**
   - Cartões de KPI executivos (`Gross Sales`: 127,93 Mi | `Sales`: 118,73 Mi).
   - Gráfico de pizza de `Soma de Profit por Country` e colunas de `Soma de Sales por Country`.
   - Evolução mensal de `Soma de Profit por Mês`, evidenciando picos expressivos em **Outubro ($3,44 Mi)** e **Dezembro ($2,72 Mi)**.
3. **Página 3 — Distribuição de Lucro, Vendas e Unidades por País e Segmento:**
   - Composição de `Soma de Profit por Segment`, destacando o domínio do segmento **Government** (65,04% dos segmentos lucrativos).
   - Espaços reservados para **visuais geográficos (Mapa e Mapa Preenchido)** para distribuição espacial.

---

## 🧠 Conclusões e Recomendações Estratégicas

- **Reestruturação Urgente do Segmento Enterprise:** Apesar de movimentar $19,61 Mi em vendas líquidas, o segmento *Enterprise* gerou prejuízo de -$614,55 mil (-3,13% de margem). Recomenda-se auditar a estrutura de COGS e os níveis de desconto (`Discount Band`) concedidos a grandes contas.
- **Eficiência Europeia vs. Volume Norte-Americano:** Os Estados Unidos possuem o maior faturamento líquido ($25,03 Mi), mas a menor margem entre todos os países (11,97%). Replicar a estratégia comercial e o mix de produtos da **Alemanha (15,66%)** e da **França (15,53%)** no mercado americano pode destravar milhões em lucro adicional.
- **Escala em Channel Partners e Dependência de Government:** O segmento *Government* sustenta a maior parte do lucro global ($11,39 Mi), o que cria risco de concentração. Em contrapartida, *Channel Partners* entrega uma margem excepcional de **73,13%** — expandir esse canal é a alavanca mais eficiente para diversificar receita com baixo custo.
- **Cuidado na Leitura de Sazonalidade:** Os picos de lucro observados entre **setembro e dezembro** (especialmente outubro e dezembro) são amplificados pelo fato de a base histórica iniciar em **setembro de 2013**. Portanto, os meses de setembro a dezembro acumulam **dois ciclos anuais (2013 + 2014)**, enquanto janeiro a agosto contemplam apenas 2014.
- **Atenção Técnica nos Visuais de Mapa:** Na página 3 do PDF exportado, os visuais de mapa aparecem desabilitados por política padrão de segurança do Power BI Desktop. Para reativá-los, basta acessar: `Arquivo > Opções e configurações > Opções > Global > Segurança` e habilitar os visuais de mapa.

---

## 🛠️ Roadmap de Melhorias

- [x] Ingestão e análise exploratória da base `Financial Sample.xlsx`
- [x] Construção das 3 páginas analíticas no Power BI
- [ ] Habilitar visuais de mapa geográfico nas configurações de segurança do Power BI
- [ ] Criar tabela calendário (`dCalendario`) em DAX para análises *Year-over-Year (YoY)* sem distorção sazonal
- [ ] Substituir o gráfico de pizza de `Gross Sales por Gross Sales` (Página 1) por um gráfico de barras horizontais ordenado por Produto/Segmento para maior clareza visual
- [ ] Adicionar página de simulação de cenários (*What-If Parameters*) para testar redução de descontos no segmento *Enterprise*

---

## 🚀 Como Reproduzir este Projeto

1. Faça o clone deste repositório:
   ```bash
   git clone [https://github.com/leandrorosa-n/analise-financeira-vendas-powerbi.git](https://github.com/leandrorosa-n/analise-financeira-vendas-powerbi.git)
   ```
2. Abra o **Power BI Desktop** (versão mais recente).
3. Conecte a fonte de dados ao arquivo `data/Financial Sample (1).xlsx`.
4. Caso utilize os visuais geográficos, habilite os mapas em `Opções > Global > Segurança`.
5. Explore os filtros interativos de ano, mês, país e segmento.

---

## 👨‍💻 Autor

**Leandro Rosa**  
Especialista em Dados, Automação e Inteligência Tributária/Financeira  

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/leandrorosa-n)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/)
