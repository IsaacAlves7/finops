> Versículo chave: "Consagre ao Senhor tudo o que você faz, e os seus planos serão bem-sucedidos." - Provérbios 16:3

<h1 align="center">🐂 FinOps 💹</h1>
פיננסים ,金融 きんせい 

---

O termo **FinOps** vem da junção de *Financial* e *Operations*. Ele descreve uma prática organizacional que busca otimizar e controlar os custos de infraestrutura em nuvem, criando colaboração entre times de engenharia, operações e finanças.

> *FinOps* e *Fintech* são dois conceitos ligados ao mundo financeiro e tecnológico, mas representam coisas bem diferentes. Um está relacionado à *gestão financeira de infraestrutura tecnológica*, especialmente na nuvem, enquanto o outro descreve *empresas e soluções tecnológicas voltadas para serviços financeiros*. 

À medida que empresas começaram a migrar suas aplicações para provedores de cloud como *Amazon Web Services*, *Microsoft* com o *Microsoft Azure*, ou *Google* com o *Google Cloud Platform*, os gastos com infraestrutura passaram a ser extremamente dinâmicos e difíceis de controlar. Diferente de datacenters tradicionais, onde havia investimento fixo em hardware, na nuvem o consumo é baseado em uso: processamento, armazenamento, tráfego de rede, bancos de dados gerenciados, entre muitos outros serviços.

E com a IA - Inteligência Artificial (LLMs, modelos de IA, Agentes de IA, etc) o problema se intensifica. A disciplina que trata disso é o FinOps, que junta engenharia, finanças e negócio para que quem decide a arquitetura também enxergue o custo dela.

Com IA, além do hardware caro, o consumo é menos previsível. Em APIs você paga por token, e o mesmo recurso pode custar muito mais conforme o tamanho do prompt, o histórico enviado, o modelo escolhido e quantas chamadas um agente faz para concluir uma tarefa. Com GPU própria ou alugada, o vilão é a ociosidade: a máquina ligada cobra mesmo sem processar nada.

As medidas que costumam dar resultado são:

- Atribuir o custo: marcar recursos e chamadas por equipe, produto e funcionalidade. Sem isso, a fatura é só um número grande.
- Medir por unidade de valor: custo por atendimento resolvido ou documento processado diz mais que o gasto total.
- Usar o modelo adequado: tarefas simples vão para modelos menores, e os maiores ficam para o que exige mais.
- Reduzir repetição: cache de prompts e respostas, contexto enxuto, RAG bem filtrado e processamento em lote quando não há pressa.
- Impor limites: orçamentos, alertas, teto de tokens e de iterações para agentes.
- Ajustar a capacidade: desligar o que está parado, fazer autoscaling e reservar apenas a carga estável.

No fim, isso volta aos indicadores que vimos. Servidor próprio é principalmente CapEx, com depreciação, enquanto nuvem e API costumam ser OpEx variável, que pesa no EBITDA e na margem. Se o custo por cliente cresce junto com o uso e o preço é uma assinatura fixa, o usuário mais engajado pode acabar dando prejuízo. E na reforma tributária, vale conferir o crédito de IBS e CBS sobre esses serviços, inclusive os contratados do exterior.

Nesse contexto surgiu o FinOps como uma disciplina que procura trazer transparência, governança e otimização de custos no uso da nuvem. O objetivo não é apenas reduzir gastos, mas também garantir que os recursos estejam sendo utilizados de maneira eficiente e alinhada com o valor gerado para o negócio. Times de engenharia passam a ter visibilidade sobre o custo das arquiteturas que constroem, enquanto equipes financeiras conseguem acompanhar o impacto econômico das decisões técnicas. 

Assim, FinOps envolve práticas como monitoramento de custos, análise de consumo de recursos, definição de budgets, otimização de workloads e automação para desligar recursos ociosos. Em ambientes de grande escala, isso se torna fundamental, porque pequenas ineficiências podem gerar custos muito altos quando multiplicadas por milhares de serviços e instâncias.

Já o conceito de **Fintech**, abreviação de *Financial Technology*, refere-se a empresas e soluções que utilizam tecnologia para **oferecer ou melhorar serviços financeiros**. Fintechs surgiram para transformar a maneira como as pessoas lidam com dinheiro, pagamentos, crédito, investimentos e serviços bancários. Diferente dos bancos tradicionais, muitas fintechs nasceram como empresas digitais, utilizando aplicativos móveis, APIs e infraestrutura em nuvem para criar experiências financeiras mais rápidas, acessíveis e inovadoras.

Exemplos conhecidos de fintechs incluem empresas como **Nubank**, **PayPal** e **Stripe**, que utilizam tecnologia para oferecer serviços como contas digitais, pagamentos online, crédito, transferências e processamento financeiro. Essas empresas frequentemente adotam arquiteturas modernas baseadas em microserviços, APIs e plataformas de dados em tempo real para suportar milhões de transações de forma segura e escalável.

