# 🏛️ Radar de Pregões Eletrônicos no Amazonas – 2026

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/marcocastro-licita/radar-pregoes-am-2026/blob/main/Radar_Pregoes_AM_2026.ipynb)

Projeto de portfólio da disciplina **Data Analytics Executivo e Inteligência para Decisão** (Prof. André Salerno) do **MBA em Inteligência Artificial e Inovação Estratégica – IPOG**.

## 👤 Sobre mim
**Marco Antonio Maciel de Castro** – Manaus/AM
CEO da **Castro Assessoria em Licitações e Contratos**. Represento empresas em pregões no Amazonas, em Rondônia e em Roraima: busca de editais, preparação para disputas, análise de editais, impugnações, recursos e representações aos Tribunais de Contas (TCE-AM e TCU).
MBA em Licitações e Contratos (IPOG) · aluno do MBA em IA e Inovação Estratégica (IPOG).

## 🎯 Objetivo do projeto
Transformar os dados públicos do **Portal Nacional de Contratações Públicas (PNCP)** num radar que responda: **quem compra, quanto, o quê, quando e com que risco**, para apoiar a decisão de em quais órgãos e objetos concentrar esforço comercial.

## 🧭 Estrutura do notebook
1. Apresentação e contexto
2. Objetivos e hipóteses (H1 a H6)
3. Dicionário de dados
4. Desenvolvimento: análises e validação das hipóteses
5. **Do dado à gestão: painel de indicadores** (estratégico × tático × operacional)
6. Conclusão final (decisão para 2027, uso do radar e resultado da 1ª semana)
7. Referências

## 📊 O que o notebook analisa
- Tendência mensal de pregões e valores em 2026
- Manaus × interior e os maiores compradores do interior
- Categorias de objeto (saúde, alimentação, combustível, fluvial etc.)
- Peso do Registro de Preços (SRP) e oportunidades de adesão
- Desconto entre o valor estimado e o homologado
- **Índice de risco por órgão** (revogação, anulação, suspensão e orçamento sigiloso)
- Transparência: pregões sem valor estimado divulgado
- **Preço unitário municipal × federal** de alimentos e água mineral (12.601 itens de 191 pregões)
- **Tempestividade da divulgação:** quando o aviso chega ao PNCP, comparado com o Diário Oficial dos Municípios do AM (AAM) e o DOU

## 🔎 Principais achados
- 2.673 pregões eletrônicos, R$ 12,2 bi estimados; Manaus tem 72% do valor, mas o interior responde por metade dos pregões
- 64% dos pregões são por Registro de Preços (SRP)
- Desconto mediano de 21% entre estimado e homologado: 28% nos federais e 16% nos municipais
- 29% dos pregões não divulgam o valor estimado (8% nos federais)
- Água mineral 20 L, leite em pó e óleo de soja têm preço estimado de 19% a 42% maior nas prefeituras que nos órgãos federais, com enorme dispersão entre municípios
- **H6 confirmada em parte e refutada em parte:** em Coari e Manacapuru o aviso sai primeiro no diário municipal e só depois no PNCP (em Coari, 13 pregões só chegaram ao PNCP depois da data original da sessão); em Parintins e Beruri o PNCP chega no mesmo dia ou antes. Para o interior, monitorar só o PNCP não basta.

## 📈 Do dado à gestão
*"Quem não tem indicador opina, não gere."* Os resultados foram organizados como um painel de indicadores ligado à estratégia:
- **Estratégico:** participação nas áreas-foco em Beruri, Parintins e Manacapuru, clientes ativos e receita
- **Tático:** taxa de vitória, valor homologado ganho, conversão do radar, disputas em órgãos de baixo risco e contratos que viram pedido
- **Operacional:** oportunidades por dia, antecedência do alerta, avisos só no diário, editais analisados e habilitação em dia

## 🚀 Do estudo à operação: o radar diário
O projeto virou rotina: de segunda a sexta-feira, às 17h de Manaus, o radar consulta o PNCP e o diário da AAM, filtra os avisos pelo ramo, região e faixa de valor de cada cliente e gera um relatório individual.
Na **primeira semana de operação (27/11 a 03/12/2026)**, analisou **mais de 1.000 contratações públicas por dia** e identificou **334 oportunidades** para os clientes. Antes, essa busca era manual e feita a cada três dias.

## 🗂️ Arquivos
| Arquivo | Conteúdo |
|---|---|
| `Radar_Pregoes_AM_2026.ipynb` | Notebook completo (Python) |
| `Radar_Pregoes_AM_2026.html` | Versão para leitura no navegador, com gráficos |
| `pncp_pregoes_AM_2026.csv` | Base extraída da API do PNCP (pregões eletrônicos – UF AM – 01/01 a 25/11/2026) |
| `pncp_itens_alimentos_AM_2026.csv` | Itens com preço unitário dos pregões de alimentação e água mineral |
| `aam_x_pncp_pregoes_2026.csv` | Cruzamento dos avisos do diário da AAM com o PNCP nos municípios de atuação |

## 🛠️ Tecnologias
Python · pandas · NumPy · Matplotlib · Seaborn · Requests · Jupyter / Google Colab · API pública do PNCP · IA generativa para automação do radar diário

## ▶️ Como executar
Clique em **"Abrir no Colab"** no topo desta página, ou rode localmente:
```bash
pip install pandas numpy matplotlib seaborn requests jupyter
jupyter notebook Radar_Pregoes_AM_2026.ipynb
```
Para baixar dados atualizados direto do PNCP, altere `ATUALIZAR = True` na primeira célula de código.

## 📚 Referências
- PNCP – API de Consulta: https://pncp.gov.br/api/consulta/swagger-ui/index.html
- AAM – Diário Oficial dos Municípios do Amazonas: https://www.diariomunicipal.com.br/aam/
- Lei nº 14.133/2021 – Lei de Licitações e Contratos Administrativos
