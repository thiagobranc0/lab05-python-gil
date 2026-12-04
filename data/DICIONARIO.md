# Dicionário de dados

Todos os arquivos de `data/` são gravados pelo workflow [`benchmark.yml`](../.github/workflows/benchmark.yml);
nenhum é editado à mão. Cada coleta tem um identificador `AAAAMMDD-HHMM_<modo>_<id da execução no GitHub>`.

| Onde | O que é |
|---|---|
| `data/raw/<execução>/bloco-N/` | o que um runner produziu, sem nenhum tratamento |
| `data/processed/<execução>/` | os blocos consolidados (`st.csv`, `mt.csv`, `ambiente.csv`) + metadados e validação |
| `data/execucoes.csv` | índice de todas as coletas e do resultado da validação |
| tag `dataset-<execução>` | versão congelada do repositório com os dados de uma coleta completa validada |

Coletas do estudo: principal `20261120-2001_completo_44807518024` (tag `dataset-20261120-2001_completo_44807518024`)
e replicação `20261204-1930_completo_47408984534` (tag `dataset-20261204-1930_completo_47408984534`). Detalhes
das execuções em [`DIARIO.md`](DIARIO.md).

## `processed/<execução>/st.csv`: uma thread (pyperformance)

Uma linha por **valor** medido pelo `pyperf`. Na coleta principal: 79.200 linhas
(10 blocos × 6 interpretadores × 22 benchmarks × 60 valores).

| Coluna | Tipo | Escala | Descrição |
|---|---|---|---|
| `bloco` | inteiro | nominal | nº do bloco (runner), 1 a N |
| `interp` | texto | nominal | interpretador: `3.13`, `3.13t`, `3.14`, `3.14t`, `3.15`, `3.15t` (`t` = free-threaded) |
| `versao` | texto | ordinal | série do CPython: `3.13`, `3.14`, `3.15` |
| `compilacao` | texto | nominal | `padrao` (com GIL) ou `free-threaded` (sem GIL) |
| `ordem_interp` | inteiro | ordinal | posição sorteada do interpretador dentro do bloco (0 = primeiro a rodar) |
| `benchmark` | texto | nominal | nome do resultado do `pyperformance` (os 20 benchmarks geram 22 resultados: o `deepcopy` gera também `deepcopy_memo` e `deepcopy_reduce`) |
| `valor_idx` | inteiro | ordinal | índice do valor dentro do benchmark (o `pyperf` roda vários processos e vários valores por processo, já sem o aquecimento) |
| `tempo_s` | real | razão | tempo de uma execução do laço do benchmark, em segundos |

Na análise, o tempo de um benchmark num bloco é a **mediana** dos seus valores (`src/analise.py`).

## `processed/<execução>/mt.csv`: várias threads (cargas próprias)

Uma linha por **execução** de uma carga. Na coleta principal: 7.200 linhas
(10 blocos × 6 interpretadores × 4 cargas × 3 níveis de threads × 10 repetições).

| Coluna | Tipo | Escala | Descrição |
|---|---|---|---|
| `bloco`, `interp`, `versao`, `compilacao` | | | como em `st.csv` |
| `ordem` | inteiro | ordinal | posição sorteada desta execução dentro do bloco |
| `carga` | texto | nominal | `cpu_puro`, `json` (cópia do documento por thread), `json_compartilhado` (mesmo objeto para todas as threads) ou `hash_controle` (controle: o `hashlib` libera a GIL) |
| `threads` | inteiro | razão (tratada como fator) | 1, 2 ou 4 |
| `repeticao` | inteiro | ordinal | nº da repetição da combinação (0 a 9) |
| `escala` | real | razão | fração do trabalho total (1,0 nas coletas do estudo) |
| `unidades` | inteiro | razão | quantidade total de trabalho, dividida igualmente entre as threads (escala forte) |
| `tempo_s` | real | razão | tempo de relógio da largada (barreira) até a última thread terminar, em segundos |
| `checksum` | inteiro | nominal | resultado do trabalho; tem de ser igual em todos os interpretadores para a mesma carga (a validação confere) |
| `rss_mb` | real | razão | pico de memória residente do processo (`ru_maxrss`), em MiB |
| `gil_ativa` | lógico | nominal | se a GIL estava ativa durante a execução (`sys._is_gil_enabled()`) |
| `erro` | texto | nominal | mensagem de erro; vazio quando a execução deu certo |
| `timestamp_utc` | data e hora | intervalar | fim da execução, em UTC |

## `processed/<execução>/ambiente.csv`: um runner por linha

| Coluna | Descrição |
|---|---|
| `bloco`, `modo` | nº do bloco e modo da coleta (`teste`, `piloto`, `completo`) |
| `inicio_utc`, `fim_utc`, `duracao_min` | início, fim e duração do bloco |
| `cpu_modelo`, `n_cpus` | modelo da CPU e nº de vCPUs do runner |
| `threads_por_nucleo`, `nucleos_por_soquete`, `soquetes` | topologia da CPU (`lscpu`); nos runners: 2 núcleos físicos × 2 threads |
| `mem_gb` | memória total, em GB |
| `sistema`, `kernel` | sistema operacional e versão do kernel |
| `runner_nome`, `runner_imagem`, `runner_imagem_versao` | identificação do runner e da imagem do GitHub Actions |
| `python_hospedeiro` | Python que executa o harness (não é medido) |
| `versao_<interp>` | versão exata de cada interpretador medido (ex.: `versao_3.14t` = `3.14.10`) |
| `gil_<interp>` | se a GIL estava ativa naquele interpretador |

O `ambiente.json` de cada bloco (em `raw/`) tem ainda o caminho, o `sys.version` completo (com o compilador) e as
opções de compilação (`config_args`) de cada interpretador.

## Outros arquivos

| Arquivo | Conteúdo |
|---|---|
| `processed/<execução>/execucao.json` | identificador, modo e blocos que entregaram resultado |
| `processed/<execução>/validacao.json` | resultado da validação automática: `status` (`ok` ou `falha`), listas de `erros`, `avisos` e `infos`, e benchmarks a excluir |
| `processed/<execução>/VALIDACAO.md` | o mesmo relatório, legível |
| `raw/<execução>/bloco-N/log.txt` | log do bloco; `pyperformance_<interp>.log`: saída do `pyperformance` |
| `execucoes.csv` | `execucao`, `modo`, `status`, `blocos`, `erros`, `avisos`, `validado_utc` de cada coleta |