Portanto, enquanto FinOps é uma disciplina de gestão operacional e financeira da infraestrutura tecnológica, especialmente em ambientes de computação em nuvem, fintech é um tipo de empresa ou setor da indústria que utiliza tecnologia para reinventar serviços financeiros. Em outras palavras, FinOps trata de como controlar e otimizar o custo da tecnologia, enquanto fintech trata de usar tecnologia para criar novos produtos financeiros. 

Em empresas fintech modernas, inclusive, práticas de FinOps costumam ser muito importantes, porque essas empresas operam grandes infraestruturas digitais e precisam equilibrar inovação tecnológica com sustentabilidade financeira. 💻💳

https://github.com/microsoft/qlib

# ⚖️ Reforma tributária
A **Reforma Tributária** é a mudança na forma como o Brasil cobra impostos, e quando se usa essa expressão hoje quase sempre se fala da reforma sobre o consumo, ou seja, dos tributos embutidos no preço de praticamente tudo o que você compra ou contrata. Ela foi aprovada pela Emenda Constitucional 132, em 2023, e vem sendo regulamentada desde então, principalmente pela Lei Complementar 214, de 2025. O problema que ela tenta resolver é antigo: o sistema atual tem vários tributos sobrepostos, cobrados por União, estados e municípios, cada um com regras próprias, exceções e brechas. Isso faz com que uma empresa gaste muito tempo só para descobrir quanto deve, gera disputas intermináveis na Justiça, incentiva estados a brigarem entre si oferecendo benefícios fiscais e faz o consumidor pagar imposto sem saber quanto.

A solução escolhida foi substituir PIS, Cofins, IPI, ICMS e ISS por um modelo de imposto sobre valor agregado, parecido com o usado em muitos outros países. No caso brasileiro ele é dividido em dois: a CBS, que fica com o governo federal, e o IBS, que é compartilhado entre estados e municípios. A ideia do valor agregado é que cada empresa da cadeia pague apenas sobre o que acrescentou ao produto, descontando o que já foi recolhido nas etapas anteriores, o que evita a cobrança de imposto sobre imposto. Outra mudança importante é que a arrecadação passa a pertencer ao lugar onde o bem ou serviço é consumido, e não onde é produzido, o que tende a esvaziar a chamada guerra fiscal. Há ainda o Imposto Seletivo, uma cobrança extra sobre produtos considerados prejudiciais à saúde ou ao meio ambiente, como cigarros e bebidas alcoólicas.

A reforma também trata alguns casos de forma diferente. Os itens da cesta básica nacional têm alíquota zero, áreas como saúde e educação contam com reduções, e famílias de baixa renda têm direito ao cashback, que devolve parte do imposto pago. Em tese, a mudança não foi desenhada para aumentar a arrecadação total sobre o consumo, mas isso não significa que nada mude no bolso: alguns produtos e serviços podem ficar mais caros e outros mais baratos, e cada exceção concedida a um setor empurra a alíquota geral um pouco para cima. Por isso o tamanho dessa alíquota e a quantidade de exceções continuam sendo pontos de crítica, assim como o custo de adaptação para as empresas.

A transição é longa de propósito. O ano de 2026 serviu como teste, e a cobrança efetiva da CBS, que começaria em janeiro, foi transferida para 1º de março de 2027 por um acordo homologado no STF, que ainda depende da confirmação do plenário. Depois, entre 2029 e 2032, o ICMS e o ISS vão sendo substituídos aos poucos pelo IBS, até o sistema novo funcionar por completo em 2033.

Vale saber que existe também a reforma sobre a renda, que é outra frente e mexe no Imposto de Renda. A mudança mais conhecida é a isenção para quem ganha até R$ 5 mil por mês, compensada em parte por uma tributação maior sobre rendas altas e dividendos. Resumindo em uma frase, a Reforma Tributária é a tentativa de tornar os impostos brasileiros mais simples e transparentes, com um resultado que só dará para avaliar de verdade à medida que a transição avançar.

Na pesquisa da situação mais recente, das leis já sancionadas aos projetos ainda em tramitação. Reforma Tributária: situação em 24/12/2026

**A principal novidade é desta semana:** a cobrança que começaria em 1º de janeiro foi adiada. Em 21/12, o ministro Toffoli homologou um acordo que transfere para 1º de março de 2027 a cobrança da CBS, das novas alíquotas do IBS e do Imposto Seletivo. Dino pediu destaque, o julgamento será reiniciado no plenário presencial e, até lá, a decisão continua valendo. Muito material publicado antes disso ainda fala em janeiro.

O que a reforma faz? Ela troca cinco tributos sobre o consumo por um IVA dual, mais um imposto seletivo:

| Novo | Substitui | Competência |
|---|---|---|
| CBS | PIS e Cofins | União |
| IBS | ICMS e ISS | Estados e municípios |
| Imposto Seletivo | Assume parte do papel do IPI | União |

Os princípios centrais são cobrança no destino, crédito amplo (fim do "imposto sobre imposto"), cesta básica nacional com alíquota zero, reduções para alguns setores e cashback para famílias de baixa renda.

Cronograma:

