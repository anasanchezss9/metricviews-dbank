# Camada de métricas · dbank

> As metric views certificadas em produção: uma definição por métrica, com dono, versão, contexto de negócio, diretrizes para o agente e números conferidos na fonte. É daqui que o Genie e os dashboards leem.

**7 métricas certificadas** · 6 centrais · 16 regras de governança ativas · última certificação em 2026-11-11

Este repositório é escrito pelo **MetricViews Ops**: cada etapa da esteira vira um commit, com o nome de quem criou e de quem aprovou. Ninguém edita os arquivos à mão. A analista cria a metric view no dev e clica em *Enviar para produção*; o tech lead aprova no app (https://metricviews-ops-dbank-7474654658947096.aws.databricksapps.com).

## Como uma métrica chega aqui

| Etapa | Arquivo em `metricas/<nome>/` | O que fica registrado |
|---|---|---|
| Envio | `esteira/envio.json` | quem enviou, de qual dev, em qual tentativa |
| Gate de governança | `esteira/gate.json` | o resultado de cada regra, com a evidência e os valores conferidos na fonte |
| Duplicidade | `esteira/duplicidade.json` | o veredito do detector e a métrica certificada parecida, se houver |
| Correção com o Genie Code | `esteira/correcao.json` | a proposta, o que mudou em cada regra e se a analista aplicou |
| Aprovação do tech lead | `esteira/aprovacao.json` | quem aprovou, quando e o comentário |
| Certificação em produção | `esteira/certificacao.json` | a versão, as tags de produção e a linhagem até a coluna e o conceito |

A definição aprovada fica em `metricas/<nome>/metric_view.yaml`. A tag `<nome>/prd-v<versão>` marca o commit exato publicado em produção, em `field_toolbox_catalog.dbank_credito_prd`; produção recebe o YAML desse commit e a tag `system.certification_status`.

## Métricas certificadas

| Métrica | O que mede | Dona ou dono | Área | Versão | Tag de produção |
|---|---|---|---|---|---|
| [`mv_credito_impacto_acao`](#mv_credito_impacto_acao) · central | Impacto de uma ação de crédito no volume contratado e na inadimplência: expostos contra a base de comparação, antes e depois do início da ação (diferença das diferenças). | Marina Costa | Estratégia de Crédito | v1 | [`mv_credito_impacto_acao/prd-v1`](https://github.com/anasanchezss9/metricviews-dbank/tree/mv_credito_impacto_acao/prd-v1) |
| [`mv_credito_receita_bruta`](#mv_credito_receita_bruta) · central | Volume contratado de crédito pessoa física por mês da contratação, produto, segmento e estado. Métrica central do banco. | Paulo Siqueira | Estratégia de Crédito | v1 | [`mv_credito_receita_bruta/prd-v1`](https://github.com/anasanchezss9/metricviews-dbank/tree/mv_credito_receita_bruta/prd-v1) |
| [`mv_credito_inadimplencia`](#mv_credito_inadimplencia) · central | Inadimplência da carteira de crédito pessoa física: carteira, saldo em aberto e saldo vencido há mais de 30 dias, por mês de vencimento, segmento, estado e produto. Fonte oficial para o comitê de risco. | Marina Costa | Estratégia de Crédito | v3 | [`mv_credito_inadimplencia/prd-v3`](https://github.com/anasanchezss9/metricviews-dbank/tree/mv_credito_inadimplencia/prd-v3) |
| [`mv_credito_perda`](#mv_credito_perda) · central | Inadimplência por safra da contratação e perda (parcelas vencidas há mais de 180 dias), por plano, produto e segmento. | Helena Prado | Riscos | v1 | [`mv_credito_perda/prd-v1`](https://github.com/anasanchezss9/metricviews-dbank/tree/mv_credito_perda/prd-v1) |
| [`mv_credito_participacao_plano`](#mv_credito_participacao_plano) · central | Participação dos planos de parcelamento no volume contratado, por mês, produto, plano, segmento e grupo da ação de crédito. | Paulo Siqueira | Estratégia de Crédito | v1 | [`mv_credito_participacao_plano/prd-v1`](https://github.com/anasanchezss9/metricviews-dbank/tree/mv_credito_participacao_plano/prd-v1) |
| [`mv_credito_pdd`](#mv_credito_pdd) · central | Provisão para devedores duvidosos (PDD) da carteira de crédito pessoa física: saldo em aberto por faixa de atraso e o valor provisionado, por mês de vencimento, segmento e estado. Métrica central do banco. | Helena Prado | Riscos | v1 | [`mv_credito_pdd/prd-v1`](https://github.com/anasanchezss9/metricviews-dbank/tree/mv_credito_pdd/prd-v1) |
| [`mv_credito_limite`](#mv_credito_limite) | Limite do cartão de crédito concedido e utilizado pelos clientes por mês, segmento e estado. | Rodrigo Alves | Processos de Crédito | v2 | [`mv_credito_limite/prd-v2`](https://github.com/anasanchezss9/metricviews-dbank/tree/mv_credito_limite/prd-v2) |

## Ficha de cada métrica

### mv_credito_impacto_acao

[Definição](metricas/mv_credito_impacto_acao/metric_view.yaml) · [registro da esteira](metricas/mv_credito_impacto_acao/esteira/) · `field_toolbox_catalog.dbank_credito_prd.mv_credito_impacto_acao` · v1 · Marina Costa (Estratégia de Crédito) · aprovada por Rafael Moura em 2026-11-11

Impacto de uma ação de crédito no volume contratado e na inadimplência: expostos contra a base de comparação, antes e depois do início da ação (diferença das diferenças).

**Contexto.** Métrica de impacto do escopo da PoC: responde o que mudou por causa da ação de crédito, com uma só definição certificada.

**Diretrizes para o agente.** Para o efeito de uma ação, use as medidas de impacto sem filtrar grupo nem período, porque elas já comparam expostos e base antes e depois; para ver os quatro números, abra por grupo e período com volume por cliente e inadimplência da 1ª parcela. Valores positivos de impacto na inadimplência são piora.

| Medida | O que mede | Granularidade |
|---|---|---|
| `volume_por_cliente` · Volume por cliente | Volume contratado dividido pelos clientes que contrataram (cada contratação conta uma vez, pela primeira parcela) | Por cliente no período, contando cada contratação uma vez. |
| `inadimplencia_30_primeira_parcela` · Inadimplência 30+ da 1ª parcela | Saldo da primeira parcela em atraso há mais de 30 dias sobre o valor das primeiras parcelas maturadas: compara safras com a mesma maturação | Pela primeira parcela de cada contratação, maturada há mais de 30 dias. |
| `impacto_volume_por_cliente` · Impacto no volume por cliente | Diferença das diferenças: (expostos depois - expostos antes) - (comparação depois - comparação antes) do volume por cliente | Por ação de crédito (a comparação já combina grupos e períodos). |
| `impacto_inadimplencia_30` · Impacto na inadimplência 30+ | Diferença das diferenças da inadimplência 30+ da primeira parcela, em pontos percentuais | Por ação de crédito (a comparação já combina grupos e períodos). |

Dimensões: `acao_credito`, `grupo`, `periodo`, `produto`, `plano`, `segmento_na_contratacao`, `segmento`.

Fonte: `field_toolbox_catalog.dbank_credito_refined.fato_parcela`, `field_toolbox_catalog.dbank_credito_refined.dim_acao_credito`, `field_toolbox_catalog.dbank_credito_refined.fato_contratacao`, `field_toolbox_catalog.dbank_credito_refined.dim_cliente`.

### mv_credito_receita_bruta

[Definição](metricas/mv_credito_receita_bruta/metric_view.yaml) · [registro da esteira](metricas/mv_credito_receita_bruta/esteira/) · `field_toolbox_catalog.dbank_credito_prd.mv_credito_receita_bruta` · v1 · Paulo Siqueira (Estratégia de Crédito) · aprovada por Rafael Moura em 2026-11-11

Volume contratado de crédito pessoa física por mês da contratação, produto, segmento e estado. Métrica central do banco.

**Contexto.** Volume contratado de crédito pessoa física, antes de pagamentos e inadimplência; é a métrica de entrada da cadeia de impacto.

**Diretrizes para o agente.** Use para volume por mês, produto, segmento ou estado; a participação por plano de parcelamento está em mv_credito_participacao_plano.

| Medida | O que mede | Granularidade |
|---|---|---|
| `volume_contratado` · Volume contratado | Soma do valor contratado no período, antes de pagamentos e inadimplência | Por contratação. |
| `contratacoes` · Contratações | Quantidade de contratações no período | Por contratação. |
| `ticket_medio` · Ticket médio | Valor médio por contratação no período | Por contratação. |

Dimensões: `mes_contratacao`, `produto`, `segmento`, `uf`.

Fonte: `field_toolbox_catalog.dbank_credito_refined.fato_contratacao`, `field_toolbox_catalog.dbank_credito_refined.dim_cliente`.

### mv_credito_inadimplencia

[Definição](metricas/mv_credito_inadimplencia/metric_view.yaml) · [registro da esteira](metricas/mv_credito_inadimplencia/esteira/) · `field_toolbox_catalog.dbank_credito_prd.mv_credito_inadimplencia` · v3 · Marina Costa (Estratégia de Crédito) · aprovada por Rafael Moura em 2026-11-11

Inadimplência da carteira de crédito pessoa física: carteira, saldo em aberto e saldo vencido há mais de 30 dias, por mês de vencimento, segmento, estado e produto. Fonte oficial para o comitê de risco.

**Contexto.** Indicador oficial do comitê de risco; mede o saldo em atraso há mais de 30 dias sobre a carteira do mês de vencimento.

**Diretrizes para o agente.** Use para perguntas de inadimplência por mês de vencimento, segmento, estado ou produto; para safra de contratação ou efeito de uma ação de crédito, use mv_credito_perda e mv_credito_impacto_acao.

| Medida | O que mede | Granularidade |
|---|---|---|
| `carteira_total` · Carteira total | Soma do valor das parcelas com vencimento no período | Por parcela, agregada no mês de vencimento. |
| `saldo_vencido_30` · Saldo vencido 30+ | Saldo em aberto das parcelas com mais de 30 dias de atraso | Por parcela, agregada no mês de vencimento. |
| `inadimplencia_30` · Inadimplência 30+ | Saldo vencido há mais de 30 dias dividido pela carteira total do período. Indicador oficial de inadimplência | Por parcela, agregada no mês de vencimento. |
| `clientes_inadimplentes_30` · Clientes inadimplentes 30+ | Clientes com pelo menos uma parcela em aberto há mais de 30 dias | Por parcela, agregada no mês de vencimento. |

Dimensões: `mes_vencimento`, `segmento`, `uf`, `produto`.

Fonte: `field_toolbox_catalog.dbank_credito_refined.fato_parcela`, `field_toolbox_catalog.dbank_credito_refined.dim_cliente`, `field_toolbox_catalog.dbank_credito_refined.fato_contratacao`.

### mv_credito_perda

[Definição](metricas/mv_credito_perda/metric_view.yaml) · [registro da esteira](metricas/mv_credito_perda/esteira/) · `field_toolbox_catalog.dbank_credito_prd.mv_credito_perda` · v1 · Helena Prado (Riscos) · aprovada por Rafael Moura em 2026-11-11

Inadimplência por safra da contratação e perda (parcelas vencidas há mais de 180 dias), por plano, produto e segmento.

**Contexto.** Métrica de saída da ação de crédito: o desfecho da parcela, inadimplência e perda, lido por safra.

**Diretrizes para o agente.** Use para inadimplência por safra e perda; safras recentes ainda não maturaram, então compare safras com o mesmo tempo de vencimento ou use mv_credito_impacto_acao.

| Medida | O que mede | Granularidade |
|---|---|---|
| `valor_vencido` · Valor com vencimento até a data de referência | Valor das parcelas com vencimento até a data de referência (27/11/2026) | Por parcela. |
| `inadimplencia_30_safra` · Inadimplência 30+ da safra | Saldo em atraso há mais de 30 dias sobre o valor já vencido da safra | Por parcela, agregada na safra da contratação. |
| `perda` · Perda (180+ dias) | Saldo das parcelas vencidas há mais de 180 dias | Por parcela. |
| `indice_perda` · Índice de perda (180+ dias) | Perda sobre o valor das parcelas vencidas há mais de 180 dias | Por parcela, agregada na safra da contratação. |

Dimensões: `safra_contratacao`, `plano`, `produto`, `segmento`.

Fonte: `field_toolbox_catalog.dbank_credito_refined.fato_parcela`, `field_toolbox_catalog.dbank_credito_refined.fato_contratacao`, `field_toolbox_catalog.dbank_credito_refined.dim_cliente`.

### mv_credito_participacao_plano

[Definição](metricas/mv_credito_participacao_plano/metric_view.yaml) · [registro da esteira](metricas/mv_credito_participacao_plano/esteira/) · `field_toolbox_catalog.dbank_credito_prd.mv_credito_participacao_plano` · v1 · Paulo Siqueira (Estratégia de Crédito) · aprovada por Rafael Moura em 2026-11-11

Participação dos planos de parcelamento no volume contratado, por mês, produto, plano, segmento e grupo da ação de crédito.

**Contexto.** Métrica de entrada da ação de crédito: mostra se a expansão do parcelamento mudou o mix de planos e o volume.

**Diretrizes para o agente.** Use para participação por plano e volume por mês; para comparar expostos e base de comparação antes e depois da ação, use mv_credito_impacto_acao.

| Medida | O que mede | Granularidade |
|---|---|---|
| `volume_contratado` · Volume contratado | Soma do valor contratado | Por contratação. |
| `volume_6x_ou_mais` · Volume em 6x ou mais | Volume contratado em 6 vezes ou mais | Por contratação. |
| `participacao_6x_ou_mais` · Participação de 6x ou mais | Volume em 6x ou mais dividido pelo volume contratado | Por contratação. |
| `contratacoes` · Contratações | Quantidade de contratações | Por contratação. |

Dimensões: `mes_contratacao`, `produto`, `plano`, `segmento_na_contratacao`, `grupo_acao`.

Fonte: `field_toolbox_catalog.dbank_credito_refined.fato_contratacao`.

### mv_credito_pdd

[Definição](metricas/mv_credito_pdd/metric_view.yaml) · [registro da esteira](metricas/mv_credito_pdd/esteira/) · `field_toolbox_catalog.dbank_credito_prd.mv_credito_pdd` · v1 · Helena Prado (Riscos) · aprovada por Rafael Moura em 2026-11-11

Provisão para devedores duvidosos (PDD) da carteira de crédito pessoa física: saldo em aberto por faixa de atraso e o valor provisionado, por mês de vencimento, segmento e estado. Métrica central do banco.

**Contexto.** Provisão para devedores duvidosos pela faixa de atraso, usada por Riscos e pela contabilidade.

**Diretrizes para o agente.** Use para PDD e cobertura; não some PDD de meses diferentes como se fosse saldo.

| Medida | O que mede | Granularidade |
|---|---|---|
| `saldo_em_aberto` · Saldo em aberto | Valor ainda não pago das parcelas, vencidas ou a vencer | Por parcela, com o percentual da faixa de atraso. |
| `pdd` · PDD | Provisão para devedores duvidosos: saldo em aberto vezes o percentual de provisão da faixa de atraso | Por parcela, com o percentual da faixa de atraso. |
| `cobertura_pdd` · Cobertura da PDD | PDD dividida pelo saldo em aberto: quanto da carteira em aberto está provisionado | Por parcela, com o percentual da faixa de atraso. |

Dimensões: `mes_vencimento`, `faixa_atraso`, `segmento`, `uf`.

Fonte: `field_toolbox_catalog.dbank_credito_refined.fato_parcela`, `field_toolbox_catalog.dbank_credito_refined.dim_cliente`, `field_toolbox_catalog.dbank_credito_refined.dim_faixa_atraso`.

### mv_credito_limite

[Definição](metricas/mv_credito_limite/metric_view.yaml) · [registro da esteira](metricas/mv_credito_limite/esteira/) · `field_toolbox_catalog.dbank_credito_prd.mv_credito_limite` · v2 · Rodrigo Alves (Processos de Crédito) · aprovada por Rafael Moura em 2026-11-11

Limite do cartão de crédito concedido e utilizado pelos clientes por mês, segmento e estado.

**Contexto.** Limite do cartão concedido e usado pelos clientes.

**Diretrizes para o agente.** Use para utilização do limite do cartão; empréstimo e consignado não usam o limite.

| Medida | O que mede | Granularidade |
|---|---|---|
| `limite_concedido` · Limite concedido | Soma do limite do cartão concedido | Por cliente e mês. |
| `limite_utilizado` · Limite utilizado | Soma do limite do cartão usado no mês | Por cliente e mês. |
| `utilizacao_limite` · Utilização do limite | Limite utilizado dividido pelo limite concedido | Por cliente e mês. |

Dimensões: `mes_referencia`, `segmento`, `uf`.

Fonte: `field_toolbox_catalog.dbank_credito_refined.fato_limite_mensal`, `field_toolbox_catalog.dbank_credito_refined.dim_cliente`.

## Regras de governança

Toda métrica passa nestas regras em homologação antes de chegar ao tech lead. As quatro marcadas são os critérios inegociáveis: sem elas, a métrica não sobe. A versão de cada regra fica em `governanca/regras.yaml`.

| Regra | Tipo | O que confere |
|---|---|---|
| **Granularidade explícita em cada medida** · inegociável | fixa | A descrição de cada medida diz a granularidade ('Granularidade: ...'). |
| **Contexto de negócio documentado** · inegociável | fixa | A descrição da metric view tem a seção 'Contexto:' com a área e a decisão que a métrica apoia. |
| **Agregações validadas contra a fonte** · inegociável | fixa | Cada medida dá o mesmo número recalculado direto nas tabelas, e as chaves dos joins são únicas. |
| **Diretrizes para o agente (LLM)** · inegociável | fixa | A descrição da metric view tem a seção 'Diretrizes para o agente:', dizendo como o agente deve ler e usar a métrica. |
| Nome no padrão mv_credito_&lt;assunto&gt; | fixa | O nome da metric view segue o padrão do domínio. |
| Descrição da metric view | fixa | A metric view explica o que mede e para quem. |
| Medidas e dimensões descritas | fixa | Toda medida e dimensão tem descrição. |
| Sinônimos para o Genie | fixa | Toda medida e dimensão tem sinônimos com os termos do negócio. |
| Percentuais com formato de porcentagem | fixa | Medidas que são uma divisão usam o formato de porcentagem. |
| Sem dado pessoal exposto (LGPD) | fixa | Nenhuma dimensão ou medida usa coluna com a tag classificacao = pii. |
| Fonte na camada refined certificada | fixa | Todas as tabelas vêm da refined e têm a tag certified. |
| Joins pelas chaves estrangeiras declaradas | fixa | Os joins usam as FKs declaradas no Unity Catalog. |
| Todas as medidas executam em homologação | fixa | Cada medida roda em homologação dentro do tempo máximo (segundos). |
| Valores plausíveis | fixa | Percentuais entre 0 e 100% e valores não negativos. |
| Métricas de inadimplência e PDD abrem por segmento do cliente | em texto, conferida com IA | Se a metric view mede inadimplência, atraso ou PDD (provisão para devedores duvidosos), ela precisa ter uma dimensão com o segmento do cliente. Para outros temas, a regra não se aplica e passa. |
| Inadimplência e atraso informam o corte de dias | em texto, conferida com IA | Toda medida de inadimplência ou de atraso diz no nome de exibição qual é o corte de dias de atraso, por exemplo 30+, 60+ ou 90+. Medidas que não falam de atraso passam. |

## Como consumir

No SQL, com `MEASURE()` (quem consome tem `SELECT` pelo grupo `account users`):

```sql
SELECT acao_credito, MEASURE(volume_por_cliente) AS volume_por_cliente
FROM field_toolbox_catalog.dbank_credito_prd.mv_credito_impacto_acao
GROUP BY ALL
ORDER BY 1;
```

No Genie: um Genie Agent com as métricas deste schema responde a partir da definição certificada, usando o contexto e as diretrizes da descrição. Nos dashboards de AI/BI, use a metric view como dataset.

## Estrutura

```text
README.md                          este índice (gerado pela esteira)
governanca/regras.yaml             as regras de governança e a versão de cada uma
metricas/<nome>/metric_view.yaml   a definição aprovada (YAML 1.1 das metric views)
metricas/<nome>/esteira/*.json     o registro de cada etapa da esteira
```

