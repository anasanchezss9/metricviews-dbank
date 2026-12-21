# Camada de métricas · dbank

Monorepo das metric views do ciclo de crédito, mantido pelo MetricViews Ops. Cada métrica tem uma pasta em `metricas/<nome>/` com o `metric_view.yaml` e os arquivos da esteira (`esteira/*.json`); as regras de governança ficam em `governanca/regras.yaml`. A tag `<nome>/prd-v<versão>` marca o commit publicado em produção.

| Métrica | Central | Dona ou dono | Área | Versão | Aprovada por | Publicada em |
|---|---|---|---|---|---|---|
| [`mv_credito_impacto_acao`](metricas/mv_credito_impacto_acao/metric_view.yaml) | sim | Marina Costa | Estratégia de Crédito | v1 | Rafael Moura | 2026-11-08 15:42:18 |
| [`mv_credito_inadimplencia`](metricas/mv_credito_inadimplencia/metric_view.yaml) | sim | Marina Costa | Estratégia de Crédito | v3 | Rafael Moura | 2026-11-08 15:42:18 |
| [`mv_credito_perda`](metricas/mv_credito_perda/metric_view.yaml) | sim | Helena Prado | Riscos | v1 | Rafael Moura | 2026-11-08 15:42:18 |
| [`mv_credito_participacao_plano`](metricas/mv_credito_participacao_plano/metric_view.yaml) | sim | Paulo Siqueira | Estratégia de Crédito | v1 | Rafael Moura | 2026-11-08 15:42:18 |
| [`mv_credito_pdd`](metricas/mv_credito_pdd/metric_view.yaml) | sim | Helena Prado | Riscos | v1 | Rafael Moura | 2026-11-08 15:42:18 |
| [`mv_credito_receita_bruta`](metricas/mv_credito_receita_bruta/metric_view.yaml) | sim | Paulo Siqueira | Estratégia de Crédito | v1 | Rafael Moura | 2026-11-08 15:42:18 |
| [`mv_credito_parcelas_atraso`](metricas/mv_credito_parcelas_atraso/metric_view.yaml) |  | Ana Sanchez | Estratégia de Crédito | v1 | Rafael Moura | 2026-12-21 09:46:39 |
| [`mv_credito_inadimplencia_parcelamento`](metricas/mv_credito_inadimplencia_parcelamento/metric_view.yaml) |  | Ana Sanchez | Estratégia de Crédito | v1 | Rafael Moura | 2026-12-06 09:26:08 |
| [`mv_credito_limite`](metricas/mv_credito_limite/metric_view.yaml) |  | Rodrigo Alves | Processos de Crédito | v2 | Rafael Moura | 2026-11-08 15:42:18 |
