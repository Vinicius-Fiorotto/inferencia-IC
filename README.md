# 📊 Intervalos de Confiança na prática: EDA e decisão com dados no e-commerce (Olist)
 
Projeto desenvolvido na pós-graduação para estudar e demonstrar **Análise Exploratória de Dados (EDA)** e **Intervalos de Confiança (IC)** aplicados a problemas reais de negócio, usando o dataset público de e-commerce da **Olist**.
 
Cada notebook parte de uma **pergunta de negócio** e termina em uma **recomendação**. A incerteza de cada número é medida com IC, e a decisão é tomada pelo **cenário pessimista** (limites dos ICs), não só pela estimativa pontual.
 
---
 
## 🗂️ Conteúdo do repositório
 
| Arquivo | Caso de negócio | Foco estatístico |
|:--|:--|:--|
| [`IC_medias_proporcoes_Olist.ipynb`](IC_medias_proporcoes_Olist.ipynb) | **Promessa de prazo de entrega:** quantos dias dá para cortar do prazo exibido no checkout, por região, sem prejudicar a experiência do cliente? | EDA completa (univariada e bivariada), IC para médias e proporções, simulação de cenários |
| [`frete_gratis.ipynb`](frete_gratis.ipynb) | **Frete grátis acima de R$ 99:** a promoção cabe no orçamento? Em quais regiões? | IC para média, proporção, diferença de médias, Wald × Wilson, tamanho de amostra |
 
---
 
## 🚚 Caso 1: A promessa de prazo de entrega
 
**Problema:** Produto quer encurtar o prazo estimado exibido no checkout (hipótese: prazo menor converte mais). Experiência do Cliente (CX) teme que pedidos atrasados virem avaliações ruins.
 
### O que foi feito
 
1. **EDA univariada** (checklist de 6 passos: tipo, valores únicos, ausentes, distribuição, qualidade e uso na análise), com:
   - conversão de datas e análise de `order_status` (97% dos pedidos são `delivered`);
   - remoção de **188 pedidos com datas inconsistentes** (despacho antes da compra, entrega antes do despacho);
   - criação das variáveis de prazo (`dias_entrega`, `dias_prometidos`, `atrasou`, `nota_ruim`);
   - tratamento de **551 pedidos com mais de uma avaliação**.
2. **EDA bivariada:** estabilidade da operação no tempo, prazo por região, folga da promessa e relação atraso × nota.
3. **IC para médias** (distribuição *t*): entrega real × prazo prometido e folga média por região.
4. **IC para proporções** (Wald × Wilson): taxa de atraso por região e por UF, e taxa de nota ruim por faixa de dias de atraso.
5. **Simulação de cortes na promessa** (de 0% a 30%), com cenário otimista e pessimista, usando uma **meta de CX**: *"a nota ruim não pode subir mais que 1 p.p., mesmo no cenário pessimista"*.
 
A análise de IC usa os **52.612 pedidos entregues de jan a ago/2018**, tratados como uma amostra do *processo* que gera as entregas.
 
### Principais achados
 
- **A promessa é quase o dobro da entrega real:** ~12 dias de entrega média (IC 95%: [12,00 ; 12,16]) contra ~23 dias prometidos ([23,36 ; 23,52]).
- **Armadilha do IC da média:** a média é muito bem estimada (largura de 0,16 dia), mas 95% dos pedidos individuais chegam entre **2 e 37 dias**. O IC da média não é a faixa de entrega de um cliente.
- **A média engana:** cortar de cada pedido a folga média da sua região (10 a 14 dias) faria **44% a 51% dos pedidos atrasarem**. Quem decide é a cauda da distribuição.
- **O ponto de partida varia por região:** Sul e Sudeste atrasam ~7%, Centro-Oeste 8%, Norte 12,4% e Nordeste 14,5%.
- **O atraso custa nota:** **63%** de notas ruins entre pedidos atrasados contra **9,3%** entre os entregues no prazo. A degradação é gradual: ~18% com +1 dia, ~33% com +2 dias, ~49% com +3 dias e ~79% a partir de +6 dias.
- **Corte percentual, não fixo:** 2 dias representam 9,3% da promessa no Sudeste, mas só 5,2% no Norte. Um corte fixo aperta justamente quem tem menos folga absoluta.
- **Wald quebra em amostras pequenas:** em UFs como o Amapá (0 atrasos em 39 pedidos), o IC de Wald dá [0 ; 0], enquanto o Wilson chega a ~9% no limite superior.
 