- **2026:** ano de teste, com CBS a 0,9% e IBS a 0,1% destacados nas notas.
- **Janeiro e fevereiro de 2027:** seguem PIS, Cofins, IPI, IOF-Seguros, ICMS e ISS.
- **1º de março de 2027:** começa a CBS, e PIS e Cofins saem.
- **2029 a 2032:** ICMS e ISS são substituídos gradualmente pelo IBS.
- **2033:** modelo novo completo.

Alíquotas:

- O Senado fixou em 10,5% a referência da CBS para 2027 (Resolução nº 61). Com o desconto de 0,1 ponto, a alíquota efetiva será 10,4%.
- A soma de IBS e CBS no modelo completo ainda é só estimativa: 27,91%, não vinculante.

Leis e normas em vigor:

- **EC 132/2023:** criou a reforma.
- **LC 214/2025:** institui IBS, CBS e Imposto Seletivo.
- **LC 227/2026:** disciplina o Comitê Gestor do IBS.
- **Decreto 12.955/2026 e Resolução CGIBS 6/2026:** regulamentos da CBS e do IBS, revisados em dezembro pelo Decreto 13.194 e pela Resolução CGIBS 23.
- **Lei 15.588/2026:** pacote fiscal que incorporou o Imposto Seletivo previsto na MP 1.399. A mesma lei cria a Cide-Digital de 5% sobre big techs, eleva a CSLL dos bancos e passa a tributar em 5% novas emissões de LCI, LCA, CRI e CRA.

Imposto de Renda (a reforma da renda):

A **Lei 15.270/2025**, em vigor desde 2026, isenta quem ganha até R$ 5 mil por mês e reduz o imposto até R$ 7.350. Em contrapartida, criou um imposto mínimo para rendas acima de R$ 600 mil por ano e retenção de 10% sobre dividendos acima de R$ 50 mil mensais por empresa pagadora.

O que ainda está pendente:

- **STF:** falta o plenário confirmar ou não o adiamento.
- **Imposto Seletivo a partir de 2028:** o governo tem até 31 de maio de 2027 para enviar o projeto de lei com as alíquotas.
- **Alíquotas do IBS:** o Senado ainda definirá as da fase de substituição, a partir de 2029.
- **Split payment** (separação automática do imposto no pagamento): deve começar de forma gradual e facultativa entre empresas, sem data para se tornar obrigatório.
- **Projetos no Congresso:** um levantamento feito durante o ano eleitoral apontou 50 projetos, cerca de 70% sobre o Imposto Seletivo e o restante buscando novas exceções. Não conferi a situação atual de cada um.
- **PEC para adiar para 2028:** a deputada Any Ortiz propôs levar a cobrança definitiva para 2028. Não encontrei sinal de que tenha avançado.

Contexto político: Com a reeleição de Lula, a hipótese de o novo governo rever a reforma, defendida na campanha adversária, perdeu força. Mudar as regras centrais exigiria aprovação do Congresso.

Se você mantém sistemas fiscais: Revise as datas de virada que estejam fixas em 01/01/2027, de preferência tornando-as configuráveis. Acompanhe também as notas técnicas sobre o que emitir em janeiro e fevereiro.

<table>
  <tr>
    <td><img width="466" height="586" alt="Captura de tela 2026-01-12 183717" src="https://github.com/user-attachments/assets/ae7b6c42-9173-4dca-9b56-3705dbf85cab" /></td>
    <td><img width="466" height="586" alt="Captura de tela 2026-01-12 183717" src="https://github.com/user-attachments/assets/f207302e-5669-4dda-b4ad-9cbc6afacf31" /></td>
  </tr>
</table>

Vou conferir as regras mais recentes dos três temas antes de detalhar.

1. Simples Nacional: O Simples continua existindo, e em 2027 quem está nele tem dois caminhos para o IBS e a CBS:

| Modelo | Como paga | Crédito para quem compra de você | Tende a fazer sentido |
|---|---|---|---|
| Tradicional | Tudo dentro do DAS | Limitado ao que foi recolhido no DAS | Venda ao consumidor final |
| Híbrido | IBS e CBS fora do DAS, no regime regular | Integral | Venda para empresas que aproveitam crédito |

No híbrido, você também se credita das suas compras, mas passa a ter mais obrigações e apuração mais complexa.

**Os prazos:**
- A opção para o primeiro semestre de 2027 encerrou em 30/10, e o cancelamento ia até 20 de dezembro, ou seja, também já passou.
- A próxima janela vai de 1º a 31 de março de 2027, com efeito a partir de julho.

Como o STF adiou a cobrança para março depois dessas opções, confirme com o contador como ficam janeiro e fevereiro.

2. Regimes diferenciados e específicos: Os **diferenciados** reduzem a alíquota padrão (LC 214/2025):

| Redução | Exemplos |
|---|---|
| 100% (alíquota zero) | Cesta básica nacional, hortícolas, frutas, ovos, alguns medicamentos |
| 60% | Saúde, educação, medicamentos em geral, certos alimentos e produtos de higiene, insumos agropecuários, produções culturais |
| 30% | Profissões intelectuais regulamentadas, como advogados, contadores e engenheiros |

