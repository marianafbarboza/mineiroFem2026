# Dicionário de dados

Este documento descreve a estrutura das tabelas utilizadas no projeto.
Os nomes dos campos devem ser conferidos com os CSVs finais antes da
publicação.

## `partidas.csv`

Uma linha por partida.

  Campo              Descrição
  ------------------ -------------------------------------
  `id_partida`       Identificador único da partida
  `mandante`         Equipe mandante
  `gols_mandante`    Gols marcados pela equipe mandante
  `gols_visitante`   Gols marcados pela equipe visitante
  `visitante`        Equipe visitante

A tabela de trabalho também contempla informações como fase, data e
horário. Os nomes exatos desses campos devem ser confirmados no arquivo
final.

## `gols.csv`

Uma linha por gol registrado.

  Campo          Descrição
  -------------- ------------------------------------------------
  `id_gol`       Identificador único do gol
  `id_partida`   Identificador da partida relacionada
  `equipe`       Equipe responsável pelo gol
  `lado`         Lado da partida associado ao registro
  `n_atleta`     Número da atleta, quando disponível
  `atleta`       Nome da atleta que marcou
  `minuto`       Minuto em que o gol foi marcado
  `tipo`         Tipo ou classificação do gol, conforme a fonte

O campo `id_partida` relaciona os registros de gols à tabela `partidas`.

## `equipes.csv`

Cadastro das equipes participantes. A finalidade é padronizar os nomes
utilizados nas demais tabelas. Os campos definitivos devem ser descritos
após a conferência do CSV final.

## `participacoes.csv`

Uma linha por equipe, com estatísticas consolidadas na competição.

  Campo               Descrição
  ------------------- ------------------------------------------
  `id_participacao`   Identificador do registro
  `equipe`            Nome da equipe
  `jogos`             Partidas disputadas
  `vitorias`          Vitórias
  `empates`           Empates
  `derrotas`          Derrotas
  `gols_pro`          Gols marcados
  `gols_contra`       Gols sofridos
  `saldo`             Diferença entre gols marcados e sofridos

## Relacionamentos

-   `partidas` e `gols` se relacionam por `id_partida`.
-   `equipes` é a referência para padronização dos nomes das equipes.
-   `participacoes` consolida os resultados por equipe.

## Convenções

-   Os nomes das equipes devem ser padronizados em todos os arquivos.
-   Os minutos de acréscimo são registrados como valores numéricos
    consolidados quando aplicável (por exemplo, 92).
-   O placar da disputa por pênaltis da final deve permanecer separado
    do resultado do tempo regulamentar.
-   Informações ausentes não devem ser preenchidas por suposição.