### Recomendação (meta de CX: ≤ 1 p.p. de aumento de nota ruim, cenário pessimista)
 
| Região | Corte na promessa | Dias a menos (médio) | Aumento de nota ruim, em p.p. (otimista ; pessimista) | Atraso: hoje → após o corte |
|:--|:--:|:--:|:--:|:--:|
| Sudeste | 10% | ~1,7 | 0,71 [0,57 ; 0,86] | 7,0% → 8,7% |
| Sul | 7,5% | ~1,5 | 0,64 [0,39 ; 0,93] | 6,7% → 8,3% |
| Centro-Oeste | 5% | ~0,9 | 0,63 [0,31 ; 0,94] | 8,0% → 9,2% |
| Norte | 2,5% | ~0,4 | 0,11 [−0,16 ; 0,48] | 12,4% → 12,7% |
| Nordeste | 2,5% | ~0,1 | 0,02 [0,00 ; 0,04] | 14,5% → 14,5% |
 
**Leitura:** só Sudeste e Sul têm folga relevante para cortar. No Nordeste e no Norte, que já atrasam mais, a recomendação segura é praticamente não mexer na promessa.
 
### E se a meta de CX fosse outra?
 
O notebook mostra o *trade-off* que a diretoria precisa assumir. Corte recomendado (e dias a menos) por meta:
 
| Região | Meta 0,5 p.p. | Meta 1,0 p.p. | Meta 1,5 p.p. |
|:--|:--:|:--:|:--:|
| Sudeste | 7,5% (~1,1 dia) | 10% (~1,7 dia) | 12,5% (~2,2 dias) |
| Sul | 2,5% (~0,1 dia) | 7,5% (~1,5 dia) | 10% (~2,2 dias) |
| Centro-Oeste | 2,5% (~0,0 dia) | 5% (~0,9 dia) | 7,5% (~1,5 dia) |
| Nordeste | 2,5% (~0,1 dia) | 2,5% (~0,1 dia) | 5% (~1,1 dia) |
| Norte | 2,5% (~0,4 dia) | 2,5% (~0,4 dia) | 2,5% (~0,4 dia) |
 
---
 
## 📦 Caso 2: Frete grátis vale a pena?
 
**Problema:** Marketing quer lançar frete grátis em compras a partir de **R$ 99**. Financeiro aprova um orçamento de até **R$ 15.000 a cada 1.000 pedidos** (R$ 15/pedido em média).
 
### O que foi feito
 
1. **Construção da base** com um pedido por linha (agregação dos itens), filtrando pedidos entregues de jan a ago/2018 (**52.783 pedidos**).
2. **IC para média:** frete médio no Brasil e por região (*t* de Student).
3. **IC para proporção (Wilson):** proporção de pedidos elegíveis (valor ≥ R$ 99).
4. **Custo por 1.000 pedidos:** `1.000 × proporção de elegíveis × frete médio dos elegíveis`, com cenário estimado e **pessimista** (limite superior de ambos os ICs).
5. **IC da diferença de médias** (Nordeste − Sudeste) para responder se a diferença regional é "ruído".
6. **Wald × Wilson** na proporção de pedidos com frete mais caro que o produto, nas 5 UFs com menos pedidos.
7. **Tamanho de amostra** para dimensionar um piloto.
 
### Principais achados
 
| Região | Frete médio | Elegíveis | Custo estimado / 1.000 | Custo pessimista / 1.000 | Cabe no orçamento? |
|:--|:--:|:--:|:--:|:--:|:--:|
| Sudeste | R$ 20,22 | 43,6% | R$ 11.728 | R$ 12.029 | ✅ |
| Sul | R$ 25,83 | 46,8% | R$ 15.391 | R$ 16.232 | ❌ |
| Centro-Oeste | R$ 27,37 | 48,1% | R$ 16.873 | R$ 18.330 | ❌ |
| Nordeste | R$ 38,24 | 52,4% | R$ 24.825 | R$ 26.680 | ❌ |
| Norte | R$ 44,49 | 55,4% | R$ 30.559 | R$ 34.532 | ❌ |
 