Serviços de software, em regra, **não** entram na redução de 30%.

Já os **específicos** têm regra própria de cálculo: combustíveis (cobrança monofásica), serviços financeiros, planos de saúde, imóveis, cooperativas, bares, restaurantes, hotelaria e Sociedade Anônima do Futebol. A Zona Franca de Manaus também tem tratamento próprio.

3. IBS e CBS na NF-e: O leiaute está na Nota Técnica 2025.002, e cada item ganha o grupo `IBSCBS`:

- `CST` e `cClassTrib`: dizem como o item é tributado e definem as regras aplicáveis.
- `vBC`: base de cálculo.
- `gIBSUF` e `gIBSMun`: alíquota e valor do IBS estadual e municipal (0,05% cada em 2027).
- `gCBS`: alíquota e valor da CBS.
- Subgrupos de redução, diferimento e crédito presumido, quando couber.
- O Imposto Seletivo vai em um grupo separado (`IS`), e os totais da nota também ganham campos.

**Datas de obrigatoriedade:**
- **Regime regular:** NF-e e NFC-e desde 03/08/2026.
- **Simples Nacional:** 1º de janeiro de 2027 na NFS-e da maior parte dos serviços e 1º de março na NF-e e NFC-e.
- **NFS-e de software e afins** (subitens como 1.03 e 1.05 da lista do ISS): 1º/3/2027 no regime regular.

> [!Warning]
> **Atenção ao implementar:** pela versão 1.60 da nota técnica, a falta do grupo não é barrada por validação em produção, mas continua obrigatória por lei. A rejeição pode não avisar que seu XML está errado, então valide em homologação. Não fixe alíquotas nem tabelas de `cClassTrib` no código, porque elas mudam.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/0d09c7dc-5c03-4d99-9b75-25671db7acde"></td>
    <td><img src="https://github.com/user-attachments/assets/c940f3c9-b6f5-4ab7-afbc-8cd53b20964b"></td>
  </tr>
</table>

A reforma mexe principalmente em **receita líquida, custo líquido e caixa**, e daí o efeito se espalha pelos indicadores. O IBS e a CBS são calculados "por fora" e não são receita da empresa, e os créditos ficam mais amplos.

Impacto nos indicadores:

| Indicador | O que observar |
|---|---|
| Margens (bruta, EBITDA, operacional, líquida) | Melhoram ou pioram conforme os créditos que você aproveita e o quanto repassa ao preço |
| Margem e markup | O preço precisa ser recalculado, separando tributo de receita |
| ROE, ROA, ROCE, ROIC | Acompanham o lucro; créditos acumulados e mais capital de giro aumentam a base |
| Liquidez | Com o split payment, o tributo deixa de passar pelo caixa |
| Dívida/EBITDA e Dívida/PL | Pioram se o EBITDA cair ou se faltar caixa e for preciso tomar crédito |
| Payout e dividend yield | Dependem do lucro; a tributação de dividendos vem da reforma da renda |

Nos custos, a pergunta passa a ser **se gera crédito**. Matéria-prima, energia e serviços de fornecedores tendem a gerar; folha de pagamento não.

Exemplo com margem e markup: Empresa de serviços no Lucro Presumido, preço de R$ 3.000, custo de R$ 2.000 só com folha (sem créditos). Comparei PIS/Cofins de 3,65% com CBS de 10,4% e deixei o ISS de fora.

| Cenário | Receita líquida | Lucro | Margem | Markup |
|---|---|---|---|---|
| Hoje | R$ 2.890,50 | R$ 890,50 | 30,8% | 44,5% |
| CBS sem mudar o preço | R$ 2.717,39 | R$ 717,39 | 26,4% | 35,9% |
| CBS com preço de R$ 3.191,11 | R$ 2.890,50 | R$ 890,50 | 30,8% | 44,5% |

Para manter o lucro, o preço subiria cerca de 6,4%. Uma empresa com muitas compras creditáveis pode ter resultado bem diferente.

Cenários para juros e amortização

1. **Base:** repasse integral ao preço e créditos aproveitados.
2. **Sem repasse:** quanto a margem cai e se o caixa ainda paga as parcelas.
3. **Caixa apertado:** split payment e demora para usar créditos.
4. **Estresse:** vendas menores e juros maiores ao mesmo tempo.
5. **Amortização antecipada:** compare o custo da dívida com o retorno do dinheiro usado em outra coisa, mantendo uma reserva.

Em cada um, acompanhe a cobertura do serviço da dívida (caixa disponível ÷ juros + amortização). Abaixo de 1, o caixa do período não paga a dívida.

Na escolha do sistema, para R$ 100 mil em 12 meses a 1,5% ao mês:

| Sistema | Primeira parcela | Juros totais |
|---|---|---|
| SAC | R$ 9.833,33 | R$ 9.750,00 |
| Price | R$ 9.168,00 | cerca de R$ 10.016 |

O SAC paga menos juros, mas exige mais caixa no começo.

