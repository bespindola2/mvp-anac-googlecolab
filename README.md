# MVP – Análise de Dados e Boas Práticas: Atrasos dos voos regulares no Brasil em 2025 (ANAC VRA)

> MVP da disciplina de Análise de Dados e Boas Práticas (MBA PUC-Rio). Análise exploratória e pré-processamento da base **Voo Regular Ativo (VRA) 2025** da ANAC, executados no **Google Colab**, para descrever como os atrasos na partida se distribuem entre companhias aéreas, aeroportos, horários do dia e meses do ano.

**Autor:** Bernardo Spindola Gomes  
**Notebook no Google Colab:** [https://colab.research.google.com/github/bespindola2/mvp-anac-googlecolab/blob/main/MVP_ANAC_VRA_2025.ipynb)]

**Versão:** v5

## Estrutura do repositório

```
(raiz do repositório)
MVP_ANAC_VRA_2025.ipynb   -> notebook completo (problema, dados, EDA, decisões, conclusões)
dados/                    -> 12 arquivos mensais do VRA 2025, compactados em .zip
   VRA_20251.zip ... VRA_202512.zip
docs/img/                 -> figuras geradas pelo notebook, usadas neste README
README.md                 -> este arquivo
```

O notebook segue a mesma ordem dos capítulos abaixo:

| Capítulo do README | Seção do notebook |
|---|---|
| 1. Problema e perguntas | 1. Problema e perguntas |
| 2. Fonte e significado dos dados | 2. Fonte e significado dos dados |
| 3. Ambiente e carregamento | 3. Ambiente e carregamento |
| 4. Análise exploratória | 4. Análise exploratória (4.1 a 4.3) |
| 5. Pré-processamento e decisões | 5. Pré-processamento e decisões (D1 a D3) |
| 6. Respostas e conclusão | 6. Respostas e conclusão |
| 7. Referências e uso de IA | Referências e declaração de uso de IA |
| 8. Checklist de entrega | 7. Checklist de entrega |

---

## 1. Problema e perguntas

### Contexto e objetivo
O atraso de voos afeta passageiros, companhias aéreas e aeroportos: gera perda de conexões, custos de reacomodação e insatisfação, e é um dos indicadores de qualidade acompanhados pela ANAC. O trabalho usa o VRA de 2025 para descrever como os atrasos na partida se distribuem entre companhias, aeroportos, horários do dia e meses do ano.

- **Unidade de observação:** a etapa de voo. Cada linha é um voo programado de uma companhia entre um aeroporto de origem e um de destino, com data e hora previstas, horários reais e situação final (realizado ou cancelado).
- **Objetivo analítico:** descritivo. Identificar padrões de atraso e preparar uma base limpa para essa análise. Não há treino de modelos.

### Hipóteses
- **H1:** a proporção de voos realizados com atraso na partida superior a 15 minutos difere entre as principais companhias aéreas e entre os principais aeroportos de origem em 2025.
- **H2:** a proporção de voos atrasados aumenta ao longo do dia (horário previsto de partida) e é maior nos meses de alta temporada (janeiro, julho e dezembro).

### Premissas e restrições
- Recorte: voos com partida prevista em 2025, conforme os 12 arquivos mensais publicados pela ANAC.
- **Atraso na partida** = partida real − partida prevista, em minutos. Um voo é **atrasado** quando esse valor passa de 15 minutos, limiar usado com frequência no setor para medir pontualidade.
- As taxas de H1 e H2 são calculadas sobre voos realizados com horário previsto e real (decisão D1).
- O VRA não informa a causa do atraso (a justificativa está toda como "N/A" em 2025), nem clima, ocupação ou aeronave. Os dados permitem descrever diferenças entre grupos, mas não explicar por que elas ocorrem. As diferenças não foram testadas estatisticamente e não indicam causa.

---

## 2. Fonte e significado dos dados

### Fonte dos dados
**Voo Regular Ativo (VRA)**, publicado pela Agência Nacional de Aviação Civil (ANAC) no seu Portal de Dados Abertos:
https://sistemas.anac.gov.br/dadosabertos/Voos%20e%20opera%C3%A7%C3%B5es%20a%C3%A9reas/Voo%20Regular%20Ativo%20(VRA)/

O conjunto também está catalogado no Portal Brasileiro de Dados Abertos: https://dados.gov.br/dados/conjuntos-dados/dadosabertos-areas-de-atuacao-voos-e-operacoes-aereas-voo-regular-ativo-vra

| Item | Descrição |
|---|---|
| Arquivos | 12 CSVs mensais, `VRA_20251.csv` a `VRA_202512.csv` (pastas `01 - Janeiro` a `12 - Dezembro`), de 11 a 13 MB cada |
| Atualização | A primeira linha de cada arquivo traz `Atualizado em: 2026-11-28` |
| Formato | Separador `;`, UTF-8, primeira linha de metadado antes do cabeçalho |
| Período | Voos com partida prevista entre janeiro e dezembro de 2025 |
| Volume | 1.006.113 linhas, de 79.004 (fevereiro) a 89.674 (janeiro) por mês |
| Dados pessoais | Não há |

### Cópia usada no notebook
O GitHub não aceita, pelo navegador, arquivos acima de 25 MB por envio. Por isso cada CSV foi compactado **sem alteração** em um `.zip` de mesmo nome e publicado na pasta [`dados/`](dados/) deste repositório. O notebook lê os arquivos pela URL *raw* e o próprio pandas descompacta:

```
https://raw.githubusercontent.com/bespindola2/mvp-anac-googlecolab/main/dados/
```

Nenhum filtro foi aplicado antes da carga; todos os recortes estão documentados no notebook (decisões D1 a D3).

### Licença e condições de uso
Os dados são **dados abertos governamentais**, publicados pela ANAC no seu Portal de Dados Abertos e no Portal Brasileiro de Dados Abertos (dados.gov.br), no âmbito da Lei de Acesso à Informação (Lei nº 12.527/2011) e da Política de Dados Abertos do Poder Executivo Federal (Decreto nº 8.777/2016). Pelo decreto, dados abertos podem ser livremente utilizados, consumidos ou cruzados, com a exigência de **citar a autoria ou a fonte**. Neste trabalho a fonte é citada como: *ANAC, Voo Regular Ativo (VRA), arquivos de 2025*. O uso acadêmico deste MVP está dentro dessas condições.

### Dicionário das variáveis

| Variável (notebook) | Coluna original | Significado | Tipo | Unidade ou categorias | Observações e ausências |
|---|---|---|---|---|---|
| `empresa` | ICAO Empresa Aérea | Companhia aérea operadora | Categórico nominal | Código ICAO de 3 letras (ex.: AZU, GLO, TAM) | Identificador |
| `numero_voo` | Número Voo | Número comercial do voo | Texto | — | Identificador |
| `codigo_di` | Código Autorização (DI) | Tipo de autorização do voo | Categórico | 0 = voo regular; demais códigos (1 a 9, D, E) indicam outras autorizações, como voos extras | Sem ausências |
| `tipo_linha` | Código Tipo Linha | Natureza da linha | Categórico | N = nacional, I = internacional, C = cargueiro nacional, G = cargueiro internacional | "NA" em 460 linhas, tratado como não informado |
| `origem` | ICAO Aeródromo Origem | Aeroporto de partida | Categórico nominal | Código ICAO de 4 letras (ex.: SBGR) | Identificador |
| `destino` | ICAO Aeródromo Destino | Aeroporto de chegada | Categórico nominal | Código ICAO de 4 letras | Identificador |
| `partida_prevista` | Partida Prevista | Data e hora programada de partida | Data/hora | AAAA-MM-DD HH:MM:SS (horário de Brasília) | "null" = ausente; parte dos valores tem a fração ".100000000" |
| `partida_real` | Partida Real | Data e hora efetiva de partida | Data/hora | AAAA-MM-DD HH:MM:SS | "null" quando o voo foi cancelado |
| `chegada_prevista` | Chegada Prevista | Data e hora programada de chegada | Data/hora | AAAA-MM-DD HH:MM:SS | "null" = ausente; parte com ".100000000" |
| `chegada_real` | Chegada Real | Data e hora efetiva de chegada | Data/hora | AAAA-MM-DD HH:MM:SS | "null" quando o voo foi cancelado |
| `situacao` | Situação Voo | Situação final da etapa | Categórico nominal | REALIZADO, CANCELADO | Sem ausências |
| `justificativa` | Código Justificativa | Justificativa informada pela companhia | Categórico | Códigos da ANAC | 100% "N/A" em 2025; não usada |
| `arquivo_origem` | — (criada na carga) | Arquivo mensal de origem da linha | Texto | VRA_20251 … VRA_202512 | Rastreabilidade |
| `atraso_partida_min` | derivada | Partida real − partida prevista | Numérica contínua | minutos (negativo = antecipação) | Ausente se faltar algum horário |
| `atraso_chegada_min` | derivada | Chegada real − chegada prevista | Numérica contínua | minutos | Ausente se faltar algum horário |
| `atrasado_15` | derivada | Atraso na partida maior que 15 min | Binária | 1 = sim, 0 = não | Só para voos com partida real |
| `mes` | derivada | Mês da partida prevista | Ordinal | 1 a 12 | — |
| `hora_prevista` | derivada | Hora da partida prevista | Ordinal | 0 a 23 | — |
| `dia_semana` | derivada | Dia da semana da partida prevista | Ordinal | 0 = segunda … 6 = domingo | — |

---

## 3. Ambiente e carregamento

O notebook roda no **Google Colab**, sem tokens nem credenciais. Versões registradas na execução:

| Componente | Versão |
|---|---|
| Python | 3.13.18 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |

Passo a passo da carga:
1. Os 12 `.zip` são lidos diretamente da URL *raw* do GitHub, pulando a linha de metadado e com todas as colunas como **texto**, para preservar os valores como vieram.
2. Os arquivos são empilhados em `df_original` (1.006.113 linhas × 13 colunas: as 12 originais e `arquivo_origem`), que fica como cópia fiel.
3. É criada a visão de trabalho `df`, com nomes curtos de colunas e espaços removidos das bordas dos textos. As datas são convertidas em **colunas novas**, mantendo as originais.

**Para reproduzir:** abra o notebook no Colab e execute todas as células em ordem (*Ambiente de execução → Executar tudo*). Os dados são baixados automaticamente do repositório.

---

## 4. Análise exploratória

### 4.1 Dimensões, tipos e qualidade
Antes de qualquer transformação foi feito um diagnóstico da base. Resultado das verificações:

| Dimensão | Verificação | Ocorrências | Tratamento |
|---|---|---|---|
| Completude | Horários reais com "null" | 27.634 | São exatamente os voos cancelados (esperado). Tratado em D1 |
| Completude | Horários previstos com "null" | 28.498 | Todos voos realizados com código DI ≠ 0 (fora da programação regular). Sem referência para medir atraso; ficam fora em D1 |
| Completude | `tipo_linha` = "NA" | 460 | Tratado como não informado; sai no recorte de D3 |
| Completude | `justificativa` = "N/A" | 100% | Variável não usada |
| Formato | Horários previstos com a fração ".100000000" | 66.695 | Texto cortado nos segundos; depois disso todos os valores viram data |
| Unicidade | Linhas idênticas em todas as colunas | 4 | Mantidas |
| Unicidade | Linhas que repetem empresa + voo + origem + partida prevista | 23.070 (2,3%) | Mantidas: boa parte são voos sem horário previsto, em que a chave não identifica o voo |
| Consistência | Origem igual ao destino | 4.401 | Mantidas (possíveis retornos ao aeroporto de partida) |
| Consistência | Partida prevista em 2026 | 22 | Mantidas (voos do fim de dezembro) |
| Consistência | Partida real mais de 1 dia antes da prevista | 235 | Indica erro de data. Tratado em D2 |
| Extremos | Atraso entre −2.890 e 44.635 min | 1.472 antecipações > 60 min; 2.520 atrasos > 6 h; 266 atrasos > 24 h | Tratado em D2 |
| Extremos | Acima de Q3 + 1,5×IQR (30 min) | 83.921 | Reflete a cauda longa natural dos atrasos, e não erro |

### 4.2 Estatísticas descritivas
Medidas de posição e dispersão só fazem sentido para os atrasos em minutos e para a proporção de atrasados. Empresa, aeroportos, número do voo, código DI e tipo de linha são códigos, descritos por frequência e número de categorias.

| Medida | Atraso na partida (min) | Atraso na chegada (min) |
|---|---|---|
| Voos com valor | 949.981 | 949.981 |
| Mínimo | −2.890 | −2.984 |
| Máximo | 44.635 | 44.625 |
| Média | 7,08 | 3,04 |
| Mediana | −2 | −5 |
| Moda | 0 | −10 |
| Desvio-padrão | 83,4 | 84,2 |
| P90 | 27 | 26 |
| P99 | 158 | 155 |

Principais leituras:
- O atraso típico é pequeno: mais da metade dos voos parte no horário ou antes. A média bem acima da mediana e o desvio-padrão alto indicam uma cauda longa de atrasos grandes. Por isso a **mediana** e a **taxa acima de 15 min** descrevem melhor o comportamento típico.
- **17,0%** dos voos com atraso calculado partiram mais de 15 minutos depois do previsto. É a referência para comparar grupos em H1 e H2.
- 97,25% dos voos foram realizados e 2,75% cancelados.
- Tipo de linha: N 80,0%, I 16,3%, G 2,1%, C 1,5%. `codigo_di` = 0 em 96,3% das linhas.
- O mercado é concentrado: são 111 companhias, mas AZU (29,8%), TAM (29,0%) e GLO (24,7%) somam 83,4% das linhas. Os 10 maiores dos 384 aeroportos de origem concentram 60,5% das partidas.

### 4.3 Distribuições e relações entre variáveis
As figuras usam os voos com horário real de partida. **Taxa de atraso** = proporção de voos com atraso na partida maior que 15 minutos.

#### Figura 1 – Situação dos voos por mês
![Figura 1](docs/img/fig1_situacao_mes.png)

O volume de voos é estável ao longo de 2025 (de cerca de 77 mil em fevereiro a 87 mil em janeiro, com horário previsto). Os cancelamentos são baixos em todos os meses, de 2,17% (agosto) a 3,98% (dezembro), e um pouco maiores em dezembro, janeiro (3,68%) e fevereiro (3,59%). Julho (2,71%) não se destaca.

#### Figura 2 – Distribuição do atraso na partida
![Figura 2](docs/img/fig2_distribuicao_atraso.png)

A distribuição é muito concentrada perto de zero e muito assimétrica à direita (assimetria de 170). 54,4% dos voos partem antes do horário, a mediana é −2 min e 17,0% passam de 15 min. O boxplot em escala completa mostra valores isolados acima de 10.000 min e abaixo de −1.000 min.

#### Figura 3 – Taxa de atraso por companhia aérea (H1)
![Figura 3](docs/img/fig3_taxa_companhia.png)

Companhias com pelo menos 3.000 voos realizados. Entre as três maiores, **GLO (12,9%)** e **AZU (14,0%)** ficam abaixo da taxa geral e **TAM (17,8%)** fica acima. As maiores taxas são de companhias estrangeiras com voos internacionais: TAP 42,8% (9.950 voos), AFR 37,3%, UAL 31,5%, JAT 29,9% e AAL 28,9%. A comparação mistura o efeito da companhia com o da rota e do aeroporto.

#### Figura 4 – Taxa de atraso nos 15 aeroportos de origem com mais partidas (H1)
![Figura 4](docs/img/fig4_taxa_aeroporto.png)

**Guarulhos (SBGR)** tem a maior taxa, 24,3% (140.031 voos), e a única mediana positiva (+3 min). **Santos Dumont (SBRJ, 9,9%)** e **Brasília (SBBR, 11,1%)** têm as menores; os demais ficam entre 11,7% e 16,8%. SBGR concentra voos internacionais e de longa distância, então parte da diferença pode vir do tipo de voo.

#### Figura 5 – Taxa de atraso por hora prevista de partida (H2)
![Figura 5](docs/img/fig5_taxa_hora.png)

A taxa cresce ao longo do dia: mínima às 5h (8,3%), sobe quase sem interrupção das 7h (13,2%) às 17h (21,5%) e fica entre 20% e 23% até as 23h. A meia-noite tem 23,1%, mas com só 9.467 voos. O padrão é coerente com o efeito cascata entre voos da mesma aeronave, que o VRA não permite confirmar.

#### Figura 6 – Taxa de atraso por mês e companhia (H2 e H1)
![Figura 6](docs/img/fig6_mes_companhia.png)

**Dezembro** é o pior mês (28,0%), com aumento nas três grandes: TAM 31%, GLO 26% e AZU 25%, contra 8% a 20% nos outros meses. A taxa geral vai de 14,1% (março, maio e agosto) a 28,0%; janeiro (16,7%) e julho (16,3%) ficam perto da taxa anual. Companhias pequenas oscilam muito mês a mês por terem poucos voos.

#### Figura 7 – Atraso na partida × atraso na chegada
![Figura 7](docs/img/fig7_partida_chegada.png)

O atraso na chegada acompanha de perto o da partida (Pearson 0,987; Spearman 0,744), em geral um pouco menor, o que sugere folga nos tempos de voo programados. Isso justifica usar o atraso na partida como medida principal. A janela de −60 a 240 min contém 99,2% dos pares.

---

## 5. Pré-processamento e decisões

### 5.1 Plano e prevenção de vazamento
O trabalho é descritivo: não há modelo, alvo de previsão nem parâmetros aprendidos, então a divisão em treino e teste não se aplica e não há risco de vazamento. As variáveis numéricas não foram escalonadas, porque a análise compara proporções e medianas em minutos.

A EDA apontou três pontos a tratar, um por decisão:
1. voos cancelados e voos sem horário previsto, em que não há como medir atraso (**D1**);
2. uma cauda longa de atrasos, com valores de vários dias que indicam erro de registro (**D2**);
3. muitas companhias e aeroportos com poucos voos e linhas de natureza diferente (**D3**).

Cada decisão executa e compara **duas alternativas** antes da escolha.

### 5.2 D1 – Voos cancelados e registros sem horário real

| | Alternativa A (escolhida) | Alternativa B |
|---|---|---|
| Regra | Taxa de atraso só entre voos realizados com horário real; cancelamento como indicador separado | Taxa de irregularidade: atraso > 15 min **ou** cancelado |
| Voos na base | 949.981 (94,4%) | 977.615 (97,2%) |

**Por que A:** H1 e H2 tratam de atraso, e um voo cancelado não tem horário real. Somar cancelamentos misturaria dois fenômenos. Os 28.498 voos sem horário previsto ficam fora das duas alternativas.

**Efeito da escolha:** na alternativa B, ACN sobe da 10ª para a 6ª posição e SKU da 13ª para a 7ª, por terem cancelamento de 13,8% e 13,6%. GLO e AZU têm as menores taxas nas duas alternativas, e TAP e AFR as maiores. Limitação: uma companhia que cancela muito pode parecer pontual em A, por isso o cancelamento é lido junto.

### 5.3 D2 – Valores extremos do atraso

| Medida | A: manter todos | B: excluir fora de [−60, 1.440] min (escolhida) |
|---|---|---|
| Voos | 949.981 | 948.243 (−1.738; 0,18%) |
| Média | 7,08 | 7,42 |
| Mediana | −2 | −1 |
| Desvio-padrão | 83,4 | 45,3 |
| P99 | 158 | 155 |
| Máximo | 44.635 | 1.440 |
| Taxa > 15 min | 17,0% | 17,0% |

![D2 – boxplot das alternativas](docs/img/d2_boxplot_alternativas.png)

**Por que B:** antecipações de mais de uma hora e atrasos de mais de um dia são raros e, pelos exemplos da EDA (partidas registradas um ou dois dias antes do previsto e um atraso de 31 dias), indicam erro de data. A decisão muda as medidas sensíveis a extremos, mas não a taxa usada em H1 e H2. Na média por companhia o efeito aparece, por exemplo, na AZU (de 2,2 para 4,0 min). Limitação: atrasos reais de mais de 24 h também saem, e erros de data menores que um dia podem ficar.

### 5.4 D3 – Recorte de escopo e agrupamento de categorias pouco frequentes

| Medida | A: todas as categorias | B: linha nacional + agrupamento (escolhida) |
|---|---|---|
| Voos | 948.243 | 775.247 |
| Companhias | 106 (90 com menos de 3.000 voos) | 5 grupos: ACN, AZU, GLO, TAM e OUTRAS |
| Aeroportos de origem | 298 | 16 grupos: 15 maiores + OUTROS |
| Taxa de atraso geral | 17,0% | 14,9% |

Na alternativa B também foi criada a **faixa horária** (madrugada, manhã, tarde, noite), versão discretizada da hora.

**Por que B:** as perguntas tratam do transporte aéreo doméstico; voos internacionais e cargueiros têm operação diferente, e agrupar categorias pequenas evita comparar taxas instáveis. A queda da taxa geral (17,0% → 14,9%) confirma que os voos não nacionais atrasam mais.

Resultado na visão final:

| Companhia | Voos | Taxa de atraso |
|---|---|---|
| GLO | 216.650 | 12,9% |
| AZU | 278.748 | 13,8% |
| TAM | 259.325 | 17,4% |
| ACN | 13.941 | 19,0% |
| OUTRAS | 6.583 | 20,5% |

| Faixa horária | Voos | Taxa de atraso |
|---|---|---|
| Madrugada (0–5h) | 74.591 | 7,6% |
| Manhã (6–11h) | 253.219 | 11,3% |
| Tarde (12–17h) | 264.635 | 17,4% |
| Noite (18–23h) | 182.802 | 19,3% |

Limitação: OUTRAS junta companhias com perfis diferentes e não deve ser lida como uma companhia; as conclusões da visão final valem só para o mercado doméstico.

### 5.5 Estado final dos dados

| Visão | Linhas | Colunas | Conteúdo |
|---|---|---|---|
| `df_original` | 1.006.113 | 13 | Cópia fiel dos 12 arquivos, só empilhados |
| `df` | 1.006.113 | 23 | Nomes curtos, datas convertidas e variáveis derivadas |
| `df_realizados` | 949.981 | 23 | Visão de atraso após D1 |
| `df_analise` | 775.247 | 26 | Visão final após D2 e D3 |

Verificações com `assert` confirmam que a visão final só tem voos realizados de linha nacional, com atraso dentro da faixa de D2, sem ausências nas colunas usadas, e que todas as suas linhas existem na base original. Não há exportação: os dados preparados são obtidos executando o notebook.

---

## 6. Respostas e conclusão

| Hipótese | Resposta | Evidência | Limitação |
|---|---|---|---|
| **H1** – a taxa de atraso difere entre companhias e aeroportos | **Sim, com ressalvas.** De 12,9% (GLO) a 42,8% (TAP); entre as três maiores, de 12,9% a 17,8%. Entre aeroportos, de 9,9% (SBRJ) a 24,3% (SBGR) | Figuras 3 e 4; tabelas de D1 e D3 | Sem teste estatístico; companhia e aeroporto se confundem com o tipo de rota |
| **H2** – o atraso cresce ao longo do dia e é maior na alta temporada | **Em parte.** Cresce ao longo do dia (8,3% às 5h, cerca de 21% no fim da tarde e à noite). Entre os meses, só dezembro se destaca (28,0%); janeiro (16,7%) e julho (16,3%) ficam perto da taxa anual, mas quando se trata de cancelamentos, as taxas de dezembro (3,98%), janeiro(3,68%) e fevereiro (3,59%) se destacam, apesar de julho (2,71%) continuar sem se destacar, próximo da média do ano (2,82%) | Figuras 1, 5 e 6; faixas horárias em D3 | Um único ano; sem identificação da aeronave para confirmar o efeito cascata |

**Síntese:** em 2025, 17% dos voos regulares partiram com mais de 15 minutos de atraso, com diferenças claras entre companhias, aeroportos e horários. Guarulhos e o período da tarde e da noite concentram as maiores taxas, e dezembro foi o pior mês do ano em atrasos e cancelamentos. A preparação mostrou uma base completa, mas com ausência escrita como texto, formatos de hora irregulares e erros de data, tratados nas decisões D1 a D3.

**Perguntas em aberto:** o pico de dezembro se repete em outros anos? A taxa mais alta de Guarulhos continua quando se olham só os voos domésticos?

**Próximos passos:**
- incluir 2023 e 2024 para comparar a sazonalidade;
- cruzar companhia e aeroporto na visão doméstica;
- juntar dados de clima (INMET) para investigar causas;
- se houver interesse preditivo, usar `atrasado_15` como alvo de uma classificação, com divisão temporal entre treino e teste.

---

## 7. Referências e uso de IA

**Referências**
- ANAC. *Voo Regular Ativo (VRA)*. Portal de Dados Abertos da ANAC, arquivos de 2025 (atualizados em 28/11/2026). https://sistemas.anac.gov.br/dadosabertos/Voos%20e%20opera%C3%A7%C3%B5es%20a%C3%A9reas/Voo%20Regular%20Ativo%20(VRA)/
- Brasil. Decreto nº 8.777, de 11 de maio de 2016. Institui a Política de Dados Abertos do Poder Executivo federal.
- Documentação das bibliotecas pandas, NumPy, Matplotlib e seaborn.

**Declaração de uso de IA:** usei uma ferramenta de IA generativa (Claude, da Anthropic) como apoio para escrever o código de carregamento, verificação e gráficos, e para rascunhar descrições de tratamentos de dados. Revisei o código, interpretei os visuais gerados, escrevi as interpretações e conclusões com base nos resultados obtidos e me responsabilizo por todo o conteúdo.

---

## 8. Checklist de entrega

| Item | Onde está no notebook | Não aplicabilidade |
|---|---|---|
| 1. Problema, unidade, perguntas e objetivo | Seções 1.1 e 1.2 | — |
| 2. Fonte, período, recortes e dicionário | Seções 2.1 e 2.2; recortes em 5.2 a 5.4 | — |
| 3. Dimensões, tipos e estatísticas | Seções 4.1 e 4.2 | — |
| 4. Ausências, duplicidades, inconsistências e extremos | Seção 4.1 | — |
| 5. Distribuições, relações e classes | Seção 4.3, Figuras 1 a 7 | Sem alvo de classificação; distribuição de classes não se aplica |
| 6. Interpretações das figuras | Seção 4.3, após cada figura | — |
| 7. D1–D3 e comparação de alternativas | Seções 5.2 a 5.4 | — |
| 8. Transformações ou manutenção e verificações | Seções 5.2 a 5.5 | — |
| 9. Prevenção de vazamento | Seção 5.1 | Análise descritiva, sem modelo: treino/teste não se aplica |
| 10. Conclusão, limites e próximos passos | Seção 6 | — |
| 11. Referências e declaração de IA | Seção 6 | — |
| 12. Finalização, execução, dados e link do Colab | Capa, seções 2.1 e 3 | — |
