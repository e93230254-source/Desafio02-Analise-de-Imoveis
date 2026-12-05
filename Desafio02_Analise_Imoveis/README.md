# Desafio 02 — Análise de anúncios de aluguel em São Luís (MA)

## Integrantes
- Emilly Rebeka Barroso Alves
## Objetivo
Investigar os valores anunciados de aluguel na base fictícia `imoveis_aluguel.csv`, comparando características dos imóveis e bairros.

## Perguntas investigadas
1. Imóveis mobiliados apresentam aluguel médio diferente dos não mobiliados?
2. Quais bairros apresentam os maiores valores de aluguel?
3. Imóveis que aceitam animais apresentam aluguel médio diferente daqueles que não aceitam?

## Principais resultados
A base original tinha **328 linhas e 9 colunas**. Foram identificadas **8 linhas totalmente duplicadas**, removidas na cópia de análise, resultando em **320 anúncios únicos**.

- **Mobília:** imóveis mobiliados tiveram aluguel médio de **R$ 2.479,67** (n=90), enquanto os não mobiliados tiveram média de **R$ 1.941,35** (n=230). A diferença observada foi de **R$ 538,32**.
- **Bairros:** as maiores medianas de aluguel foram observadas em **Ponta d'Areia (R$ 3.185,00)**, **Calhau (R$ 3.095,00)** e **Renascença (R$ 2.760,00)**.
- **Aceitação de animais:** a média foi de **R$ 2.118,83** nos imóveis que aceitam animais (n=128) e **R$ 2.075,36** nos que não aceitam (n=192), diferença descritiva pequena nesta base.

## Teste de hipótese
Foi aplicado o **teste t de Welch unilateral** para comparar o aluguel médio de imóveis mobiliados e não mobiliados.

- H₀: a média do aluguel dos mobiliados é igual à dos não mobiliados.
- H₁: a média do aluguel dos mobiliados é maior.
- Nível de significância: 5%.
- Resultado: t = **3,4295**; p-valor = **0,000401**.

Como p < 0,05, rejeita-se H₀. Nesta base, há evidência estatística de que a média do aluguel dos imóveis mobiliados é maior. Isso indica associação, não causalidade; bairro, tipo, área e outras características também podem influenciar os preços.

## Preparação dos dados
- Remoção de 8 linhas totalmente duplicadas.
- Padronização de grafias de bairros e respostas Sim/Não.
- Conversão do aluguel do formato monetário brasileiro para número.
- Manutenção dos valores ausentes de área (13) e condomínio (20), sem imputação.
- A base original foi preservada sem modificações em `dados/`.

## Estrutura do repositório
```text
.
├── dados/
│   └── imoveis_aluguel.csv
├── analise_imoveis_aluguel.ipynb
├── README.md
└── requirements.txt
```

## Como executar
1. Instale Python 3.10 ou superior.
2. No terminal, entre na pasta do projeto.
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
4. Abra o Jupyter:
   ```bash
   jupyter lab
   ```
5. Abra `analise_imoveis_aluguel.ipynb` e execute **Restart Kernel and Run All Cells**.

O notebook usa caminho relativo (`dados/imoveis_aluguel.csv`), portanto deve ser executado a partir da pasta principal do projeto.

## Observações e limitações

A base de dados utilizada é fictícia e representa anúncios de imóveis disponíveis para aluguel em bairros de São Luís (MA). Portanto, os resultados descrevem apenas os registros analisados e não representam necessariamente os valores praticados em todo o mercado imobiliário da cidade.

Outro ponto importante é que os dados correspondem a valores anunciados, e não necessariamente aos valores finais negociados entre proprietários e inquilinos. Dessa forma, não é possível afirmar que os preços apresentados correspondem aos valores efetivamente pagos.

Durante a preparação dos dados, foram identificadas e removidas 8 linhas totalmente duplicadas. Também foram padronizadas as categorias e convertidos os valores de aluguel para o formato numérico. Foram encontrados 13 registros sem informação de área e 20 sem informação de condomínio. Esses valores foram mantidos como ausentes, sem substituição por estimativas.

As comparações entre imóveis mobiliados e não mobiliados, assim como entre imóveis que aceitam ou não animais, consideram principalmente a característica investigada e o valor do aluguel. Entretanto, outros fatores, como bairro, tipo de imóvel, quantidade de quartos e área, também podem influenciar os preços e não foram controlados simultaneamente nas comparações.

O teste estatístico realizado permite avaliar a existência de evidências de diferença entre as médias dos grupos analisados, mas não comprova que a mobília seja a causa de um aluguel mais elevado. Além disso, os resultados dependem da qualidade e das características da base utilizada.

Assim, as conclusões devem ser interpretadas considerando essas limitações, sem generalizar os resultados para todos os imóveis de São Luís ou estabelecer relações de causa e efeito.