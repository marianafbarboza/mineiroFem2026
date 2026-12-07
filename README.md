# Campeonato Mineiro Feminino 2026 -- Data Analysis

Projeto de coleta, organização e análise dos dados do Campeonato Mineiro
Feminino 2026.

## Objetivo

Estruturar uma base de dados da competição para explorar resultados,
gols, desempenho das equipes e padrões da competição por meio de
estatísticas e visualizações.

O levantamento considerou 26 partidas, incluindo semifinais e final. Na
final, Cruzeiro e Atlético empataram em 1 a 1 no tempo regulamentar. A
disputa por pênaltis (4 a 2 para o Cruzeiro) é tratada separadamente do
placar da partida.

## Estrutura do repositório

``` text
campeonato-mineiro-feminino-2026/
├── README.md
├── data/
│   ├── partidas.csv
│   ├── gols.csv
│   ├── equipes.csv
│   └── participacoes.csv
├── notebooks/
│   ├── 01_extracao_dados.ipynb
│   └── 02_analise_dados.ipynb
└── docs/
    ├── dicionario_de_dados.md
    └── metodologia.md
```

## Tabelas

-   **partidas:** informações dos jogos, equipes e placares.
-   **gols:** registros individuais dos gols, relacionados à partida.
-   **equipes:** cadastro das equipes participantes.
-   **participacoes:** estatísticas consolidadas por equipe.

Consulte [`docs/dicionario_de_dados.md`](docs/dicionario_de_dados.md)
para conhecer os campos e relacionamentos.

## Indicadores explorados

-   Total de partidas e gols;
-   Média de gols por partida;
-   Gols marcados e sofridos por equipe;
-   Artilharia e quantidade de atletas goleadoras por equipe;
-   Distribuição dos gols por faixa de minutagem;
-   Jogos sem sofrer gols;
-   Proporção de partidas que terminaram empatadas.

## Fonte e tratamento

Os dados foram levantados a partir das informações disponibilizadas pelo
site A DEZ Futebol. Após a extração, os registros foram conferidos e
ajustados manualmente na página da Federação Mineira de Futebol.

Os procedimentos e critérios adotados estão descritos em
[`docs/metodologia.md`](docs/metodologia.md).

## Limitações

A completude e a precisão da base dependem das informações disponíveis
nas fontes consultadas. Registros extraídos automaticamente foram
submetidos a conferência manual. Divergências ou correções relevantes
devem ser documentadas.

Este repositório busca tornar o processo de construção da base
transparente e disponibilizar dados organizados para consulta e análise
do futebol feminino.