**Um erro na primeira imagem:** o índice de alavancagem está invertido. O usual é **Dívida Líquida ÷ EBITDA**, em que quanto maior o número, mais endividada a empresa.

Isto é uma simulação didática, não uma recomendação contábil ou financeira. Com o regime tributário, os custos e as dívidas reais, posso montar esses cenários em uma planilha.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/4a100177-ce0b-4487-a4a2-63cd7b837045"></td>
    <td><img src="https://github.com/user-attachments/assets/b8cb16b5-5c6d-4039-8665-59f0997642d2"></td>
  </tr>
</table>

Não há resposta única: pode aumentar ou diminuir o ROI, conforme os créditos que a empresa aproveita e quanto consegue repassar ao preço.

No exemplo de serviços, **sem repasse** o lucro cai de R$ 890,50 para R$ 717,39. Com o mesmo investimento, o ROI cai cerca de 19%. **Com o preço ajustado**, e se as vendas não diminuírem, ele se mantém.

**Tende a melhorar o ROI:**
- muitas compras que geram crédito;
- crédito sobre investimentos em máquinas e equipamentos;
- poder de repassar preço;
- menos custo para apurar tributos no longo prazo.

**Tende a piorar o ROI:**
- custo concentrado em folha, que não gera crédito;
- preço que o cliente não aceita aumentar;
- mais capital de giro por causa do split payment;
- gastos para adaptar sistemas e processos durante a transição.

A **amortização antecipada** segue outra lógica. Como regra, vale a pena quando o custo efetivo da dívida é maior que o retorno líquido que o mesmo dinheiro daria em outra aplicação, considerando o risco. Ela reduz juros e aumenta o lucro líquido, mas não faz o negócio em si render mais e pode deixar o caixa apertado.

<img height="642" align="right" src="https://github.com/user-attachments/assets/db10abdd-3201-4af5-a3e2-2bc67155f507" />

- https://wire.insiderfinance.io/machine-learning-for-quants-series-with-python-part-1-8e7980bf7458
- https://medium.com/@simplifiedzone/mastering-financial-visualization-with-python-matplotlib-seaborn-c12875cd1fc5?source=post_page---author_recirc--8e7980bf7458----3---------------------e006964a_b3c1_41c9_82f8_9b60330358db--------------
- https://wire.insiderfinance.io/from-charts-graphs-maps-to-dashboards-evaluating-the-50-best-python-data-visualization-tools-1d966e2420f0?source=post_page---author_recirc--8e7980bf7458----2---------------------e006964a_b3c1_41c9_82f8_9b60330358db-------------
- https://medium.com/@simplifiedzone/alternative-to-yfinance-for-fetching-financial-data-with-code-examples-665266a51669?source=post_page---author_recirc--8e7980bf7458----0---------------------e006964a_b3c1_41c9_82f8_9b60330358db--------------
- https://wire.insiderfinance.io/how-programmers-are-printing-money-on-polymarket-d068c84ea93b?source=post_page---author_recirc--8e7980bf7458----1---------------------e006964a_b3c1_41c9_82f8_9b60330358db--------------
- https://blog.tanukitrade.com/what-is-gamma-exposure-gex-and-why-traders-should-care-a4d2ae130056?source=post_page---read_next_recirc--8e7980bf7458----2---------------------baea3adb_4096_4421_9c5f_b0326047417c--------------
- https://medium.com/@simplifiedzone/mastering-classification-in-trading-with-logistic-regression-9dd12a05fb70?source=post_page---read_next_recirc--8e7980bf7458----3---------------------baea3adb_4096_4421_9c5f_b0326047417c--------------
- https://blog.tanukitrade.com/what-is-gamma-exposure-gex-and-why-traders-should-care-a4d2ae130056?source=post_page---read_next_recirc--8e7980bf7458----2---------------------baea3adb_4096_4421_9c5f_b0326047417c--------------
- https://medium.com/@jsgastoniriartecabrera/building-a-multi-timeframe-trading-predictor-inspired-by-nobel-prize-physics-2024-50bd4ad7c6e2?source=post_page---read_next_recirc--8e7980bf7458----0---------------------baea3adb_4096_4421_9c5f_b0326047417c--------------

# 🐻 Análise técnica
**Análise técnica** é o estudo do *histórico de preços e volumes* de um ativo (ações, moedas, criptomoedas, commodities) para estimar os movimentos mais prováveis e decidir quando comprar ou vender.

Ela parte de três ideias: o preço já reflete as informações disponíveis, os preços tendem a se mover em tendências e certos comportamentos dos investidores se repetem.

As ferramentas mais comuns são:

- **Gráficos**, como o de candlesticks.
- **Tendências**, de alta, de baixa ou lateral.
- **Suporte e resistência**, faixas onde o preço costuma parar de cair ou de subir.
- **Indicadores**, como médias móveis, IFR (RSI) e MACD.
- **Volume**, usado para avaliar a força de um movimento.

