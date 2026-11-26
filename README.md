# 🏛️ Radar de Pregões Eletrônicos no Amazonas – 2026

Projeto de portfólio da disciplina **Data Analytics Executivo e Inteligência para Decisão** (Prof. André Salerno) do **MBA em Inteligência Artificial e Inovação Estratégica – IPOG**.

## 👤 Sobre mim
**Marco Antonio Maciel de Castro** – Manaus/AM
Empresário do ramo de licitações e contratos públicos. Represento empresas em pregões no Amazonas: busca de editais, preparação para disputas, análise de editais, impugnações, recursos e representações aos Tribunais de Contas (TCE-AM e TCU).
MBA em Licitações e Contratos (IPOG) · aluno do MBA em IA e Inovação Estratégica (IPOG).

## 🎯 Objetivo do projeto
Transformar os dados públicos do **Portal Nacional de Contratações Públicas (PNCP)** num radar que responda: **quem compra, quanto, o quê, quando e com que risco**, para apoiar a decisão de em quais órgãos e objetos concentrar esforço comercial.

## 📊 O que o notebook analisa
- Tendência mensal de pregões e valores em 2026
- Manaus × interior e os maiores compradores do interior
- Categorias de objeto (saúde, alimentação, combustível, fluvial etc.)
- Peso do Registro de Preços (SRP) e oportunidades de adesão
- Desconto entre o valor estimado e o homologado
- **Índice de risco por órgão** (revogação, anulação, suspensão e orçamento sigiloso)
- Transparência: pregões sem valor estimado divulgado
- **Preço unitário municipal × federal** de alimentos e água mineral (12.601 itens de 191 pregões)

## 🔎 Principais achados
- 2.673 pregões eletrônicos, R$ 12,2 bi estimados; Manaus tem 72% do valor, mas o interior responde por metade dos pregões
- 64% dos pregões são por Registro de Preços (SRP)
- Desconto mediano de 21% entre estimado e homologado: 28% nos federais e 16% nos municipais
- 29% dos pregões não divulgam o valor estimado (8% nos federais)
- Água mineral 20 L, leite em pó e óleo de soja têm preço estimado de 19% a 42% maior nas prefeituras que nos órgãos federais, com enorme dispersão entre municípios

## 🗂️ Arquivos
| Arquivo | Conteúdo |
|---|---|
| `Radar_Pregoes_AM_2026.ipynb` | Notebook completo (Python) |
| `pncp_pregoes_AM_2026.csv` | Base extraída da API do PNCP (pregões eletrônicos – UF AM – 01/01 a 25/11/2026) |
| `pncp_itens_alimentos_AM_2026.csv` | Itens com preço unitário dos pregões de alimentação e água mineral |
| `Radar_Pregoes_AM_2026.html` | Versão para leitura no navegador, com gráficos |

## 🛠️ Tecnologias
Python · pandas · NumPy · Matplotlib · Seaborn · Requests · Jupyter · API pública do PNCP

## ▶️ Como executar
```bash
pip install pandas numpy matplotlib seaborn requests jupyter
jupyter notebook Radar_Pregoes_AM_2026.ipynb
```
Para baixar dados atualizados direto do PNCP, altere `ATUALIZAR = True` na primeira célula de código.

## 📚 Referências
- PNCP – API de Consulta: https://pncp.gov.br/api/consulta/swagger-ui/index.html
- Lei nº 14.133/2021 – Lei de Licitações e Contratos Administrativos
