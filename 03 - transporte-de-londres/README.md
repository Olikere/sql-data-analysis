# 03 - Rede de transporte de Londres (TfL)

Projeto guiado de nível básico do **DataCamp** com dados de viagens da rede de transporte público de Londres (Transport for London, TfL), entre 2010 e 2022. O objetivo é responder a três perguntas com consultas SQL.

- **Projeto:** 03 - Dataset real (projeto guiado)
- **Fonte dos dados:** dados públicos da TfL no [London Datastore](https://data.london.gov.uk/dataset/public-transport-journeys-type-transport), em versão levemente modificada pelo DataCamp
- **Banco e tabela:** Snowflake, `TFL.JOURNEYS`
- **Ferramenta:** DataCamp Workspace
- **Status:** Concluído

> Os enunciados estão parafraseados e as consultas e interpretações são de minha autoria. Os dados pertencem aos seus respectivos proprietários e o arquivo do dataset não está neste repositório.

---

## Contexto

A TfL gerencia o transporte público de Londres: metrô (Underground), Overground, DLR, ônibus, bondes, serviços fluviais, o teleférico Emirates Airline e outros. A tabela traz o volume de viagens, em milhões, por tipo de transporte. Os dados originais da TfL são organizados por **período de relatório** (13 por ano), e não por mês do calendário.

## Dados usados

Tabela `TFL.JOURNEYS`:

| Coluna | Significado | Tipo |
|--------|-------------|------|
| `MONTH` | Mês, segundo a descrição do projeto (1 = janeiro). Na prática, a numeração parece seguir o ano fiscal, em que 1 = abril | inteiro |
| `YEAR` | Ano (parece ser o ano fiscal, que começa em abril) | inteiro |
| `DAYS` | Número de dias do mês, segundo a descrição do projeto | inteiro |
| `REPORT_DATE` | Data de relatório, que cai no fim de cada trimestre | data |
| `JOURNEY_TYPE` | Modalidade de transporte | texto |
| `JOURNEYS_MILLIONS` | Milhões de viagens | decimal |

Cada linha é a combinação de um período com um tipo de transporte. No Snowflake, nomes de bancos, tabelas e colunas são em maiúsculas por padrão.

## Índice

1. [Pergunta 1: tipos de transporte mais populares](#pergunta-1-tipos-de-transporte-mais-populares)
2. [Pergunta 2: meses mais populares do teleférico](#pergunta-2-meses-mais-populares-do-teleférico)
3. [Pergunta 3: anos menos populares do metrô](#pergunta-3-anos-menos-populares-do-metrô)

---

## Pergunta 1: tipos de transporte mais populares

### Pergunta
Quais são os tipos de transporte mais populares, medidos pelo total de viagens?

### Consulta
```sql
SELECT
    JOURNEY_TYPE,
    SUM(JOURNEYS_MILLIONS) AS "TOTAL_JOURNEYS_MILLIONS"
FROM TFL.JOURNEYS
GROUP BY JOURNEY_TYPE
ORDER BY TOTAL_JOURNEYS_MILLIONS DESC;
```

### Resultado

| JOURNEY_TYPE | TOTAL_JOURNEYS_MILLIONS |
|--------------|-------------------------|
| Bus | 24905.19394699 |
| Underground & DLR | 15020.466543504 |
| Overground | 1666.8456664279 |
| TfL Rail | 411.3134209833 |
| Tram | 314.6898754821 |
| Emirates Airline | 14.5837175749 |

### Interpretação
O ônibus (`Bus`) é o tipo de transporte com mais viagens no período, com cerca de 24.905 milhões, seguido do `Underground & DLR`, com cerca de 15.020 milhões, e do `Overground`, com cerca de 1.667 milhões. Ônibus e metrô somam cerca de 94% de todas as viagens da tabela, e o teleférico fica em último, com cerca de 15 milhões.

### Limitações e decisões
- **Decisões de interpretação:** como cada tipo aparece em vários períodos, somei as viagens por tipo (`SUM` com `GROUP BY`) e ordenei do maior para o menor total.
- **O que o resultado não diz:** o ranking é acumulado em todo o período dos dados. Tipos que começaram a ser medidos mais tarde, ou que têm períodos sem dados, podem acumular menos viagens sem que isso signifique que sejam menos usados. Os valores nulos são ignorados pelo `SUM`.
- **Alternativas consideradas:** para comparar tipos de forma mais justa, daria para calcular a média por período de cada um, e não o total.

---

## Pergunta 2: meses mais populares do teleférico

### Pergunta
Quais foram os cinco meses (com o ano) de maior movimento no teleférico Emirates Airline, em milhões de viagens arredondadas para duas casas decimais, sem valores nulos?

### Consulta 1: os cinco meses de maior movimento
```sql
SELECT
    MONTH,
    YEAR,
    ROUND(JOURNEYS_MILLIONS, 2) AS "ROUNDED_JOURNEYS_MILLIONS"
FROM TFL.JOURNEYS
WHERE JOURNEY_TYPE = 'Emirates Airline'
  AND ROUNDED_JOURNEYS_MILLIONS IS NOT NULL
ORDER BY ROUNDED_JOURNEYS_MILLIONS DESC
LIMIT 5;
```

### Consulta 2: o que significam MONTH e REPORT_DATE (apoio)
```sql
SELECT
    MONTH,
    YEAR,
    REPORT_DATE,
    JOURNEYS_MILLIONS
FROM TFL.JOURNEYS
WHERE JOURNEY_TYPE = 'Emirates Airline'
  AND JOURNEYS_MILLIONS IS NOT NULL
ORDER BY REPORT_DATE
LIMIT 10;
```

### Resultado

Consulta 1:

| MONTH | YEAR | ROUNDED_JOURNEYS_MILLIONS |
|-------|------|---------------------------|
| 5 | 2012 | 0.53 |
| 6 | 2012 | 0.38 |
| 4 | 2012 | 0.24 |
| 5 | 2013 | 0.19 |
| 5 | 2015 | 0.19 |

Consulta 2 (apoio):

| MONTH | YEAR | REPORT_DATE | JOURNEYS_MILLIONS |
|-------|------|-------------|-------------------|
| 4 | 2012 | 2012-09-30 | 0.236025 |
| 5 | 2012 | 2012-09-30 | 0.534218 |
| 6 | 2012 | 2012-09-30 | 0.381347 |
| 9 | 2012 | 2012-12-31 | 0.119806 |
| 7 | 2012 | 2012-12-31 | 0.163217 |
| 8 | 2012 | 2012-12-31 | 0.181075 |
| 10 | 2012 | 2013-03-31 | 0.11049 |
| 11 | 2012 | 2013-03-31 | 0.072604 |
| 12 | 2012 | 2013-03-31 | 0.11707 |
| 1 | 2013 | 2013-06-30 | 0.138309 |

### Interpretação
Os três meses de maior movimento são os meses 4, 5 e 6 de 2012: o mês 5, com 0,53 milhão de viagens, o mês 6, com 0,38, e o mês 4, com 0,24. Os dois seguintes empatam em 0,19 milhão (mês 5 de 2013 e mês 5 de 2015). O pico de 2012 é quase o dobro do segundo colocado.

Pela consulta de apoio, os meses 4, 5 e 6 de 2012 compartilham a mesma `REPORT_DATE`, 30/09/2012, o fim do trimestre julho-setembro. Tudo indica que `MONTH` segue o ano fiscal da TfL, em que o mês 1 é abril, e que esses meses correspondem a julho, agosto e setembro de 2012. Isso é coerente com o teleférico ter começado a operar em 28 de junho de 2012 e com o pico ocorrer no verão dos Jogos Olímpicos de Londres, embora a tabela não registre a causa.

### Limitações e decisões
- **Decisões de interpretação:** filtrei o tipo `'Emirates Airline'` e excluí os valores nulos. No Snowflake, os nulos aparecem primeiro na ordem decrescente por padrão, então sem esse filtro eles tomariam o topo do ranking.
- **O que o resultado não diz:** a descrição do projeto diz que `MONTH` é o mês do calendário, mas os dados sugerem outra coisa (veja a interpretação acima), então os "meses" do ranking podem não ser os do calendário. Além disso, ordenei pelo valor já arredondado, e empates na fronteira do `LIMIT 5` são cortados de forma arbitrária (aqui, os dois últimos valores já são iguais).
- **Alternativas consideradas:** usar o alias `ROUNDED_JOURNEYS_MILLIONS` no `WHERE` funciona no Snowflake, mas outros bancos não aceitam. Para ser portável, o filtro poderia usar `JOURNEYS_MILLIONS IS NOT NULL`. A fonte original da TfL avisa que os períodos não têm todos o mesmo tamanho e que os dados não são ajustados por isso, então a coluna `DAYS` poderia ser usada para calcular uma média diária.

---

## Pergunta 3: anos menos populares do metrô

### Pergunta
Quais foram os cinco anos com o menor volume de viagens do Underground & DLR?

### Consulta 1: os cinco anos de menor volume
```sql
SELECT
    YEAR,
    JOURNEY_TYPE,
    SUM(JOURNEYS_MILLIONS) AS "TOTAL_JOURNEYS_MILLIONS"
FROM TFL.JOURNEYS
WHERE JOURNEY_TYPE LIKE '%Underground%'
GROUP BY
    YEAR,
    JOURNEY_TYPE
ORDER BY TOTAL_JOURNEYS_MILLIONS ASC
LIMIT 5;
```

### Consulta 2: quantos meses há em cada ano (apoio)
```sql
SELECT
    YEAR,
    COUNT(*) AS "MONTHS_REPORTED"
FROM TFL.JOURNEYS
WHERE JOURNEY_TYPE LIKE '%Underground%'
GROUP BY YEAR
ORDER BY YEAR;
```

### Resultado

| YEAR | JOURNEY_TYPE | TOTAL_JOURNEYS_MILLIONS |
|------|--------------|-------------------------|
| 2020 | Underground & DLR | 310.179316314 |
| 2021 | Underground & DLR | 748.4525442 |
| 2022 | Underground & DLR | 1064.8590086 |
| 2010 | Underground & DLR | 1096.14558838 |
| 2011 | Underground & DLR | 1156.64765448 |

Consulta de apoio: todos os anos, de 2010 a 2022, têm 12 meses de dados, então os totais anuais são comparáveis entre si.

### Interpretação
O ano com menos viagens do metrô é 2020, com cerca de 310 milhões, muito abaixo dos demais. Em seguida vêm 2021 (cerca de 748 milhões), 2022 (cerca de 1.065 milhões), 2010 (cerca de 1.096 milhões) e 2011 (cerca de 1.157 milhões). Se `YEAR` for o ano fiscal, como a pergunta 2 sugere, 2020 corresponde a abril de 2020 a março de 2021. Os anos de 2020 e 2021 coincidem com a pandemia de COVID-19 e suas restrições de circulação, mas a tabela mostra a queda, e não a causa.

### Limitações e decisões
- **Decisões de interpretação:** somei as viagens por ano e ordenei do menor para o maior. Usei `LIKE '%Underground%'` para selecionar o tipo. Como a consulta 1 da pergunta 1 mostra que só existe um tipo com esse trecho no nome (`Underground & DLR`), o resultado seria o mesmo com igualdade exata.
- **O que o resultado não diz:** a consulta de apoio mostra que todos os anos têm 12 meses de dados, então a diferença entre os totais não vem de anos incompletos. Ela também não explica o motivo da queda: 2010 e 2011 aparecem entre os menores, o que pode refletir um uso menor no início da série e não um evento específico.
- **Alternativas consideradas:** como todos os anos têm 12 meses, o total anual já é comparável e não foi preciso usar a média mensal.

---

## Observações
Este é um projeto guiado, e vim de exercícios em SQLite para um banco Snowflake. Reparei em diferenças de comportamento entre bancos: nomes em maiúsculas por padrão, alias aceito no `WHERE` e posição dos valores nulos na ordenação.

Depois de terminar, comparei as minhas consultas com a solução de referência do projeto. A lógica e os resultados coincidiram nas três perguntas, e as diferenças foram só de estilo (aliases entre aspas e `ASC` explícito na ordenação).

O ponto que mais me ensinou foi desconfiar da descrição das colunas: o projeto diz que `MONTH` é o mês do calendário, mas o resultado mostrou o teleférico com viagens antes da data de inauguração. Ao conferir `REPORT_DATE`, vi que ela cai no fim de cada trimestre e que a numeração parece seguir o ano fiscal. Conferir o que cada linha representa, e se os períodos têm a mesma cobertura, vale tanto quanto escrever a consulta.