Por exemplo, se uma ação caiu várias vezes até perto de R$ 20 e voltou a subir, o analista chama essa região de suporte. Ele pode comprar ali e definir uma saída caso o preço caia abaixo dela, o que se chama *stop loss*.

A diferença para a **análise fundamentalista** é a pergunta: a técnica se concentra em **quando** negociar, e a fundamentalista em **o que** vale a pena ter, olhando lucros, dívidas e perspectivas da empresa.

A análise técnica trabalha com probabilidades, não com certezas, e sua capacidade de gerar ganhos consistentes é bastante debatida. Candlesticks e padrões de gráfico fazem parte da *análise técnica*, uma abordagem usada em **Finanças**, mais especificamente no estudo do **mercado de capitais** e da negociação de ativos.

Ela estuda o comportamento de preço e volume para tentar identificar tendências e momentos de compra ou venda. O candlestick é só a forma de desenhar o preço, mostrando abertura, máxima, mínima e fechamento de um período. Os padrões (martelo, engolfo, ombro-cabeça-ombro, topo duplo) são interpretações desses desenhos.

A relação com as outras áreas é esta:

- **Contabilidade:** não entra nos gráficos. Ela fornece os balanços e demonstrações usados na **análise fundamentalista**, que inclui indicadores como ROE, margens e Dívida/EBITDA.
- **Economia:** a **economia financeira** testa se esses padrões funcionam. A hipótese dos mercados eficientes questiona que preços passados permitam ganhos consistentes.
- **Finanças comportamentais:** ajudam a explicar por que alguns padrões poderiam surgir, como efeito de manada, medo e excesso de confiança.

A evidência sobre a eficácia da análise técnica é mista, e os custos de operação podem consumir os ganhos. Por isso, vale tratar um padrão como indício, nunca como previsão garantida.

Preste atenção nesses padrões, eles vão te ajudar a bater sua meta

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/b34eceaa-9b87-453d-995b-a5f9a046c601"></td>
    <td><img src="https://github.com/user-attachments/assets/fb1ea14e-4f33-414a-be89-35ba79577733"></td>
    <td><img src="https://github.com/user-attachments/assets/bcc5d79d-a9de-4ae0-85d1-f7a4757cf9cb"></td>
    <td><img src="https://github.com/user-attachments/assets/72147552-bb16-41d0-9aeb-3110ac7f159e"></td>
  </tr>
</table>

Os **gráficos de velas** ou **castiçais** (candlesticks) são a melhor ferramenta de investimento para todo investidor. Ao ler as formas e os padrões das velas, você pode prever os movimentos dos preços das ações com base nos gráficos e saber quando comprar e vender.

Nossa equipe está no mercado há quase 20 anos e tem uma perspectiva única sobre a escolha de ações.

Para operações de curto prazo, há análises sobre notícias, dinheiro e técnicas de linha K.

Para investimento de longo prazo, especialmente investimento em valor, analisarei os dados financeiros da empresa. Analisarei os dados financeiros da empresa, o status do setor, a tendência da linha K e as informações de negociação das principais instituições.
Analisarei diariamente o conhecimento sobre ações, mercados e ações individuais do grupo

Gostaríamos de ver mais guias de negociação no mercado de ações.

<img width="720" height="734" alt="Screenshot_20240812-115438_Facebook" src="https://github.com/user-attachments/assets/17728896-1a0f-4fbf-b5c7-8caf8ab554c7" />

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/a5daf335-7910-4681-98c5-0e00b9ebc6bd"></td>
    <td><img src="https://github.com/user-attachments/assets/e2041670-5a72-49fa-9e96-033a63c8e917"></td>
  </tr>
</table>

<img width="720" height="1015" alt="Screenshot_20240807-182130_Instagram" src="https://github.com/user-attachments/assets/ef53a407-2c6d-4fff-b4cf-ed721d86cb46" />
<img width="720" height="1600" alt="Screenshot_20240807-182127_Instagram" src="https://github.com/user-attachments/assets/2b3b1cd2-fca3-4665-abd3-cf58afb30d35" />
<img width="720" height="1106" alt="Screenshot_20240807-201105_Instagram" src="https://github.com/user-attachments/assets/ffbc75b3-3bc1-42bc-9a78-d97c7928aabd" />

**Payroll** é o nome informal para o relatório *Non-Farm Payroll* (NFP), divulgado toda primeira sexta-feira do mês pelo Bureau of Labor Statistics (BLS) dos Estados Unidos. Ele mede a variação líquida no número de empregos fora do setor agrícola na economia americana, agricultura é excluída por ser altamente sazonal e pouco representativa da saúde geral do mercado de trabalho.

O relatório traz três números principais: a variação de empregos no mês (em milhares), a taxa de desemprego e o crescimento médio dos salários por hora. Os três movem o mercado, mas o primeiro costuma ser o gatilho mais imediato.

Por que o NFP move o Forex tão violentamente: O dólar americano está em um dos lados de quase 90% de todas as transações no mercado de câmbio global. Qualquer dado que altere as expectativas sobre a política monetária do Federal Reserve redefine o preço do dólar contra todas as outras moedas simultaneamente.

