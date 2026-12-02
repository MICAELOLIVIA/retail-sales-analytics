# Retail Sales Analytics | SQLite

Projeto de portfólio concluído no escopo SQL, baseado em uma empresa fictícia de um curso de análise de dados. Complementa o relatório Excel com validação, investigação diagnóstica e recomendações. As consultas adicionais foram elaboradas com auxílio de IA e executadas em SQLite; a reprodução e revisão pelo estudante são recomendadas.

## Objetivos
Investigar o crescimento de fevereiro, medir qualidade cadastral, analisar clientes, produtos, categorias, estados e estoque.

## Como reproduzir
1. Crie um banco vazio no SQLiteStudio (SQLite 3.25+ para funções de janela).
2. Execute `sql/01_base.sql` integralmente uma única vez. Não execute sobre o banco atual: as tabelas já existentes podem conflitar.
3. Execute os arquivos 02 a 07 em ordem, selecionando uma consulta por vez. Os CSVs em `resultados/` contêm os resultados calculados.
4. Alternativamente abra `varejo.sqlite`, já populado. Não é necessário executar 01 novamente.

## Modelo e qualidade
`vendas_importadas` (200 linhas) → `clientes` (30) por `id_cliente`; → `produtos` (18) por `produto = nome_produto`. Relacionamentos lógicos, não chaves estrangeiras impostas. 170 clientes (85%) e sete produtos (28%) sem cadastro complementar. INNER JOIN: 30 linhas e R$ 241.164,98; LEFT JOIN: 200 linhas e R$ 1.682.579,38. Receita omitida pelo INNER JOIN: R$ 1.441.414,40 (85,67%). Usar a tabela de vendas para KPIs e LEFT JOIN para enriquecimento. Nenhum nulo essencial, duplicado pelos campos testados ou divergência financeira acima da tolerância de um centavo encontrado.

## Indicadores
- Receita: R$ 1.682.579,38; 200 registros; 1.161 unidades; 200 clientes; 25 produtos; 5 categorias; 7 estados.
- Média por registro: R$ 8.412,90; receita por unidade: R$ 1.449,25. Não há ID de pedido para confirmar ticket médio por pedido.
- Período: 12/12/2024 a 10/06/2025. Dezembro e junho são parciais; não inferir sazonalidade.

## Investigação de janeiro a fevereiro de 2025
Receita: R$ 253.222,88 → R$ 315.849,32 (+24,73%); unidades: 196 → 190 (-3,06%); receita/unidade: R$ 1.291,95 → R$ 1.662,36 (+28,67%). Aumento líquido de R$ 62.626,44.

| Categoria | Variação (R$) |
|---|---:|
| Alimentos | +64.933,58 |
| Eletrônicos | +16.802,98 |
| Brinquedos | +15.568,94 |
| Vestuário | -6.207,87 |
| Móveis | -28.471,19 |

Café, Jaqueta, Arroz e Monitor, sem receita registrada em janeiro, somaram R$ 138.337,10 em fevereiro. Maiores quedas: Jogo de Tabuleiro (-21.616,18), Tênis (-21.604,85) e Notebook (-20.304,10). Fone de Ouvido, Bola e Mesa venderam menos unidades e faturaram mais; o preço médio realizado aumentou. Isso não prova reajuste de tabela, promoção ou mudança de demanda.

Decomposição contábil da variação: produtos presentes nos dois meses tiveram efeito volume de -R$ 44.274,15 e efeito preço médio realizado de +R$ 24.714,31; produtos presentes apenas em fevereiro contribuíram +R$ 146.276,75 e apenas em janeiro -R$ 64.090,47. Soma: R$ 62.626,44. Método: volume avaliado ao preço médio de janeiro e preço avaliado ao volume de fevereiro. Entradas/saídas referem-se a vendas observadas, não lançamento/descontinuação.

## Clientes, finanças e estoque
73 VIP (36,5%) representam 70,25% da receita. A classificação coincide com vendas acima de R$ 10 mil nesta amostra, mas não comprova fidelidade. Os 10 maiores clientes concentram 14,5% da receita. Cada cliente aparece uma vez; não é possível medir recompra. Margem informada de 40% em todas as categorias e gastos de cerca de 10%: valores didáticos, não rentabilidade real independente. Estoque: 18 produtos cobertos, todos acima do mínimo; Pão tem maior relação estoque/volume do período (4,84), indicador exploratório, não cobertura em dias. Não há histórico de estoque para atribuir quedas a rupturas.

