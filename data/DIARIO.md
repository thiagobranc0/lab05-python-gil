# Diário de execuções

Registro de todas as coletas disparadas no GitHub Actions e de toda mudança no harness. Os dados de cada coleta
estão em `data/raw/<execução>/` e `data/processed/<execução>/`; o significado das colunas, em
[`DICIONARIO.md`](DICIONARIO.md).

| Data (UTC) | Execução | Modo · blocos | Resultado | Observação |
|---|---|---|---|---|
| 20/11/2026 17:41 | [44785723278](https://github.com/thiagobranc0/lab05-python-gil/actions/runs/44785723278) | piloto · 2 | ❌ falhou na instalação (49 s) | a action `astral-sh/setup-uv@v10` não existia como tag curta; corrigido para `v10.4.0` e a etapa de issue passou a rodar mesmo após falha (PR #23). Nenhum dado gerado |
| 20/11/2026 17:58 | [`20261120-1758_piloto_44788346764`](https://github.com/thiagobranc0/lab05-python-gil/actions/runs/44788346764) | piloto · 2 | ✅ validação ok, 0 erros e 0 avisos | ~21 min por bloco; CV mediano 1,5 % (uma thread) e 0,6 % (com threads); revelou que a carga `json` misturava vazão e disputa pelo mesmo objeto |
| 20/11/2026 | – | mudança no harness | – | `json` passa a usar cópia por thread, nova carga `json_compartilhado`, topologia da CPU registrada; coleta completa dimensionada em 10 blocos (commit a7ec5a4, `bench/DESENHO.md`) |
| 20/11/2026 20:01 | [`20261120-2001_completo_44807518024`](https://github.com/thiagobranc0/lab05-python-gil/actions/runs/44807518024) | completo · 10 | ✅ validação ok, 0 erros e 1 aviso (3 modelos de CPU) | **coleta principal**, analisada no README; 46 a 60 min por bloco; tag `dataset-20261120-2001_completo_44807518024` |
| 20/11/2026 | – | mudança na análise | – | ANOVA exploratória com interação tripla; execução principal fixada em `bench/config.py`; seção de replicação no README. O harness não mudou |
| 04/12/2026 19:30 | [`20261204-1930_completo_47408984534`](https://github.com/thiagobranc0/lab05-python-gil/actions/runs/47408984534) | completo · 10 | ✅ validação ok, 0 erros e 1 aviso (4 modelos de CPU, dois Intel Xeon) | **replicação** (#13), mesmo código de coleta da principal; 53 a 60 min por bloco; CV mediano 1,4 % e 0,8 %; 7.200 de 7.200 execuções válidas; as 17 decisões se mantiveram; tag `dataset-20261204-1930_completo_47408984534` |

## Conferências feitas em todas as coletas válidas

- Os 6 interpretadores nas versões finais esperadas (3.13.18, 3.14.10, 3.15.2), com a GIL no estado certo.
- As opções de compilação (`config_args`) são idênticas em todos os blocos.
- Mesmo checksum em todos os interpretadores para cada carga; nenhuma execução com erro.
