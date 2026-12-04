# Reposição de estoque com Q-learning

Projeto do Grupo 7 para o Desafio 2 da unidade de Aprendizado por Reforço da pós-graduação em Inteligência Artificial Aplicada.

O agente observa o estoque de um produto e decide quantas unidades repor antes da demanda do dia. O notebook compara a política aprendida com três estratégias de reposição e mede quanto cada uma vende, quanto deixa de atender e qual recompensa acumula.

## Como funciona

1. O notebook usa o dataset Online Retail. O produto **WHITE HANGING HEART T-LIGHT HOLDER (85123A)** foi escolhido por ter 2.265 linhas de venda válidas. A demanda observada é estimada pela soma das unidades vendidas por dia. [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online%2Bretail)
2. O histórico é dividido em 244 dias de treino e 61 dias de avaliação, em ordem cronológica. O percentil 95 do treino é usado para limitar os picos de demanda a 334 unidades.
3. O ambiente do Gymnasium representa o estoque em unidades inteiras, com capacidade de 342 unidades e reposição em lotes de 18. O pedido chega antes da demanda do dia. A recompensa desconta da receita de vendas quatro custos simulados. São £1,80 por unidade reposta, £12 por pedido, £0,06 por unidade que sobra ao fim do dia e £1,00 por unidade de demanda não atendida.
4. O Q-learning treina por 12.000 episódios de 30 dias com uma política de exploração epsilon-greedy. Na avaliação, as quatro políticas usam o mesmo estoque inicial e as mesmas sequências de demanda, amostradas dos dias reservados para avaliação.

## Como executar no Colab

1. Baixe o [notebook do projeto](Desafio_2_Q_Learning_para_Estoque.ipynb), importe-o no Google Colab e use um ambiente com CPU.
2. Execute as células em ordem. A primeira instala as dependências ausentes e baixa o dataset da UCI se a planilha ainda não estiver na sessão.
3. Consulte os gráficos de demanda e treinamento, a tabela de comparação e a análise final.

## Resultados

A execução salva avaliou cada política em 500 episódios de 30 dias. As métricas abaixo são médias por episódio.

| Política | Recompensa média | Faltas médias (un.) | Vendas médias (un.) |
| --- | ---: | ---: | ---: |
| Aleatória | £2.142,45 | 353,38 | 2.795,21 |
| Fixa | £1.395,33 | 909,77 | 2.238,82 |
| Demanda média | £776,95 | 1.171,98 | 1.976,61 |
| **Q-learning** | **£2.251,97** | **352,97** | **2.795,62** |

O Q-learning teve a maior recompensa média, com £109,52 a mais por episódio que a política aleatória. As duas políticas tiveram volumes de vendas e faltas próximos.

Os resultados refletem uma simulação com reposição imediata e custos estimados. As vendas registradas servem como aproximação da demanda, e os sorteios diários desconsideram a sazonalidade e a sequência real dos dias.

## Tecnologias

Python, Gymnasium, NumPy, pandas, Matplotlib, Requests, openpyxl e Pillow.

## Equipe

Ana Carolina Dutra Ramos, Camila Gois de Jesus e Guilherme Magalhães Júnior.  
**Professor** — Matheus Vanzan.
