# MVP — Análise de Dados e Boas Práticas PUC Rio (40530010055_20260_02)

**Título do projeto:** Análise de Confiabilidade na Fórmula 1

**Nome:** Luis Carlos Firmino Pinheiro

**Matrícula:** 4052026000838

**Versão entregue:** 20/12/2026 — Dataset F1DB `9dbbb9f`, release `v2026.21.0`

**Google Colab:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/L-Carlos/mvp-analise-dados/blob/main/MVP_An%C3%A1lise_de_Dados_e_Boas_Pr%C3%A1ticas_(40530010055_20260_02).ipynb)

# Análise de Confiabilidade na Fórmula 1

![Carro de corrida em pista brasileira](imagens/pexels-jr-satilite-1139874-38184115.jpg)

*Foto: [Jr Satilite](https://www.pexels.com/photo/high-speed-race-car-on-brazilian-track-38184115/), via Pexels.*

## Sobre o projeto

Como a confiabilidade dos carros de Fórmula 1 mudou ao longo dos anos? Este MVP investiga o aspecto de engenharia de confiabilidade dos veículos, filtrando os abandonos por falhas mecânicas para determinar a taxa de falha de diferentes sistemas e como essa taxa muda quando há uma mudança de regulamento.

Cada linha do dataset final consolidado representa um resultado de um piloto em uma corrida, de 1950 a 2026, e o objetivo é exploratório/descritivo, sem uso preditivo.

A confiabilidade é medida como a probabilidade de um sistema sobreviver a uma missão de 305 km, `R(k) = e^(-λk)`, com λ estimado a partir das falhas mecânicas elegíveis e da quilometragem percorrida.

## Perguntas investigadas

- **H1:** A confiabilidade é pior no ano de início de uma mudança de regulamento e melhora ao longo do tempo?
- **H2:** A taxa de falha de diferentes sistemas segue a mesma proporção entre eles ao longo dos anos?
- **H3:** A confiabilidade geral melhorou ao longo dos anos?
- **H4:** A confiabilidade tende a melhorar dentro de uma mesma temporada?
- **P5:** Qual é o sistema com melhor e pior confiabilidade?
- **P6:** Qual é o fabricante de Motor/PU com melhor e pior confiabilidade?
- **P7:** Qual é a equipe com melhor e pior confiabilidade?
- **P8:** Existe alguma correlação entre confiabilidade e o número de vitórias?

## Síntese dos resultados

A confiabilidade melhorou muito ao longo da história da Fórmula 1 e dentro de cada regulamento, mas não dentro da mesma temporada, que não demonstrou tendência clara. A composição dos sistemas de falha mudou sim, ao contrário do que era esperado. E a confiabilidade explica pouco a relação com vitórias.

As respostas completas, com evidências e limitações, estão na seção 6 do notebook.

## Estrutura do repositório

- Notebook do MVP (`.ipynb`): relatório completo, com código, resultados, interpretações, decisões e limitações.
- `data/f1db-csv.zip`: base F1DB utilizada, carregada pelo notebook via URL raw deste repositório.
- `data/sistemas.csv`: tabela auxiliar criada manualmente para classificar os motivos de abandono em sistemas do veículo.
- `imagens/`: imagens utilizadas neste README.

## Como executar

Abra o notebook no Google Colab pelo botão acima, ou execute localmente com Python, pandas, NumPy, Matplotlib, Seaborn e SciPy. Os dados são carregados automaticamente a partir das URLs raw deste repositório, sem necessidade de arquivos locais. A partir de um ambiente novo, execute todas as células na ordem.

## Dataset

**Dataset:** [F1DB](https://github.com/f1db/f1db)

O F1DB é o banco de dados gratuito e de código aberto mais abrangente, contendo dados e estatísticas de corridas de Fórmula 1 de toda a história.

[![Creative Commons License][CC BY Icon Compact]][CC BY]

[F1DB] is licensed under a [Creative Commons Attribution 4.0 International License][CC BY].

[F1DB]: https://www.f1db.com
[CC BY]: http://creativecommons.org/licenses/by/4.0/
[CC BY Icon Compact]: https://i.creativecommons.org/l/by/4.0/80x15.png