O raciocínio da cadeia de transmissão funciona assim: um NFP forte indica que a economia americana está gerando empregos, o que pressiona os salários para cima, o que alimenta inflação, o que leva o Fed a manter ou elevar juros. Juros mais altos atraem capital estrangeiro em busca de rendimento, o que aumenta a demanda por dólares. O resultado é valorização do USD contra moedas como EUR, GBP, JPY e BRL.

O caminho inverso também vale: um NFP fraco sinaliza desaceleração, reduz a probabilidade de aperto monetário, e o dólar cai enquanto ativos de risco e moedas de commodities sobem.

Como o mercado reage na prática: A dinâmica de preço em torno do NFP tem três momentos distintos.

Nos dias anteriores à divulgação, o mercado começa a precificar expectativas com base no consenso dos analistas. As posições se comprimem, os spreads alargam e a volatilidade implícita nas opções de câmbio sobe — os dealers se protegem do risco direcional.

No momento da divulgação, a reação é quase instantânea, geralmente em milissegundos para os algoritmos e poucos segundos para traders manuais. A direção do movimento depende do *desvio em relação ao consenso*, não do número em si. Um NFP de +180 mil com consenso de +200 mil é negativo para o dólar mesmo sendo um número absolutamente positivo para a economia.

O terceiro momento é a revisão. O BLS revisa os dois meses anteriores junto com cada novo relatório. Uma revisão forte para cima em meses passados pode sustentar uma alta do dólar mesmo quando o número do mês corrente decepcionou levemente.

Os pares mais afetados: O EUR/USD é o par de maior liquidez do mundo e costuma ser o termômetro mais limpo da reação ao NFP. O USD/JPY se move com força porque o iene é um ativo de refúgio — em dados fortes o par sobe, em dados fracos cai. O GBP/USD é sensível porque a libra também reage a expectativas de política monetária do Banco da Inglaterra, criando movimentos compostos. Pares como USD/BRL e AUD/USD também se movem, mas com dinâmicas adicionais ligadas a commodities e risco emergente.

Armadilhas comuns para quem opera o NFP: A *spike reversal* é a mais clássica: o preço dispara numa direção no segundo do dado, bate em liquidez represada de stops e ordens, e reverte nos minutos seguintes. Operar o primeiro candle do NFP sem gerenciamento de risco apertado é uma das formas mais rápidas de perder capital.

O alargamento de spread nos instantes da divulgação também é relevante — brokers costumam ampliar spreads em 5x a 10x no momento exato, o que significa que uma posição que parece lucrativa no gráfico pode estar no prejuízo quando o spread é considerado.

Por fim, o NFP nunca existe no vácuo. Em 2022 e 2023, por exemplo, o mercado reinterpretava dados de emprego fortes como potencialmente negativos para ações mas positivos para o dólar, enquanto em outros ciclos o mesmo dado era lido como "soft landing" e favorecia ativos de risco ao mesmo tempo. O contexto do ciclo do Fed no momento da divulgação determina como o mesmo número será lido.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/9352c321-fdea-449f-9fc9-b67d1b32515c"></td>
    <td><img src="https://github.com/user-attachments/assets/15e8a476-6a1b-4450-b9a6-a722b8985dc4"></td>
  </tr>
</table>

# 📈

<img width="960" height="543" alt="490479344_1084094093735469_5986680071402128213_n" src="https://github.com/user-attachments/assets/ba23c2b0-daa0-469d-8755-42e7cff6f939" />

<img width="1188" height="749" alt="491008338_1086760723468806_6702193930816108311_n" src="https://github.com/user-attachments/assets/6a30565d-26ee-4f79-9542-58fc785b6dfa" />

<img width="720" height="910" alt="Screenshot_20250103-200546_Instagram" src="https://github.com/user-attachments/assets/1db459a3-f585-488e-8a9a-c5bc2acb2aac" />

Um sistema de gestão financeira é um software voltado especificamente para controlar o dinheiro e as movimentações financeiras de uma pessoa, empresa ou instituição.

Enquanto um ERP gerencia praticamente toda a operação da empresa, um sistema financeiro foca principalmente em responder perguntas como:

* Quanto a empresa tem em caixa?
* Quanto ela deve?
* Quanto tem a receber?
* Quais contas vencem hoje?
* Qual foi o faturamento do mês?
* Qual o lucro?
* Como está o fluxo de caixa?

Na prática, ele ajuda a registrar e acompanhar:

* contas a pagar;
* contas a receber;
* fluxo de caixa;
* conciliação bancária;
* emissão de boletos;
* emissão de cobranças;
* controle de despesas;
* orçamento;
* centros de custo;
* projeções financeiras;
* relatórios gerenciais.

Imagine uma empresa que vende software.

Quando ela fecha uma venda de R$ 1.000, o sistema financeiro pode registrar:

* uma conta a receber de R$ 1.000;
* a data de vencimento;
* o cliente;
* o método de pagamento.

Quando o dinheiro entra na conta bancária, o sistema baixa automaticamente o título e atualiza o fluxo de caixa.

