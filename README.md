# Power BI | Locação de Veículos

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge)
![Linguagem M](https://img.shields.io/badge/Linguagem%20M-4479A1?style=for-the-badge)

## Objetivo do projeto

Projeto educacional de Business Intelligence aplicado à gestão de locação de veículos, com foco na análise de faturamento, quilometragem, situação cadastral dos clientes e validação financeira.

A solução integra diferentes fontes de dados, permitindo transformar registros operacionais em indicadores gerenciais para apoiar a tomada de decisão.

## Dashboard principal

![Dashboard de Locação de Veículos](Locacao_Veiculos.png)

### Indicadores de desempenho (KPIs)

| Indicador | Resultado |
|---|---:|
| Quantidade de clientes | 28 |
| Faturamento total | R$ 60.256,50 |
| Quilometragem total | 40.171 km |
| Quilometragem média | 1.434,68 km |
| Tarifa média por quilômetro | R$ 1,50 |

### Funcionalidades

- Análise de faturamento por ano.
- Participação percentual no faturamento.
- Faturamento por dia da semana.
- Análise por marca e modelo.
- Segmentação por situação cadastral.
- Consulta individual por placa.
- Identificação dinâmica de marca e modelo.
- Tratamento de resultados sem registros.

## Tratamento e transformação de dados (ETL)

O processo de ETL foi desenvolvido no Power Query, utilizando linguagem M.

### Principais transformações

- Importação de arquivos Excel.
- Correção dos caminhos das fontes de dados.
- Remoção de linhas desnecessárias.
- Limpeza e padronização de textos.
- Divisão de colunas por delimitador.
- Substituição de valores.
- Adequação dos tipos de dados.
- Extração de ano, mês e dia da semana.
- Criação de colunas personalizadas.
- Identificação de inconsistências cadastrais.

### Cálculo financeiro em linguagem M

```powerquery
Table.AddColumn(
    #"Tipo Alterado2",
    "VALOR DE CONSUMO",
    each [KILOMETRO_PERCORRIDO] * [VALOR POR KM]
)
```

## Integração de dados

Foram utilizadas três modalidades de mesclagem de consultas para analisar a correspondência entre os registros de clientes e veículos.

| Mesclagem | Resultado |
|---|---:|
| LEFT OUTER JOIN | 27 registros |
| RIGHT OUTER JOIN | 28 registros |
| FULL OUTER JOIN | 28 registros |

A análise identificou um registro operacional sem correspondência na base cadastral de clientes.

Essa etapa demonstra a importância da integridade referencial e da qualidade dos dados.

## Modelagem de dados

O modelo é composto por seis tabelas:

- tb_km
- cleintes
- LEFT_JOIN
- RIGHT_JOIN
- FULLOUTER_JOIN
- MEDIDAS

Foram analisados relacionamentos ativos e inativos, cardinalidades e direções de propagação dos filtros.

O modelo possui finalidade educacional, incluindo consultas destinadas à demonstração de diferentes tipos de JOIN.

## Principais medidas DAX

### Faturamento

```dax
FAT =
COALESCE(
    SUM(tb_km[VALOR DE CONSUMO]),
    0
)
```

### Quantidade de clientes

```dax
QTDE CLI =
COALESCE(
    DISTINCTCOUNT(tb_km[ID_CLIENTE]),
    0
)
```

### Média de quilometragem

```dax
MED KM =
AVERAGE(tb_km[KILOMETRO_PERCORRIDO])
```

### Cálculo financeiro com SUMX

```dax
TT KM VALOR =
SUMX(
    tb_km,
    tb_km[KILOMETRO_PERCORRIDO] *
    tb_km[VALOR POR KM]
)
```

### Identificação dinâmica da marca

```dax
MARCA SELECIONADA =
IF(
    HASONEVALUE(tb_km[PLACA]),
    SELECTEDVALUE(tb_km[MARCA]),
    "Selecione uma placa"
)
```

### Identificação dinâmica do modelo

```dax
MODELO SELECIONADO =
IF(
    HASONEVALUE(tb_km[PLACA]),
    SELECTEDVALUE(tb_km[MODELO]),
    "Selecione uma placa"
)
```

## Validação e reconciliação financeira

![Validação Financeira](Validacao_Financeira.png)

Foi desenvolvida uma página específica para comparar os cálculos financeiros realizados no Power Query e em DAX.

| Método de cálculo | Resultado |
|---|---:|
| Power Query | R$ 60.256,50 |
| DAX - SUMX | R$ 60.256,50 |
| Diferença financeira | R$ 0,00 |

### Medida de reconciliação

```dax
DIFERENCA FINANCEIRA =
[FAT] - [TT KM VALOR]
```

### Status financeiro dinâmico

```dax
STATUS FINANCEIRO =
SWITCH(
    TRUE(),
    ISEMPTY(tb_km),
    "SEM REGISTROS",
    ABS([DIFERENCA FINANCEIRA]) < 0.005,
    "✔ VALORES CONCILIADOS",
    "⚠ DIVERGÊNCIA FINANCEIRA"
)
```

### Formatação condicional dinâmica

```dax
COR STATUS FINANCEIRO =
SWITCH(
    TRUE(),
    ISEMPTY(tb_km), "#B0B0B0",
    ABS([DIFERENCA FINANCEIRA]) < 0.005,
    "#BF80FF",
    "#FF4444"
)
```

## Testes e validação

| Cenário testado | Resultado |
|---|---|
| Segmentação por ano | Aprovado |
| Segmentação por modelo | Aprovado |
| Segmentação por situação cadastral | Aprovado |
| Segmentação por dia da semana | Aprovado |
| Consulta de placa existente | Aprovado |
| Consulta de placa inexistente | Aprovado |
| Reconciliação dos totais financeiros | Aprovado |
| Simulação de divergência financeira | Aprovado |
| Ausência de registros | Aprovado |
| Formatação condicional dinâmica | Aprovado |

A simulação de divergência financeira foi realizada temporariamente, acrescentando R$ 100,00 à medida de diferença. Após a validação, a fórmula original foi restaurada.

## Competências demonstradas

- Business Intelligence.
- Análise de dados.
- Power BI Desktop.
- Power Query e linguagem M.
- Desenvolvimento de medidas DAX.
- ETL e integração de dados.
- Modelagem de dados.
- Análise de relacionamentos.
- Indicadores de desempenho.
- Contexto de filtro.
- Qualidade de dados.
- Reconciliação financeira.
- Formatação condicional.
- Testes e validação de resultados.

## Arquivos do projeto

- `Dashboard_Locacao_Veiculos_v2.pbix` — Projeto Power BI.
- `Dashboard_Locacao_Veiculos_Portfolio.pdf` — Apresentação do relatório.
- `Locacao_Veiculos.png` — Dashboard principal.
- `Validacao_Financeira.png` — Página de reconciliação financeira.

## Considerações técnicas

O projeto utiliza fontes de dados Excel locais. A atualização dos dados em outro computador poderá exigir a configuração dos caminhos das fontes originais.

A reconciliação financeira verifica a consistência entre dois métodos de cálculo sobre a mesma base de dados, não substituindo uma auditoria financeira independente.

Projeto educacional desenvolvido e aprimorado para demonstração de competências técnicas em Business Intelligence.

## Autor

**Daniel Viana dos Santos**

Business Intelligence | Análise de Dados | Power BI | SQL

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-viana-powerbi/)

---

**Viana BI Solutions**

Transformando dados em informações estratégicas.
