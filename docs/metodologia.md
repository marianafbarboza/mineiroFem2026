# Metodologia

## 1. Objetivo

Documentar os procedimentos de coleta, organização, conferência e
análise dos dados do Campeonato Mineiro Feminino 2026. O projeto tem
caráter descritivo e busca explorar informações sobre partidas, gols e
equipes.

## 2. Fonte de dados

A principal fonte utilizada no levantamento foi o site A DEZ Futebol,
consultado para obter informações sobre partidas, resultados e gols.
Quando necessário, os registros podem ser comparados com outras fontes,
como súmulas e publicações oficiais.

A fonte e a data de consulta devem ser registradas durante a manutenção
do projeto.

## 3. Coleta e organização

Os dados foram organizados em tabelas separadas:

1.  **Partidas:** identificação do jogo, equipes envolvidas e placar.
2.  **Gols:** partida relacionada, equipe, atleta, minuto e tipo de gol,
    quando disponível.
3.  **Equipes:** cadastro padronizado das equipes participantes.
4.  **Participações:** estatísticas consolidadas por equipe.

A extração automatizada pode ser realizada com Python, por meio de
requisições e interpretação do conteúdo HTML. Os dados são organizados
em estruturas tabulares para conferência e exportação em CSV.

## 4. Conferência e tratamento

Após a extração, os registros são conferidos manualmente para
identificar:

-   Partidas ausentes ou duplicadas;
-   Equipes ou placares incorretos;
-   Gols associados à partida errada;
-   Inconsistências nos nomes de atletas e equipes;
-   Minutagem ou classificação do gol que precise de correção;
-   Informações ausentes na fonte.

Correções relevantes devem ser documentadas, indicando o campo alterado
e a fonte utilizada para a conferência.

## 5. Regras de contagem

-   Cada partida possui um identificador único (`id_partida`).
-   Cada gol possui um identificador único (`id_gol`) e está associado à
    partida correspondente.
-   Gols marcados e sofridos por equipe são calculados a partir dos
    placares.
-   Vitórias, empates e derrotas consideram o resultado no tempo
    regulamentar.
-   Na final entre Cruzeiro e Atlético, o placar de 1 a 1 é
    contabilizado como empate. A disputa por pênaltis, vencida pelo
    Cruzeiro por 4 a 2, é tratada separadamente.
-   Minutos de acréscimo seguem a convenção numérica adotada na base.

## 6. Indicadores

Entre os indicadores calculados estão:

-   Total de partidas e gols;
-   Média de gols por partida;
-   Gols marcados e sofridos por equipe;
-   Artilharia e número de atletas goleadoras por equipe;
-   Distribuição dos gols por faixa de minutagem;
-   Jogos sem sofrer gols;
-   Proporção de partidas empatadas.

Os indicadores são descritivos. Um número isolado não representa, por si
só, todo o desempenho de uma equipe.

## 7. Limitações

A análise depende da disponibilidade e consistência das fontes
consultadas. Informações não disponibilizadas não devem ser inferidas.
Divergências entre fontes devem ser registradas e verificadas antes da
publicação de conclusões.

## 8. Reprodutibilidade e atualização

Os notebooks e arquivos CSV devem permitir que outras pessoas
compreendam as etapas do trabalho. Mudanças na estrutura dos arquivos ou
nos critérios de tratamento devem ser refletidas neste documento e no
dicionário de dados.