## Recomendações
- Investigar disponibilidade, preços efetivos e campanhas dos produtos com maiores variações antes de decidir investimentos.
- Revisar estoque de Pão e outros itens de alta relação estoque/volume com dados de giro, validade e prazo de reposição.
- Completar cadastros e coletar ID de pedido, histórico de preços, custos reais e compras recorrentes.
- Usar curva ABC por receita para priorizar monitoramento; A inclui o item que cruza 80%, B o que cruza 95%, C os demais.
- Comparar períodos equivalentes: 1–10 de maio R$ 117.834,83 vs 1–10 de junho R$ 60.757,73; investigar antes de atribuir causa.

## Arquivos e métricas
- `resultados/indicadores.csv`: 1 linhas; campos: registros, unidades, receita, clientes, produtos, categorias, estados, inicio, fim.
- `resultados/nulos.csv`: 0 linhas; campos: id.
- `resultados/duplicados.csv`: 0 linhas; campos: data_venda, id_cliente, produto, quantidade, total_venda, ocorrencias.
- `resultados/divergencias.csv`: 0 linhas; campos: id.
- `resultados/valores_invalidos.csv`: 0 linhas; campos: id.
- `resultados/clientes_ausentes.csv`: 1 linhas; campos: ausentes.
- `resultados/produtos_ausentes.csv`: 7 linhas; campos: produto, categoria.
- `resultados/inner_join.csv`: 1 linhas; campos: registros, receita.
- `resultados/left_join.csv`: 1 linhas; campos: registros, receita.
- `resultados/mensal.csv`: 7 linhas; campos: periodo, registros, unidades, receita, media_registro, receita_unidade, mom_pct, acumulado.
- `resultados/categorias.csv`: 5 linhas; campos: categoria, unidades, receita, receita_unidade.
- `resultados/estados.csv`: 7 linhas; campos: estado, registros, unidades, receita, media_registro.
- `resultados/dias_semana.csv`: 7 linhas; campos: dia_0_domingo, registros, receita.
- `resultados/periodos_equivalentes.csv`: 2 linhas; campos: periodo, registros, receita.
- `resultados/crescimento_produto.csv`: 25 linhas; campos: produto, janeiro, fevereiro, variacao.
- `resultados/crescimento_categoria.csv`: 5 linhas; campos: categoria, janeiro, fevereiro, variacao.
- `resultados/precos_realizados.csv`: 14 linhas; campos: produto, q1, q2, preco_jan, preco_fev, variacao_pct.
- `resultados/menos_volume_mais_receita.csv`: 3 linhas; campos: produto, q1, q2, janeiro, fevereiro, variacao.
- `resultados/decomposicao.csv`: 1 linhas; campos: efeito_volume_comuns, efeito_preco_realizado_comuns, entradas, saidas, variacao_total.
- `resultados/vip.csv`: 2 linhas; campos: vip, clientes, receita, participacao, menor, maior.
- `resultados/top_clientes.csv`: 10 linhas; campos: id_cliente, receita.
- `resultados/concentracao_top10.csv`: 1 linhas; campos: pct.
- `resultados/financeiro.csv`: 5 linhas; campos: categoria, receita, lucro_informado, gastos, margem_informada.
- `resultados/abc.csv`: 25 linhas; campos: produto, receita, pct, acumulado, classe.
- `resultados/ranking_categoria.csv`: 25 linhas; campos: categoria, produto, receita, ranking.
- `resultados/estoque.csv`: 18 linhas; campos: nome_produto, quantidade_estoque, estoque_minimo, unidades_periodo, alerta, estoque_sobre_volume_periodo.
- `resultados/categoria_estado.csv`: 7 linhas; campos: estado, categoria, receita.

## Créditos e publicação
Base didática do curso fornecida pelo estudante; análises complementares desenvolvidas com auxílio de IA. Nomes, e-mails e celulares foram substituídos por valores fictícios/omitidos; IDs originais foram preservados como chaves pseudônimas. A autorização de redistribuição da base não foi confirmada: antes de publicar, verifique a licença do curso; se necessário publique apenas consultas, resultados agregados e documentação, sem a base, banco ou CSVs com IDs. Python e Power BI não integram esta entrega.
