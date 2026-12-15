# Desafio 03 · O Mistério do Festival Ilha do Som

**Equipe Doomsday**

Os bares e a praça de alimentação do festival tiveram cerca de **25% de prejuízo**. Para achar a causa raiz, cruzamos os relatos do público, coletados pela Automação, com as vendas da produtora. O resultado é um plano de ação para a diretoria.

## Squad

| Integrante | Trilha |
|---|---|
| Paulo Henrique Pacheco Costa | Automação e AI |
| Natália Barbosa Pinto | Ciência de Dados |
| Ávila da Conceição Araújo | Ciência de Dados |
| Gleydson Davi Santana Tavares | Ciência de Dados |
| Temilson Fernandes dos Santos | Ciência de Dados |
| Anita Rita da Silva Campos | Ciência de Dados |

## Ferramenta usada

**Google Sheets** (planilha do squad, em [`analise/planilha_squad.xlsx`](analise/planilha_squad.xlsx)) e **Python** (pandas, matplotlib, seaborn), em [`analise/analise.ipynb`](analise/analise.ipynb). Fizemos a análise nas duas ferramentas e os resultados bateram.

## Planilha do squad

🔗 [Planilha do squad no Google Sheets](https://docs.google.com/spreadsheets/d/1ZPmI0VOKa8mAakVaHGmdDcyHFGdiFhaKhk_Q9QuP8sc/edit?usp=sharing)

## Estrutura do repositório

```
dados/
  vendas_original.csv   base de vendas como veio da produtora
  relatos.csv           aba Relatos exportada depois que a automação rodou
  vendas_tratada.csv    base de vendas depois da limpeza
  resumo.csv            os 5 campos da aba Resumo
analise/
  planilha_squad.xlsx   planilha completa (Vendas, Relatos, Cruzamento, mapas, Resumo)
  analise.ipynb         notebook executado, nas etapas do Passo 3
imagens/
  mapa_vendas.png  mapa_relatos.png  grafico_noite.png  correlacao.png  email_diretor.jpg
requirements.txt
```

## Como fizemos

1. **Tratamento das vendas:** removemos 6 linhas repetidas (de 134 para 128). Padronizamos os nomes dos setores (`bar central`, `Bar Principal`, `Praca de Alimentacao`) e das faixas (`20:00-22:00` virou `20h - 22h`). Convertemos o valor em texto (`"R$ 1.239,64"`) para número e unificamos `estoque_zerado` em Sim e Não. Os números de conferência bateram: 128 linhas, 4 setores, 4 faixas, R$ 225.993,47 e 339 transações recusadas.
2. **Preparação dos relatos:** convertemos `data_hora` (`14/11/2026 às 19:40`) em data e hora e criamos a coluna `faixa_horaria`. Depois separamos os relatos de problema (Fila, Estoque e Pagamento) dos 4 pontos de venda. Antes de os relatos reais chegarem, testamos toda a análise com 18 relatos inventados (`dados/relatos_teste.csv`). Os relatos reais conferem: 49 no total, sendo 39 de problema, todos nos 4 pontos de venda.
3. **Cruzamento:** resumimos as duas bases por setor e faixa horária com `groupby` e juntamos os resumos com `merge(how='left')`. O resultado tem 16 linhas, e Bar Central 16h - 18h soma R$ 5.665,44.
4. **Mapas de calor e variação:** fizemos um mapa de vendas e um de relatos, com setor nas linhas e faixa nas colunas. Também calculamos a variação das vendas em relação à faixa anterior do mesmo setor (`groupby().shift(1)`).
5. **Ponto crítico:** seguimos o roteiro "Do mapa ao ponto crítico": é o quadro com mais relatos de problema em que as vendas caíram. Depois conferimos o achado com `transacoes_recusadas`, `estoque_zerado` e `caixas_abertos`.

## Mapas de calor

![Mapa de vendas](imagens/mapa_vendas.png)

![Mapa de relatos](imagens/mapa_relatos.png)

## Respostas às 3 perguntas

1. **Em qual horário e setor houve mais reclamação?** Na **Praça de Alimentação, das 20h às 22h**, com **10 relatos de problema**. Somando os 4 pontos de venda, a faixa **20h - 22h** concentra **22 dos 39** relatos de problema. Por local, o que mais recebeu reclamação foi o **Bar Central**, com 12.
2. **Qual foi o principal motivo das reclamações em cada local?**

   | Local | Fila | Estoque | Pagamento | Principal motivo |
   |---|---|---|---|---|
   | Bar Central | **5** | 4 | 3 | Fila |
   | Bar Lagoa | **3** | 1 | **3** | empate: Fila e Pagamento |
   | Bar Palco Principal | 3 | 2 | **4** | Pagamento |
   | Praça de Alimentação | 3 | **5** | 3 | Estoque |

3. **Que problema mais fez o festival perder dinheiro?** A **falta de estoque na Praça de Alimentação, entre 20h e 22h**. Ali se juntam o maior número de reclamações do festival (10, sendo 4 de Estoque) e uma **queda de 18,5% nas vendas**: de R$ 33.803,26 na faixa 18h - 20h para R$ 27.538,66. É o setor que mais vende, então essa queda é a mais cara de todas, cerca de R$ 6,3 mil a menos. As vendas contam a mesma história dos relatos:
   - o estoque ficou **zerado nos 8 blocos de 30 minutos** dessa faixa, nos dois dias, enquanto na faixa anterior ficou zerado em nenhum;
   - foram **58 transações recusadas**, o maior número de todo o festival. Às **21h dos dois dias**, as vendas despencaram para R$ 788,56 e R$ 1.275,86, com 26 e 25 recusas, no mesmo horário dos relatos de "sistema fora do ar";
   - a média de caixas abertos caiu de 6 para 4,5 (dia 14) e 5,5 (dia 15).

   A reclamação mais frequente no festival inteiro foi **Fila** (14), mas não foi a que mais custou dinheiro.

## Resumo (igual à aba Resumo)

| ponto_critico | principal_motivo | qtd_relatos_ponto_critico | variacao_vendas |
|---|---|---|---|
| Praça de Alimentação, 20h - 22h | Estoque | 10 | -18,53% |

## Recomendações para a diretoria

1. **Estoque:** reforçar o estoque da Praça de Alimentação para a faixa das 20h às 22h, com reposição antes das 20h e estoque de segurança dos pratos mais procurados (camarão, arroz de cuxá, peixe frito). Nessa faixa o estoque ficou zerado nos 8 blocos de 30 minutos e as vendas caíram 18,5% (cerca de R$ 6,3 mil a menos), com 10 reclamações.
2. **Pagamento:** criar uma contingência de pagamento na Praça de Alimentação a partir das 20h, com internet redundante, maquininhas reserva e um técnico de plantão. Às 21h dos dois dias o sistema caiu: foram 26 e 25 transações recusadas em 30 minutos, e as vendas despencaram para R$ 789 e R$ 1.276. Ao todo, a faixa somou 58 recusas, o maior número do festival.
3. **Fila:** manter os 6 caixas abertos na Praça de Alimentação durante o pico e separar o pedido da retirada. Entre 20h e 22h, a média caiu para 4,5 a 5,5 caixas. Fila é a reclamação mais frequente do festival, com 14 relatos, e é o principal motivo no Bar Central (5 relatos).

## Integração com a Automação

O Paulo (trilha de Automação) montou o envio no Make: o cenário lê a aba **Resumo** (A1:E2) da planilha do squad e manda o resultado por e-mail para o "Diretor do Festival".

<img src="imagens/email_diretor.jpg" alt="E-mail enviado ao Diretor do Festival" width="360">

## Bônus

- Média de estrelas por local e horário (notebook, seção 8)
- Concentração de reclamações por autor (notebook, seção 8)
- Gráfico da noite com as vendas a cada 30 minutos:

![Gráfico da noite](imagens/grafico_noite.png)

- Correlação entre reclamações e variação das vendas:

![Correlação](imagens/correlacao.png)