- O frete médio dos **pedidos elegíveis** (~R$ 31 no Brasil) é maior que o de todos os pedidos (R$ 23,42, IC 95%: [23,22 ; 23,62]). Usar a média geral subestimaria o custo.
- O frete no Nordeste é **R$ 18,02 mais caro** que no Sudeste (IC 95%: [16,80 ; 19,25]). O IC está longe de zero, então a diferença **não é ruído**.
- Cerca de **3,3%** dos pedidos têm frete mais caro que o próprio produto (IC: [3,1% ; 3,4%]). Em Roraima (2 em 22 pedidos), o Wald encosta em 0%, e o Wilson mostra o intervalo honesto: entre ~3% e ~28%.
- **Piloto no Sudeste:** ~2.240 pedidos elegíveis para estimar o frete com ±R$ 1 e ~2.360 pedidos para a proporção com ±2 p.p., o que dá cerca de **5.100 pedidos no total**.
 
### Recomendação
 
Lançar o frete grátis **apenas no Sudeste**, onde o custo fica dentro do orçamento mesmo no pior cenário. No Sul o custo já está no limite, e nas demais regiões considera-se um valor mínimo de compra maior (ex.: R$ 150), validando com um piloto.
 
---
 
## 🧠 Conceitos e técnicas demonstradas
 
- **EDA:** checklist univariado, tratamento de ausentes, validação de consistência de datas, engenharia de variáveis, análise temporal e regional
- **IC para média:** distribuição *t* de Student
- **IC para proporção:** Wald × Wilson (aplicados) e Clopper-Pearson (discutido), com análise de quando o Wald falha
- **IC para diferença de médias**
- **Dimensionamento de amostra** para média e proporção
- **Propagação de incerteza:** combinação de ICs em um cenário pessimista/otimista
- **Pensamento crítico:** diferença entre IC da média e faixa individual, associação × causalidade, limites do que a estatística resolve
 
---
 
## 🛠️ Tecnologias
 
- Python 3
- `pandas`, `numpy`
- `matplotlib`
- `scipy`
- `statsmodels`
- Jupyter Notebook
 
---
 
## 📁 Dados
 
Os dados são carregados direto do repositório público da Olist, **sem necessidade de download manual**:
 
> https://github.com/olist/work-at-olist-data/tree/master/datasets
 
Tabelas utilizadas: `orders`, `order_items`, `customers` e `order_reviews`.
 
---
 
## ▶️ Como executar
 
```bash
# 1. Clone o repositório
git clone https://github.com/Vinicius-Fiorotto/inferencia-IC.git
cd inferencia-IC
 
# 2. (Opcional) Crie um ambiente virtual
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
 
# 3. Instale as dependências
pip install pandas numpy matplotlib scipy statsmodels jupyter
 
# 4. Abra os notebooks
jupyter notebook
```
 
> É necessário ter conexão com a internet para carregar os datasets a partir do GitHub da Olist.
> Os notebooks foram executados de ponta a ponta com pandas 3.0, numpy 2.5, scipy 1.18, matplotlib 3.11 e statsmodels.
 
---
 
## ⚠️ Limitações reconhecidas
 
Os próprios notebooks documentam o que a estatística **não** resolve:
 
- O IC mede apenas o ruído amostral. Ele **não** protege contra mudanças no processo ao longo do tempo.
- A relação entre atraso e nota ruim é uma **associação**, não prova causalidade.
- Supõe-se que a entrega real não muda quando a promessa muda.
- Pedidos que nunca chegaram foram excluídos, então o atraso real é um pouco pior que o medido.
- A meta de CX (1 p.p.) e o orçamento de frete são **decisões de negócio**; a análise apenas mostra o preço de cada alternativa.
- Nos dois casos, o ideal para confirmar o efeito real é um **teste A/B / piloto**.
 
---
 
## 👤 Autor
 
**Vinicius Teixeira Fiorotto**
Pós-graduação em Ciencia de Dados · Unipds
[LinkedIn](linkedin.com/in/vinicius-fiorotto-484597203/) · [GitHub](https://github.com/Vinicius-Fiorotto)
 
---
 
*Dataset: Brazilian E-Commerce Public Dataset by Olist. Projeto com fins exclusivamente educacionais.*
 