Muitas empresas pequenas começam usando apenas um sistema financeiro porque não precisam da complexidade de um ERP completo.

Por exemplo:

```text
Sistema Financeiro
├── Caixa
├── Bancos
├── Contas a Pagar
├── Contas a Receber
├── Fluxo de Caixa
└── Relatórios
```

Já um ERP seria algo mais amplo:

```text
ERP
├── Financeiro
├── Fiscal
├── Contábil
├── Estoque
├── Compras
├── Vendas
├── RH
├── Produção
└── Logística
```

Ou seja, o módulo financeiro é apenas uma parte do ERP.

Do ponto de vista de desenvolvimento de software, sistemas financeiros costumam ser muito interessantes porque envolvem conceitos que você provavelmente já conhece:

* transações ACID;
* consistência de dados;
* concorrência;
* auditoria;
* trilha de auditoria (audit trail);
* integração bancária;
* APIs de pagamento;
* PIX;
* boletos;
* cartões;
* segurança;
* criptografia.

Por exemplo, em um sistema financeiro sério, você não pode simplesmente apagar uma movimentação de R$ 50.000 porque alguém clicou errado. Normalmente são criados estornos, registros históricos e logs de auditoria para garantir rastreabilidade.

É justamente por isso que auditores de TI costumam olhar com atenção para sistemas financeiros. Um erro em um sistema de estoque pode causar transtorno operacional. Um erro em um sistema financeiro pode gerar prejuízos, fraudes, problemas contábeis ou até questões legais.

Então, resumindo em uma frase: um sistema de gestão financeira é um software especializado em controlar, registrar, acompanhar e analisar o dinheiro de uma organização, enquanto um ERP utiliza esse sistema financeiro como uma das várias áreas integradas da empresa.

# Oracle NetSuite

# TOTVS RM
O **TOTVS RM** é um sistema de gestão empresarial (ERP - Enterprise Resource Planning) desenvolvido pela TOTVS, uma das maiores empresas de software de gestão do Brasil e da América Latina. O RM é voltado principalmente para instituições de médio porte, com forte presença em segmentos como educação (universidades e escolas), saúde, serviços, construção civil e órgãos públicos.

O que o TOTVS RM faz: Ele é um sistema modular, o que significa que integra diversas áreas da gestão de uma organização em uma única plataforma, incluindo:

- **Financeiro** — contas a pagar/receber, fluxo de caixa, conciliação bancária
- **Contábil e Fiscal** — escrituração contábil, apuração de impostos
- **Recursos Humanos (RH/Folha)** — folha de pagamento, ponto eletrônico, gestão de pessoas
- **Compras e Estoque**
- **Patrimônio**
- **Módulos específicos**, como o Educacional (muito usado por universidades para gestão acadêmica), Saúde e Contratos

A ideia central é que, ao invés de usar vários sistemas isolados, a organização tenha um único banco de dados e uma única plataforma governando todos esses processos, com informações fluindo automaticamente entre os módulos (por exemplo, uma compra gerada no módulo de estoque já reflete automaticamente no financeiro e na contabilidade).

Relação com o SQL Server: O TOTVS RM é construído em cima de um banco de dados relacional, e o **SQL Server** (da Microsoft) é um dos principais SGBDs (Sistemas Gerenciadores de Banco de Dados) suportados oficialmente pela TOTVS para armazenar os dados do sistema — junto com o Oracle Database, que também é amplamente utilizado.

Ou seja, toda a estrutura de tabelas, registros financeiros, cadastros de alunos/funcionários, lançamentos contábeis e demais informações do RM ficam fisicamente armazenadas em um banco SQL Server (ou Oracle) por trás da aplicação. Isso é relevante na prática porque:

1. **Administradores de banco e desenvolvedores** frequentemente precisam acessar diretamente o SQL Server para criar relatórios customizados, rodar consultas (queries) específicas, fazer integrações com outros sistemas ou até corrigir dados manualmente em situações excepcionais.
2. **Performance e manutenção** — como o RM pode lidar com grandes volumes de dados (principalmente em universidades e grandes empresas), a administração correta do SQL Server (índices, backups, jobs de manutenção) é essencial para o sistema funcionar bem.
3. **Integrações via SQL** — muitas vezes, integrações entre o RM e outros sistemas (BI, portais, sistemas de terceiros) são feitas consultando diretamente as tabelas do banco SQL Server, ou através de views e stored procedures específicas que a TOTVS disponibiliza.
4. **A própria aplicação RM (desenvolvida em Delphi, historicamente)** se conecta ao SQL Server via drivers ODBC/OLE DB para toda a camada de acesso a dados.

Se você estiver trabalhando com TOTVS RM no contexto de desenvolvimento, integração ou administração de banco de dados, posso te ajudar com mais detalhes específicos — por exemplo, estrutura de tabelas comuns, como fazer consultas nas tabelas do RM, ou como configurar conexões com o SQL Server.

<img height="177" align="right" src="https://github.com/user-attachments/assets/c1f48082-dbed-4662-8e59-98b6e4add6af" />
