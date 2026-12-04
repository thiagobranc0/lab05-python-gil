<!-- ESTE É O MODELO DO README. Edite aqui, não no README.md (ele é gerado por `python build.py`).
     Os trechos entre chaves duplas são preenchidos automaticamente com tabelas e gráficos. -->

# CPython com e sem GIL: as versões novas cumprem o que prometem?

Laboratório 05 · Experimento em software real · Laboratório de Experimentação de Software · Engenharia de Software · PUC Minas · 2026/2

- **Integrantes:** Bruna ([@Brunamark](https://github.com/Brunamark)) · planejamento e método; Thiago ([@thiagobranc0](https://github.com/thiagobranc0)) · instrumentação e operação; Pedro ([@pedrrr](https://github.com/pedrrr)) · análise e impacto
- **Repositório:** https://github.com/thiagobranc0/lab05-python-gil
- **GitHub Projects:** https://github.com/users/thiagobranc0/projects/2
- **Como o experimento roda:** [`bench/DESENHO.md`](bench/DESENHO.md) · **Dados:** [`data/DICIONARIO.md`](data/DICIONARIO.md) e [`data/DIARIO.md`](data/DIARIO.md) · **Guia de defesa:** [`docs/DEFESA.md`](docs/DEFESA.md)

> Este README é gerado por código (`python build.py`) a partir de [`docs/README.base.md`](docs/README.base.md) e
> dos dados. A coleta, a validação e a geração rodam sozinhas no GitHub Actions
> ([coleta](.github/workflows/benchmark.yml), [README](.github/workflows/readme.yml)); não há etapa manual.

## Resumo

Medimos o CPython 3.13, 3.14 e 3.15, cada um com e sem GIL, num experimento controlado em 10 runners do GitHub
Actions, repetido em outro dia (replicação). **As versões novas são mais rápidas**: a 3.14 é 16 % e a 3.15 é 20 %
mais rápida que a 3.13 em código de uma thread. **Tirar a GIL ficou bem mais barato**: o custo em uma thread caiu de
33 % (3.13t) para cerca de 11 % (3.14t e 3.15t), dentro do limite de 15 % que a PEP 779 exige. **Sem GIL, threads
dão paralelismo de verdade** (cerca de 2× com 4 threads em CPU, nestes runners de 2 núcleos físicos), e o controle
que já libera a GIL escala igual nas duas compilações, como previsto. Achado não anunciado: **na 3.15t, threads
que usam o mesmo objeto não ganham nada**, enquanto a 3.13t e a 3.14t escalam.

## 1. O software

O **CPython** é a implementação de referência da linguagem Python, mantida pela Python Software Foundation.

| Critério | Evidência | Fonte |
|---|---|---|
| Real | O glossário oficial define o CPython como "a implementação canônica da linguagem Python, como distribuída em python.org"; é a base da qual saem as versões 3.13, 3.14 e 3.15 analisadas aqui. A PEP 703 (GIL opcional) e a PEP 779 (free-threading com suporte oficial) são mudanças feitas no próprio CPython e aceitas pelo Steering Council. | [Glossário da documentação do Python](https://docs.python.org/3/glossary.html) · [PEP 703](https://peps.python.org/pep-0703/) · [PEP 779](https://peps.python.org/pep-0779/) (acesso em 21/11/2026) |
| Em operação | Versões mantidas em 21/11/2026: **3.15** e **3.14** (bugfix) e **3.13** (security); fim de suporte previsto para 10/2031, 10/2030 e 10/2029. Última versão de cada série: 3.15.2, 3.14.10 e 3.13.18, todas lançadas em 25/10/2026 (3.15.0 saiu em 09/10/2026; 3.14.0 em 07/10/2025; 3.13.0 em 07/10/2024). | [devguide.python.org/versions](https://devguide.python.org/versions/) · [python.org/downloads](https://www.python.org/downloads/) (acesso em 21/11/2026) |
| Alto impacto · popularidade | **TIOBE, novembro/2026:** Python em 1º lugar, com 20,86 % (C: 11,48 %; Java: 8,89 %). **Stack Overflow Developer Survey 2026** (mais de 30 mil respondentes): Python usado por 58 %, empatado com SQL e HTML/CSS; JavaScript lidera com 62 %. | [TIOBE Index, nov/2026 (TechRepublic, 09/11/2026)](https://www.techrepublic.com/article/news-tiobe-november-2026-java-overtakes-cpp/) · [Stack Overflow, resultados de 2026](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/) (acesso em 21/11/2026) |
| Alto impacto · distribuição | **PyPI:** 2,56 trilhões de requisições e 1,92 EB transferidos em 2025; mais de 130 mil projetos novos e 3,9 milhões de arquivos publicados no ano. **Uso das versões estudadas:** o `pip` teve 610,5 milhões de downloads nos 30 dias até 03/12/2026; desses, 10,5 % vieram do Python 3.13, 9,4 % do 3.14 e 2,1 % do 3.15 (22,0 % somados; a versão mais usada é a 3.12, com 30,9 %). | [PyPI in 2025: A Year in Review](https://blog.pypi.org/posts/2025-12-31-pypi-2025-in-review) (acesso em 21/11/2026) · [pypistats.org/packages/pip](https://pypistats.org/packages/pip) (acesso em 04/12/2026) |
| Alto impacto · nuvem | **AWS Lambda:** runtimes `python3.13`, `python3.14` e `python3.15` listados, com depreciação prevista para 30/06/2029. **Google Cloud Functions:** `python313` (depreciação 10/10/2029) e `python314` (10/10/2030); 3.15 em preview. **Azure Functions:** 3.13 e 3.14 em GA (fim de suporte previsto para 10/2029 e 04/2029); 3.15 em preview. | [AWS Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html) · [Google Cloud Functions, suporte de runtime](https://docs.cloud.google.com/functions/docs/runtime-support) · [Azure Functions, linguagens suportadas](https://learn.microsoft.com/azure/azure-functions/supported-languages) (acesso em 21/11/2026) |

### Contexto: ganhos anunciados e a GIL

- **Faster CPython:** projeto que busca acelerar o interpretador a cada versão. Em 2025 a equipe perdeu seu principal patrocinador e o JIT passou a ser mantido pela comunidade; as metas de 5 % (3.15) e 10 % (3.16) de ganho no JIT foram atingidas cedo no caso da 3.15. Números preliminares do JIT da 3.15 (17/03/2026): cerca de 11 a 12 % mais rápido que o interpretador com tail calls em macOS AArch64 e cerca de 5 a 6 % mais rápido que o interpretador padrão em x86-64 Linux (média geométrica), com benchmarks individuais entre 20 % mais lentos e mais de 100 % mais rápidos. [Python Insider: JIT da 3.15 de volta ao rumo](https://blog.python.org/2026/03/jit-on-track/) (acesso em 21/11/2026).
- **Python 3.14:** o interpretador com tail calls é anunciado como 3 a 5 % mais rápido (média geométrica do pyperformance, opt-in e com Clang 19 ou mais novo). [What's New in Python 3.14](https://docs.python.org/3.14/whatsnew/3.14.html) (acesso em 21/11/2026).
- **PEP 703 (GIL opcional):** aceita pelo Steering Council, status Final, alvo 3.13. Declara sobrecarga de 5 a 6 % em uma thread (pyperformance 1.0.6) e não traz medida de memória. [PEP 703](https://peps.python.org/pep-0703/) (acesso em 21/11/2026).
- **PEP 779 (free-threading com suporte oficial):** status Final, resolvida em 16/06/2025, alvo 3.14. Critérios para sair de "experimental": no máximo 15 % mais lento e 20 % mais memória que a compilação com GIL, pelo pyperformance. A 3.14 documenta a sobrecarga em uma thread em cerca de 5 a 10 %. A decisão de tornar o free-threaded o padrão fica para uma PEP futura. [PEP 779](https://peps.python.org/pep-0779/) · [What's New in Python 3.14](https://docs.python.org/3.14/whatsnew/3.14.html) (acesso em 21/11/2026).

Esses números anunciados são o que as perguntas Q1 a Q4 confrontam com a medição (seção 6, anunciado × medido).

## 2. Pergunta, GQM e hipóteses

### 2.1 Pergunta de pesquisa e objetivo (template de Basili)

**Pergunta principal:** As versões recentes do CPython e a compilação sem GIL (free-threaded) entregam os ganhos de
desempenho anunciados, e a que custo para o código de uma thread só?

**Objetivo (GQM, template de Basili):**

> **Analisar** as versões 3.13, 3.14 e 3.15 do CPython, cada uma na compilação padrão (com GIL) e na free-threaded (sem GIL),
> **com o propósito de** avaliar (comparar versões e compilações),
> **com respeito a** desempenho (tempo de execução com uma thread e escalonamento com 1, 2 e 4 threads) e consumo de memória (pico de RSS),
> **do ponto de vista de** quem mantém ou opera aplicações Python e decide se atualiza a versão ou adota o free-threading,
> **no contexto de** runners do GitHub Actions (Linux x86-64, 4 vCPUs), com 20 benchmarks em Python puro do `pyperformance` 1.14.0 (22 resultados) e 4 cargas próprias com threads.

### 2.2 Questões (Q) e métricas (M) do GQM

| Questão | Métricas |
|---|---|
| **Q1** · Cada versão nova é mais rápida que a anterior em código de uma thread? | **M1** tempo por benchmark (s, mediana do `pyperf` no bloco); **M2** speedup entre versões (razão de tempos) e sua média geométrica, com IC 95 % |
| **Q2** · Quanto a compilação sem GIL custa em código de uma thread? | **M3** razão de tempo free-threaded ÷ padrão, na mesma versão (overhead % = razão − 1), média geométrica com IC 95 % |
| **Q3** · Quanto a compilação sem GIL ganha em código CPU-bound com várias threads? | **M4** tempo da carga com 1, 2 e 4 threads (s); **M5** speedup com n threads (tempo com 1 thread ÷ tempo com n) e eficiência de escalonamento (speedup ÷ n) |
| **Q4** · Quanto de memória a mais a compilação sem GIL usa? | **M6** pico de RSS do processo (MiB); razão de RSS free-threaded ÷ padrão |

Metas do GQM: **G1** saber se a atualização de versão compensa (Q1); **G2** saber o preço do free-threading em código de uma thread (Q2); **G3** saber o ganho do free-threading com paralelismo (Q3); **G4** saber o custo de memória (Q4).

### 2.3 Hipóteses (H₀/H₁) e direção dos testes

Nível de significância de 0,05, com correção de Holm sobre a família de testes (Q1 a Q3).

| Questão | H₀ | H₁ | Teste e direção |
|---|---|---|---|
| Q1 | o tempo dos benchmarks é o mesmo nas duas versões (média geométrica do speedup = 1) | o tempo muda entre as versões | Wilcoxon pareado por benchmark, **bilateral**; três pares: 3.14 × 3.13, 3.15 × 3.14 e 3.15 × 3.13 |
| Q2 | o tempo é igual com e sem GIL (razão = 1) | o tempo é diferente sem GIL (razão ≠ 1) | Wilcoxon pareado por benchmark, **bilateral**; um teste por versão |
| Q3 | não há interação compilação × threads: mudar o nº de threads tem o mesmo efeito com e sem GIL | há interação compilação × threads | ANOVA fatorial sobre log(tempo), com bloco como fator, uma por carga; o teste F é **não direcional** por natureza |
| Q4 | (descritiva) | (descritiva) | sem teste: reportamos a razão de RSS e a comparamos com o limite de 20 % usado nos critérios da PEP 779 |

**Por que bilateral (Q1 e Q2).** (i) As hipóteses unilaterais seguiriam os anúncios ("mais rápido", "mais lento sem GIL"),
mas o estudo existe justamente para conferir os anúncios; um teste unilateral não consegue detectar o resultado
contrário (uma regressão de desempenho numa versão nova, ou um benchmark que ganha sem GIL). (ii) O teste
bilateral é o mais conservador, e é o implementado em `src/analise.py` (`alternative="two-sided"`). (iii) A direção
não se perde: ela é lida do sinal da diferença, do IC 95 % da razão e do número de benchmarks que melhoram ou pioram. Para
Q3, a pergunta é sobre interação, e interação não tem direção no teste F; o sentido (ganho só sem GIL) é lido nos
speedups. Na Q3, a carga `hash_controle` (o `hashlib` libera a GIL) serve de controle: esperamos **não** rejeitar H₀ nela.

Regra de replicação (definida antes da replicação, em `bench/DESENHO.md`): "conclusão mantida" = mesmo lado do IC 95 % em relação a 1 (Q1, Q2) e mesma decisão com limiar de 1,2× (Q3).

### 2.4 Variáveis

| Tipo | Variável | Níveis / medida |
|---|---|---|
| Independente | Versão do CPython | 3.13.18, 3.14.10, 3.15.2 |
| Independente | Compilação | padrão (com GIL) · free-threaded (sem GIL) |
| Independente | Número de threads (cargas com threads) | 1, 2, 4 |
| Independente | Carga | 20 benchmarks do `pyperformance` (22 resultados; 1 thread); `cpu_puro`, `json`, `json_compartilhado` e `hash_controle` (várias threads) |
| Dependente | Tempo de execução | s |
| Dependente | Speedup (e eficiência de escalonamento) | razão de tempos (e speedup ÷ n) |
| Dependente | Pico de RSS | MiB |
| Controlada | Máquina | cada runner (bloco) mede os 6 interpretadores; a comparação é sempre pareada dentro do bloco |
| Controlada | Cargas e trabalho total | mesmas cargas e mesmo trabalho em todos os interpretadores (conferido por `checksum`) |
| Controlada | Versões do `pyperformance`/`pyperf`, do `uv` e dos interpretadores | fixadas (1.14.0; `uv` 0.13.9; versões esperadas conferidas na validação) |
| Controlada | Compilação dos interpretadores | os 6 com o mesmo compilador e as mesmas otimizações (seção 3.3); conferido no `config_args` de cada bloco |
| Controlada | Ordem de execução | sorteada em cada bloco, com semente fixa (`SEMENTE_BASE` + nº do bloco) |
| Não controlada | Hardware dos runners (CPU, vizinhos) | absorvida pelo fator bloco; vira ameaça à validade (seção 7) |

### 2.5 Entidade, atributo, tipo de medida e escala

| Métrica | Entidade | Atributo | Medida | Escala | Estatísticas permitidas |
|---|---|---|---|---|---|
| M1 tempo por benchmark | produto (o interpretador em execução) | externo (desempenho, depende do ambiente) | direta | razão | média, mediana, razão, média geométrica |
| M2 speedup entre versões | produto | externo | derivada (razão de M1) | razão | média geométrica, IC por bootstrap; **não** média aritmética de razões |
| M3 overhead do free-threaded | produto | externo | derivada (razão de M1; overhead % = razão − 1) | razão | média geométrica, IC por bootstrap |
| M4 tempo com n threads | produto | externo | direta (`time.perf_counter`, da largada em barreira ao fim da última thread) | razão | média, mediana, razão |
| M5 speedup e eficiência | produto | externo | derivada (M4 com 1 thread ÷ M4 com n; eficiência = speedup ÷ n) | razão (eficiência ideal = 1) | média geométrica |
| M6 pico de RSS | produto (processo) e recurso (memória) | externo | direta (`ru_maxrss`) | razão | média, mediana, razão |

A versão do interpretador é de escala **ordinal**, a compilação é **nominal** e o nº de threads, de **razão**
tratado como fator. A média geométrica é a estatística adequada para razões: a média aritmética de speedups é
enviesada (um 2× e um 0,5× "dão" 1,25× em vez de 1×).

### 2.6 Armadilhas de medição (Goodhart, Campbell, McNamara)

| Armadilha | Como aparece neste estudo | O que fazemos |
|---|---|---|
| **Lei de Goodhart** ("quando uma medida vira meta, deixa de ser boa medida") | O `pyperformance` é a suíte que a equipe do Faster CPython usa para guiar e anunciar otimizações; a média geométrica virou o "número de manchete". Ganhos nela podem não valer para o seu código. | Não usar a média geométrica sozinha: mostrar a distribuição por benchmark (G1), o IC 95 % e quantos benchmarks melhoram; incluir cargas próprias fora da suíte. |
| **Lei de Campbell** (um indicador usado para decidir é pressionado e se corrompe) | Um benchmark pode ser ajustado para o que se mede. | Suíte oficial com versão fixada; cargas próprias com propósito declarado e `hash_controle` como controle do instrumento. |
| **Falácia de McNamara** (medir só o que é fácil medir) | Medimos tempo e RSS; ficam de fora compatibilidade com bibliotecas, estabilidade e custo de migração. Usar só Python puro exclui o código com extensões em C, que é a maior parte dos projetos reais. | Declarar que as conclusões são sobre desempenho em Python puro, nestes runners; não afirmar "vale a pena migrar" em geral. |
| Seleção de benchmarks | Os 20 benchmarks foram escolhidos por critério (Python puro, sem extensão de terceiros), e quem otimiza o interpretador também escolhe os que importam. | Critério de inclusão explícito em `bench/config.py`; nenhum benchmark precisou ser excluído (22 resultados completos nos 6 interpretadores). |

### 2.7 Classificação do estudo nas 7 categorias da Aula 8

Versão revisada depois da execução (#19); a versão 1 (#4) foi feita antes da coleta, e o que mudou está na última coluna.

| Categoria | Classificação | Justificativa | Revisão após a execução |
|---|---|---|---|
| Natureza | **Aplicada** | Responde a uma decisão prática (atualizar o CPython? adotar o free-threading?) com um software real, e não constrói teoria nova. | mantida: o resultado virou recomendação de uso (seções 8 e 9) |
| Objetivos | **Explicativa** (com um componente descritivo na Q4) | Busca saber se e quanto cada fator (versão, compilação, threads) muda o desempenho, e testa hipóteses; a Q4 só descreve a magnitude. | mantida; acrescida de uma parte **exploratória** (interação compilação × threads × versão), decidida depois de ver os dados e apresentada como tal |
| Abordagem | **Quantitativa** | Dados numéricos (tempo, speedup, RSS) analisados com estatística inferencial (Wilcoxon, ANOVA, bootstrap). | mantida |
| Procedimentos | **Experimento controlado em laboratório** (fatorial, em blocos) | O grupo manipula os fatores, sorteia a ordem e controla as cargas; roda em runners do GitHub Actions, que fazem o papel de laboratório. Não é estudo observacional nem mineração de repositórios. | mantida; com **replicação** em outro dia e outros runners |
| Tempo | **Transversal** | Cada coleta se concentra em cerca de 1 hora (os 10 blocos em paralelo), numa única versão de patch por série. | mantida: as duas coletas (20/11 e 04/12/2026) medem as mesmas versões; a segunda checa se o resultado se repete, não acompanha a evolução do software |
| Controle | **Alto, com ressalva** | O grupo controla os tratamentos, a ordem, as cargas e a compilação dos interpretadores (mesmo compilador e mesmas otimizações nos 6). Não controla o hardware compartilhado dos runners (CPUs diferentes, vizinhos barulhentos), mitigado com blocos e validação da variabilidade. | reforçada: as coletas mostraram 3 e 4 modelos de CPU (AMD e Intel), absorvidos pelo bloco, e variação mediana entre repetições de 1 a 2 % |
| Nível de evidência | **Alto para "estes runners e estas cargas"; limitado para generalizar** | Experimento controlado, com 10 blocos, replicação e checagem de robustez da ANOVA, está no alto da escala para relações de causa e efeito. A generalização para servidores reais, com mais núcleos e aplicações com extensões em C, é limitada. | mantida; a regressão da 3.15t tem evidência menor (exploratória) |

### 2.8 Plano de análise

| Questão | Unidade de análise | Descritiva | Teste | Tamanho do efeito |
|---|---|---|---|---|
| Q1, Q2 | o **benchmark** (n = 22): mediana dos valores do `pyperf` em cada bloco, média geométrica entre os blocos | speedup e razão de tempo por benchmark (G1, G2) | Wilcoxon pareado bilateral sobre a diferença de log(tempo) | correlação rank-biserial pareada; média geométrica com IC 95 % por bootstrap (5.000 reamostragens dos benchmarks) |
| Q3 | a **execução** (n = 1.800 por carga) | speedup com 1, 2 e 4 threads, relativo à compilação padrão com 1 thread da mesma versão (G3) | ANOVA tipo II sobre log(tempo): compilação × threads + versão + bloco, uma por carga | η² parcial |
| Q4 | a execução | mediana do pico de RSS e razão free-threaded ÷ padrão | – | razão |
| Estabilidade | a célula bloco × interpretador × benchmark (ou carga e threads) | coeficiente de variação entre valores e repetições (G4) | – | – |

Todos os p-valores de Q1 a Q3 entram numa só família com **correção de Holm**. Usamos log(tempo) porque os efeitos
são multiplicativos (um interpretador é "x % mais rápido", não "x segundos"). O teste de Wilcoxon foi escolhido
porque não exige normalidade das diferenças (decisão do Lab04).

Ajustes feitos em relação ao plano original da issue #10, todos registrados em `bench/DESENHO.md`:
(i) o tamanho do efeito do Wilcoxon é a rank-biserial pareada, a versão do delta de Cliff para dados pareados;
(ii) em vez de um modelo misto ou ART ANOVA, a robustez da ANOVA foi checada repetindo o modelo sobre a mediana de
cada célula (seção 5, Q3), com as mesmas decisões; (iii) não fizemos simulação de poder para escolher o número de
blocos, porque o piloto mostrou ruído de 1 a 2 % para efeitos de 10 % ou mais: o número de blocos (10) foi escolhido
para cobrir mais máquinas, não por poder estatístico; (iv) a ANOVA com interação tripla compilação × threads × versão
é **exploratória**, acrescentada depois de ver a coleta principal.

## 3. Desenho e execução

### 3.1 Desenho em uma frase

Experimento controlado, fatorial e em blocos: **6 interpretadores** (3.13, 3.14 e 3.15, cada um com e sem
GIL) rodam os mesmos benchmarks em cada **runner do GitHub Actions** (um bloco), em ordem sorteada;
vários runners em paralelo dão as réplicas. Detalhes em [`bench/DESENHO.md`](bench/DESENHO.md).

### 3.2 Caminhos do estudo

Dos caminhos que o enunciado permite, combinamos dois: **(1) rodar no ambiente do grupo as mesmas versões que rodam
em produção**: as versões finais 3.13.18, 3.14.10 e 3.15.2, nos builds que o `uv` instala; e **(2) comparar com os
ganhos anunciados oficialmente** nas PEPs e nos "What's New" de cada versão (seção 6).

### 3.3 O instrumento: interpretadores, benchmarks e cargas

- **Interpretadores:** instalados pelo `uv` 0.13.9 (builds do projeto python-build-standalone). As opções de
  compilação, registradas em todos os blocos, são **iguais nos 6**: Clang 23.1.3, PGO, LTO, BOLT, mimalloc e frame
  pointers. Diferenças que vêm da própria versão: a 3.14 e a 3.15 usam o **interpretador com tail calls**
  (`--with-tail-call-interp`), que a 3.13 não tem; o **JIT** é compilado nas versões padrão, mas fica **desligado**
  (`--enable-experimental-jit=yes-off`), e por isso não foi medido.
- **Uma thread:** 20 benchmarks em Python puro do `pyperformance` 1.14.0 (22 resultados), no modo padrão do `pyperf`.
- **Várias threads:** 4 cargas próprias com 1, 2 e 4 threads, trabalho total fixo dividido entre as threads
  (escala forte), largada sincronizada por barreira, aquecimento antes de medir e checksum para garantir o mesmo
  trabalho: `cpu_puro` (primos em Python puro), `json` (serializar e ler um documento, uma cópia por thread),
  `json_compartilhado` (o mesmo objeto para todas as threads) e `hash_controle` (SHA-256 com o `hashlib`, que libera
  a GIL: o grupo de controle).
- **Validação automática** em toda coleta: blocos e combinações presentes, versões exatas, estado da GIL, checksum,
  variação entre repetições. Falhou, o workflow abre uma issue.

### 3.4 Piloto e ajustes

O piloto (`20261120-1758_piloto_44788346764`, 2 blocos, `pyperf --fast`, 3 repetições) passou na validação sem erros
nem avisos e serviu para quatro coisas:

1. **Estabilidade:** variação mediana entre valores de 1,5 % (uma thread) e de 0,6 % entre repetições (com threads);
   324 de 324 execuções com threads válidas. Com ruído tão menor que os efeitos, 10 blocos bastam.
2. **Primeiros sinais**, que a coleta completa confirmou na mesma direção: 3.14 e 3.15 mais rápidas que a 3.13
   (1,125× e 1,166× no piloto; 1,163× e 1,201× na coleta principal); custo sem GIL de 38 % na 3.13t e cerca de 10 a
   12 % na 3.14t e na 3.15t.
3. **Correção do instrumento:** a carga `json` original misturava duas coisas, a vazão do JSON e a disputa de várias
   threads pelo mesmo objeto. Na 3.15t ela não escalava. Separamos em `json` (cópia por thread) e
   `json_compartilhado`, **antes** da coleta completa.
4. **Topologia da CPU:** o escalonamento abaixo do ideal de 2 para 4 threads levou a registrar núcleos físicos e
   threads por núcleo: os runners têm 2 núcleos físicos com hyperthreading.

### 3.5 Ética e licenças

- **Sem carga em terceiros:** tudo roda em runners do GitHub Actions do próprio repositório; durante as medições não há
  requisição a nenhum serviço externo (as dependências são baixadas antes, na preparação).
- **Licenças:** o CPython é distribuído sob a Python Software Foundation License Version 2, que concede licença
  não exclusiva e gratuita para reproduzir, analisar, testar e usar o Python
  ([licença do Python](https://docs.python.org/3/license.html)); o `pyperformance` e o `pyperf` são MIT
  ([pyperformance](https://github.com/python/pyperformance/blob/main/COPYING),
  [pyperf](https://github.com/psf/pyperf/blob/main/COPYING)); o `uv` é Apache-2.0 ou MIT e os builds do
  python-build-standalone, MPL-2.0. Nenhuma delas impede rodar e publicar resultados de desempenho
  (acesso em 04/12/2026).
- **Uso razoável do GitHub Actions:** em repositórios públicos, os runners padrão são gratuitos; cada job pode durar
  até 6 horas e a matriz admite até 256 jobs, com até 20 jobs simultâneos no plano gratuito
  ([limites](https://docs.github.com/en/actions/reference/limits),
  [cobrança](https://docs.github.com/en/billing/concepts/product-billing/github-actions), acesso em 04/12/2026).
  Cada coleta completa usa 10 jobs de cerca de 1 hora; o estudo fez três coletas (piloto com 2 jobs, principal e
  replicação), além de uma tentativa de piloto que parou na instalação.
- **Sem dados pessoais:** só cargas sintéticas e os benchmarks do `pyperformance`. Os resultados são publicados com o
  código, para qualquer um reproduzir.

## 4. A execução analisada

|  |  |
|---|---|
| Execução | `20261120-2001_completo_44807518024` |
| Modo | `completo` |
| Blocos (runners) | 10 |
| CPUs | AMD EPYC 7763 64-Core Processor (5 blocos); AMD EPYC 9V74 80-Core Processor (4 blocos); AMD EPYC 9V45 96-Core Processor (1 bloco) |
| vCPUs por runner | 4 |
| Núcleos físicos × threads por núcleo | 2 × 2 |
| Interpretadores | 3.13 = 3.13.18; 3.13t = 3.13.18; 3.14 = 3.14.10; 3.14t = 3.14.10; 3.15 = 3.15.2; 3.15t = 3.15.2 |
| Início (UTC) | 2026-11-20T20:01:42+00:00 |
| Duração dos blocos | 46–60 min |
| Validação automática | ✅ OK · [relatório](data/processed/20261120-2001_completo_44807518024/VALIDACAO.md) · 1 aviso(s) |

## 5. Resultados

### Q1 · Cada versão nova é mais rápida? (uma thread)

![G1](images/g1_speedup_versoes.png)

| Comparação | Speedup (média geométrica) | IC 95% | Benchmarks mais rápidos |
|---|---|---|---|
| 3.14 × 3.13 | 1,163× | 1,107 – 1,227 | 21 de 22 |
| 3.15 × 3.13 | 1,201× | 1,146 – 1,264 | 22 de 22 |

<details><summary>Speedup por benchmark</summary>

| Benchmark | 3.14 ÷ 3.13 | 3.15 ÷ 3.13 |
|---|---|---|
| chaos | 1,158 | 1,179 |
| comprehensions | 1,092 | 1,156 |
| coroutines | 1,048 | 1,105 |
| deepcopy | 1,492 | 1,621 |
| deepcopy_memo | 1,488 | 1,436 |
| deepcopy_reduce | 1,284 | 1,348 |
| deltablue | 1,270 | 1,244 |
| fannkuch | 1,067 | 1,111 |
| float | 1,157 | 1,154 |
| generators | 1,117 | 1,138 |
| go | 1,521 | 1,547 |
| hexiom | 1,272 | 1,281 |
| json_dumps | 0,997 | 1,136 |
| json_loads | 1,037 | 1,062 |
| nbody | 1,140 | 1,190 |
| nqueens | 1,037 | 1,106 |
| pickle_pure_python | 1,063 | 1,060 |
| pidigits | 1,004 | 1,010 |
| raytrace | 1,093 | 1,135 |
| regex_compile | 1,113 | 1,121 |
| richards | 1,261 | 1,240 |
| spectral_norm | 1,084 | 1,239 |

</details>

**Interpretação.** Rejeitamos H₀: em código de uma thread, as versões novas são mais rápidas que a 3.13. A 3.14
é 1,163× mais rápida (IC 95 % 1,107 – 1,227; 21 de 22 benchmarks) e a 3.15, 1,201× (IC 1,146 – 1,264; 22 de 22),
com efeito quase máximo (rank-biserial −0,99 e −1,00; p Holm < 0,001). Da 3.14 para a 3.15 o ganho é menor, mas
consistente (p Holm = 0,003; rank-biserial −0,75). O ganho não é uniforme: vai de quase zero (`pidigits`, que passa
o tempo em aritmética de inteiros grandes, em C) a cerca de 50 % (`deepcopy`, `go`); por isso a média geométrica
vem sempre acompanhada da distribuição no G1.

### Q2 · Quanto custa tirar a GIL? (uma thread)

![G2](images/g2_custo_free_threaded.png)

| Comparação | Razão de tempo (média geométrica) | IC 95% | Custo | Benchmarks mais lentos sem GIL |
|---|---|---|---|---|
| 3.13t ÷ 3.13 | 1,334× | 1,247 – 1,424 | 33,4 % | 21 de 22 |
| 3.14t ÷ 3.14 | 1,105× | 1,067 – 1,140 | 10,5 % | 19 de 22 |
| 3.15t ÷ 3.15 | 1,114× | 1,084 – 1,144 | 11,4 % | 20 de 22 |

**Interpretação.** Rejeitamos H₀ nas três versões: sem GIL, o código de uma thread fica mais lento (p Holm < 0,001;
rank-biserial 0,89 a 0,99). O custo caiu de 33,4 % na 3.13t para 10,5 % na 3.14t e 11,4 % na 3.15t. Os ICs da
3.14t e da 3.15t se sobrepõem, então não dá para dizer que a 3.15t piorou em relação à 3.14t. A queda coincide com a
3.14, versão em que o free-threading passou a ser suportado oficialmente (PEP 779) e em que o interpretador
especializado (PEP 659) passou a funcionar também sem GIL.

### Q3 · Sem GIL, mais threads = mais rápido?

![G3](images/g3_escalonamento.png)

Speedup com 4 threads, relativo à compilação padrão com 1 thread da mesma versão:

| Carga | Versão | Padrão (com GIL) | Free-threaded (sem GIL) |
|---|---|---|---|
| CPU em Python puro | 3.13 | 0,98× | 2,03× |
| CPU em Python puro | 3.14 | 0,98× | 2,06× |
| CPU em Python puro | 3.15 | 0,99× | 1,95× |
| hashlib (controle) | 3.13 | 3,73× | 3,72× |
| hashlib (controle) | 3.14 | 3,74× | 3,73× |
| hashlib (controle) | 3.15 | 3,74× | 3,72× |
| JSON (cópia por thread) | 3.13 | 0,98× | 1,92× |
| JSON (cópia por thread) | 3.14 | 0,98× | 1,94× |
| JSON (cópia por thread) | 3.15 | 0,98× | 1,95× |
| JSON (objeto compartilhado) | 3.13 | 0,98× | 1,83× |
| JSON (objeto compartilhado) | 3.14 | 0,98× | 1,90× |
| JSON (objeto compartilhado) | 3.15 | 0,97× | 0,96× |

ANOVA fatorial sobre log(tempo), uma por carga (modelo planejado: compilação × threads + versão + bloco). A última linha de cada carga vem de um segundo modelo, **exploratório**, com a interação tripla compilação × threads × versão: ela testa se o ganho com threads sem GIL muda entre as versões.

| Carga | Efeito | F | p | η² parcial |
|---|---|---|---|---|
| CPU em Python puro | compilação | 42.023,0 | < 0,001 | 0,959 |
| CPU em Python puro | threads | 18.161,8 | < 0,001 | 0,953 |
| CPU em Python puro | compilação × threads | 19.803,2 | < 0,001 | 0,957 |
| CPU em Python puro | compilação × threads × versão (exploratória) | 9,2 | < 0,001 | 0,020 |
| hashlib (controle) | compilação | 0,6 | 0,448 | 0,000 |
| hashlib (controle) | threads | 187.230,0 | < 0,001 | 0,995 |
| hashlib (controle) | compilação × threads | 1,0 | 0,355 | 0,001 |
| hashlib (controle) | compilação × threads × versão (exploratória) | 0,1 | 0,993 | 0,000 |
| JSON (cópia por thread) | compilação | 111.071,3 | < 0,001 | 0,984 |
| JSON (cópia por thread) | threads | 45.197,8 | < 0,001 | 0,981 |
| JSON (cópia por thread) | compilação × threads | 51.320,8 | < 0,001 | 0,983 |
| JSON (cópia por thread) | compilação × threads × versão (exploratória) | 8,4 | < 0,001 | 0,019 |
| JSON (objeto compartilhado) | compilação | 1.171,1 | < 0,001 | 0,396 |
| JSON (objeto compartilhado) | threads | 609,6 | < 0,001 | 0,406 |
| JSON (objeto compartilhado) | compilação × threads | 740,2 | < 0,001 | 0,454 |
| JSON (objeto compartilhado) | compilação × threads × versão (exploratória) | 2.472,5 | < 0,001 | 0,848 |

**Interpretação.** Rejeitamos H₀ nas três cargas em Python: o efeito de ter mais threads depende da compilação
(interação compilação × threads com p Holm < 0,001 e η² parcial de 0,45 a 0,98). Com GIL, 4 threads não ajudam
(0,97× a 0,99×); sem GIL, dão cerca de 2× na CPU em Python puro e no JSON com cópia por thread, nestes runners de
2 núcleos físicos com hyperthreading. O controle `hashlib`, que já libera a GIL, escala 3,7× nas duas compilações e
não tem interação (p Holm = 0,710): o instrumento mede o efeito da GIL, e não outra diferença entre as compilações.
Exploratório: com objeto compartilhado, a 3.13t e a 3.14t escalam (1,83× e 1,90× com 4 threads), mas a 3.15t não
(0,96×). É um achado a confirmar, não uma hipótese testada.

**Pressupostos da ANOVA.** Os resíduos têm caudas pesadas e variância desigual entre as células (curtose de 17 a 34
nas cargas `cpu_puro`, `json` e `hash_controle`; teste de Levene sobre os resíduos com p < 0,05 nas quatro cargas), e
as 10 repetições de um mesmo bloco não são independentes entre si. Por isso refizemos o modelo planejado sobre a
mediana de cada célula (bloco × versão × compilação × threads; n = 180 por carga): as decisões sobre a interação
compilação × threads não mudam (p < 0,001 nas três cargas em Python; p = 0,93 no controle). Na interação tripla
exploratória, só o `json_compartilhado` continua forte (η² parcial 0,96); no `cpu_puro` ela deixa de ser
significativa (p = 0,11) e no `json` fica fraca (p = 0,01). Ou seja, a única diferença entre versões que resiste à
checagem é a regressão da 3.15t com objeto compartilhado.

### Q4 · Memória

| Carga | Threads | Pico de RSS padrão (MiB) | Pico de RSS sem GIL (MiB) | Razão (média geométrica) |
|---|---|---|---|---|
| CPU em Python puro | 1 | 35,9 | 37,1 | 1,04× |
| CPU em Python puro | 2 | 36,0 | 37,2 | 1,04× |
| CPU em Python puro | 4 | 35,9 | 37,8 | 1,05× |
| hashlib (controle) | 1 | 36,0 | 37,2 | 1,04× |
| hashlib (controle) | 2 | 35,9 | 37,4 | 1,04× |
| hashlib (controle) | 4 | 35,9 | 37,8 | 1,05× |
| JSON (cópia por thread) | 1 | 35,9 | 37,1 | 1,04× |
| JSON (cópia por thread) | 2 | 35,9 | 37,5 | 1,05× |
| JSON (cópia por thread) | 4 | 35,9 | 38,1 | 1,06× |
| JSON (objeto compartilhado) | 1 | 35,9 | 37,1 | 1,04× |
| JSON (objeto compartilhado) | 2 | 35,9 | 37,5 | 1,05× |
| JSON (objeto compartilhado) | 4 | 35,9 | 38,2 | 1,06× |

**Interpretação.** Sem GIL, o pico de memória do processo é 4 % a 6 % maior (cerca de 1 a 2 MiB sobre ~36 MiB) e
cresce um pouco com o número de threads. É uma medida só descritiva, em processos pequenos: não dá para projetar a
diferença para aplicações grandes.

### Testes de hipótese

| Q | Teste | n | Estatística | p | p (Holm) | Tamanho do efeito |
|---|---|---|---|---|---|---|
| Q1 | Wilcoxon pareado: tempo 3.14 × 3.13 (padrão) | 22 | W = 1,0 | < 0,001 | < 0,001 | rank-biserial = -0,99 |
| Q1 | Wilcoxon pareado: tempo 3.15 × 3.14 (padrão) | 22 | W = 31,0 | 0,001 | 0,003 | rank-biserial = -0,75 |
| Q1 | Wilcoxon pareado: tempo 3.15 × 3.13 (padrão) | 22 | W = 0,0 | < 0,001 | < 0,001 | rank-biserial = -1,00 |
| Q2 | Wilcoxon pareado: tempo 3.13t × 3.13 (1 thread) | 22 | W = 1,0 | < 0,001 | < 0,001 | rank-biserial = 0,99 |
| Q2 | Wilcoxon pareado: tempo 3.14t × 3.14 (1 thread) | 22 | W = 14,0 | < 0,001 | < 0,001 | rank-biserial = 0,89 |
| Q2 | Wilcoxon pareado: tempo 3.15t × 3.15 (1 thread) | 22 | W = 3,0 | < 0,001 | < 0,001 | rank-biserial = 0,98 |
| Q3 | ANOVA, interação compilação × threads: cpu_puro | 1800 | F = 19.803,2 | < 0,001 | < 0,001 | η²p = 0,957 |
| Q3 | ANOVA exploratória, interação compilação × threads × versão: cpu_puro | 1800 | F = 9,2 | < 0,001 | < 0,001 | η²p = 0,020 |
| Q3 | ANOVA, interação compilação × threads: hash_controle | 1800 | F = 1,0 | 0,355 | 0,710 | η²p = 0,001 |
| Q3 | ANOVA exploratória, interação compilação × threads × versão: hash_controle | 1800 | F = 0,1 | 0,993 | 0,993 | η²p = 0,000 |
| Q3 | ANOVA, interação compilação × threads: json | 1800 | F = 51.320,8 | < 0,001 | < 0,001 | η²p = 0,983 |
| Q3 | ANOVA exploratória, interação compilação × threads × versão: json | 1800 | F = 8,4 | < 0,001 | < 0,001 | η²p = 0,019 |
| Q3 | ANOVA, interação compilação × threads: json_compartilhado | 1800 | F = 740,2 | < 0,001 | < 0,001 | η²p = 0,454 |
| Q3 | ANOVA exploratória, interação compilação × threads × versão: json_compartilhado | 1800 | F = 2.472,5 | < 0,001 | < 0,001 | η²p = 0,848 |

### Estabilidade das medições

![G4](images/g4_variabilidade.png)

**Interpretação.** A variação entre repetições é pequena (CV mediano de 1,6 % com uma thread e de 1,0 % com threads,
segundo a validação automática), muito menor que os efeitos medidos, de 10 % ou mais. Os runners caíram em 3 modelos
de CPU, mas cada runner mede os 6 interpretadores: essa diferença fica no fator bloco e não enviesa as comparações.

### Replicação

Principal = `20261120-2001_completo_44807518024`; replicação 1 = `20261204-1930_completo_47408984534`. A replicação repete o mesmo desenho em outro horário (outros runners). **A conclusão se mantém** quando a decisão é a mesma na principal e em cada replicação: no Q1 e no Q2, o lado do IC 95 % em relação a 1; no Q3, se sem GIL o speedup com 4 threads é ≥ 1,2× o da compilação padrão ("sem GIL ganha"), ≤ o inverso ("com GIL ganha") ou fica entre os dois ("empate").

**Q1 · speedup sobre a 3.13**

| Comparação | Principal | Replicação 1 | IC 95 % (principal) | Conclusão mantida? |
|---|---|---|---|---|
| 3.14 × 3.13 | 1,163× | 1,157× | acima de 1 | ✅ sim |
| 3.15 × 3.13 | 1,201× | 1,195× | acima de 1 | ✅ sim |

**Q2 · custo sem GIL (uma thread)**

| Comparação | Principal | Replicação 1 | IC 95 % (principal) | Conclusão mantida? |
|---|---|---|---|---|
| 3.13t ÷ 3.13 | 33,4 % | 35,6 % | acima de 1 | ✅ sim |
| 3.14t ÷ 3.14 | 10,5 % | 10,4 % | acima de 1 | ✅ sim |
| 3.15t ÷ 3.15 | 11,4 % | 12,1 % | acima de 1 | ✅ sim |

**Q3 · speedup sem GIL com 4 threads**

| Carga | Versão | Principal | Replicação 1 | Decisão (principal) | Conclusão mantida? |
|---|---|---|---|---|---|
| CPU em Python puro | 3.13 | 2,03× | 1,95× | sem GIL ganha | ✅ sim |
| CPU em Python puro | 3.14 | 2,06× | 2,00× | sem GIL ganha | ✅ sim |
| CPU em Python puro | 3.15 | 1,95× | 1,90× | sem GIL ganha | ✅ sim |
| hashlib (controle) | 3.13 | 3,72× | 3,52× | empate | ✅ sim |
| hashlib (controle) | 3.14 | 3,73× | 3,52× | empate | ✅ sim |
| hashlib (controle) | 3.15 | 3,72× | 3,53× | empate | ✅ sim |
| JSON (cópia por thread) | 3.13 | 1,92× | 1,84× | sem GIL ganha | ✅ sim |
| JSON (cópia por thread) | 3.14 | 1,94× | 1,87× | sem GIL ganha | ✅ sim |
| JSON (cópia por thread) | 3.15 | 1,95× | 1,88× | sem GIL ganha | ✅ sim |
| JSON (objeto compartilhado) | 3.13 | 1,83× | 1,77× | sem GIL ganha | ✅ sim |
| JSON (objeto compartilhado) | 3.14 | 1,90× | 1,83× | sem GIL ganha | ✅ sim |
| JSON (objeto compartilhado) | 3.15 | 0,96× | 0,94× | empate | ✅ sim |

**Interpretação.** A replicação (`20261204-1930_completo_47408984534`, 04/12/2026, 10 blocos, validação ok) rodou
duas semanas depois, em outro lote de runners, que incluiu dois processadores Intel Xeon além dos AMD EPYC. **As 17
decisões se mantiveram**, e os números mudaram pouco: a 3.14 e a 3.15 ficaram 1,157× e 1,195× mais rápidas que a
3.13 (contra 1,163× e 1,201×); o custo sem GIL ficou em 35,6 %, 10,4 % e 12,1 % (contra 33,4 %, 10,5 % e 11,4 %). Os
testes repetem as decisões: Q1 e Q2 com p Holm ≤ 0,006; a interação compilação × threads com p < 0,001 nas três
cargas em Python e sem significância no controle (p = 0,97). A regressão da 3.15t com objeto compartilhado também se
repetiu (0,94× com 4 threads), e a interação tripla exploratória volta a ser forte só nessa carga (η² parcial 0,72;
0,01 ou menos nas outras). O que era exploratório numa coleta foi reproduzido numa segunda.

## 6. Anunciado × medido

| Anúncio oficial | Condições do anúncio | Medido aqui | Veredito |
|---|---|---|---|
| Interpretador com tail calls da 3.14: **3 a 5 %** mais rápido ([What's New 3.14](https://docs.python.org/3.14/whatsnew/3.14.html)) | só o interpretador novo, contra a 3.14 sem ele, Clang 19 | 3.14 × 3.13: **16,3 %** mais rápida (IC 10,7 – 22,7 %), com o interpretador com tail calls ligado no build | comparações diferentes: medimos a versão inteira (tail calls + todas as outras mudanças da 3.14), não só o interpretador. O ganho anunciado cabe com folga no medido |
| JIT da 3.15: **7 a 8 %** em x86-64 Linux ([What's New 3.15](https://docs.python.org/3.15/whatsnew/3.15.html)) | JIT experimental, ligado explicitamente | não medido: nos builds usados o JIT vem desligado; sem JIT, a 3.15 é cerca de 3 % mais rápida que a 3.14 | fora do escopo; os ganhos da 3.15 que medimos não vêm do JIT |
| PEP 703: sobrecarga de **5 a 6 %** em uma thread ([PEP 703](https://peps.python.org/pep-0703/)) | protótipo da PEP, pyperformance 1.0.6 | 3.13t: **33,4 %** (IC 24,7 – 42,4 %) | **não se confirmou na 3.13**, que a própria documentação avisava ter "substantial single-threaded performance hit" ([What's New 3.13](https://docs.python.org/3.13/whatsnew/3.13.html)) |
| 3.14: sobrecarga sem GIL de **5 a 10 %** ([What's New 3.14](https://docs.python.org/3.14/whatsnew/3.14.html)) | depende da plataforma e do compilador | 3.14t: **10,5 %** (IC 6,7 – 14,0 %); 3.15t: 11,4 % (IC 8,4 – 14,4 %) | **compatível**, no limite superior da faixa |
| PEP 779: free-threaded no máximo **15 % mais lento** e com no máximo **20 % mais memória** ([PEP 779](https://peps.python.org/pep-0779/)) | critério para sair de "experimental", medido no pyperformance | 3.14t e 3.15t: 10,5 e 11,4 % (limite superior do IC abaixo de 15 %); memória: +4 a 6 % | **atende** aos dois critérios (memória medida só em processos pequenos) |
| Free-threading permite paralelismo real com threads (motivação da PEP 703) | – | ~2× com 4 threads (2 núcleos físicos); o controle escala igual com e sem GIL | **confirmado**, nos limites destes runners |
| (não anunciado) | – | 3.15t não ganha nada com threads sobre o mesmo objeto (0,96×), enquanto 3.13t e 3.14t escalam | **regressão não anunciada:** o What's New da 3.15 não traz mudança no `json` nem nas travas do free-threading que a explique (acesso em 04/12/2026) |

**Adoção do free-threading.** A comunidade acompanha a compatibilidade dos pacotes com extensões em C em
[py-free-threading.github.io/tracking](https://py-free-threading.github.io/tracking/): na nossa contagem, cerca de
130 dos cerca de 150 pacotes listados já informam a primeira versão com suporte (acesso em 04/12/2026). A 3.15
facilita o caminho, com uma ABI estável para builds sem GIL (PEP 803) e o instalador oficial de macOS trazendo o
free-threading por padrão ([What's New 3.15](https://docs.python.org/3.15/whatsnew/3.15.html)). Na nuvem, o runtime
3.14 do AWS Lambda não permite desligar a GIL (seção 8). **Goodhart:** os números oficiais são médias geométricas do
`pyperformance`, a mesma suíte que guia as otimizações; por isso mostramos a distribuição por benchmark e incluímos
cargas próprias.

## 7. Ameaças à validade

| Tipo | Ameaça | Mitigação ou limitação assumida |
|---|---|---|
| Interna | Runners compartilhados, com CPUs diferentes (3 modelos de AMD EPYC na coleta principal; 4 modelos, dois deles Intel Xeon, na replicação) e vizinhos barulhentos | cada runner mede os 6 interpretadores (bloco) e a comparação é pareada dentro dele; variação mediana entre repetições de 1 a 2 %, conferida pela validação |
| Interna | Ordem de execução (aquecimento da máquina, vizinho que chega depois) | ordem sorteada em cada bloco, com semente registrada |
| Interna | Aquecimento do interpretador e frequência variável da CPU | o `pyperf` descarta o aquecimento e roda vários processos; as cargas com threads têm aquecimento antes de medir; a frequência não é controlável num runner e fica no ruído medido |
| Interna | Diferença de compilação entre os interpretadores, em vez de diferença de versão ou de GIL | os 6 foram compilados com o mesmo compilador e as mesmas otimizações, conferido no `config_args` de todos os blocos (seção 3.3) |
| Interna | Mudanças no desenho durante o estudo | feitas com o piloto, **antes** da coleta principal, e registradas com o motivo em `bench/DESENHO.md` |
| Construto | Benchmark sintético não é aplicação real; tempo de CPU não é experiência do usuário | suíte oficial + cargas próprias com propósito declarado; conclusões restritas a código CPU-bound em Python puro |
| Construto | "Versão" mede a versão **e** o build: na 3.14 e na 3.15 o build já traz o interpretador com tail calls | medimos o que quem instala pelo `uv` recebe; builds de outras fontes (distribuições Linux, python.org) podem dar números diferentes |
| Construto | A média geométrica esconde regressões individuais | distribuição por benchmark (G1, G2) e contagem de benchmarks que melhoram ou pioram |
| Construto | Pico de RSS de um processo pequeno não é a memória de uma aplicação | Q4 apresentada só como descritiva |
| Externa | 4 vCPUs (2 núcleos físicos com hyperthreading) não são um servidor com dezenas de núcleos | limitação assumida: o ganho sem GIL pode ser outro com mais núcleos físicos, e isso não foi medido |
| Externa | Só Linux x86-64, só Python puro, uma versão de patch por série, JIT desligado | limitação assumida; a regressão da 3.15t pode mudar em versões de patch futuras |
| Conclusão | Muitos testes | correção de Holm sobre a família inteira + tamanho do efeito e IC, não só p-valor |
| Conclusão | Repetições de um mesmo bloco não são independentes; resíduos da ANOVA fora dos pressupostos | ANOVA refeita sobre a mediana de cada célula, com as mesmas decisões (seção 5, Q3) |
| Conclusão | Análise exploratória decidida depois dos dados (interação tripla) | apresentada como exploratória; o modelo planejado foi mantido |
| Conclusão | Resultado de um dia e de um lote de runners | replicação completa em outro dia, com regra de "conclusão mantida" definida antes |

## 8. Impacto

**Atualizar de versão (código de uma thread).** Numa função serverless, o custo de execução é proporcional à
duração: o AWS Lambda cobra US$ 0,0000166667 por GB-s (x86, US East · N. Virginia), mais US$ 0,20 por milhão de
requisições ([preços do AWS Lambda](https://aws.amazon.com/lambda/pricing/), acesso em 22/11/2026). Com o speedup
medido no Q1, passar da 3.13 para a 3.14 reduz a duração em 14,0 % (IC 95 %: 9,7 % a 18,5 %), e para a 3.15, em
16,7 % (12,7 % a 20,9 %). Exemplo: uma função de 512 MB que roda 1 s por chamada, 10 milhões de vezes por mês, gasta
cerca de US$ 83,33 de execução na 3.13; na 3.14 gastaria cerca de US$ 71,65, ou US$ 11,68 a menos por mês, sem mudar
código. O custo das requisições (US$ 2,00) não muda. Em capacidade, o mesmo servidor atende cerca de 16 % (3.14) a
20 % (3.15) mais requisições desse tipo.

**Adotar o free-threading.** Com uma thread, tirar a GIL custa 10,5 % (3.14t) a 11,4 % (3.15t) a mais de duração;
no exemplo acima, a 3.14t custaria cerca de US$ 7,52 a mais por mês que a 3.14 padrão (10,5 % de US$ 71,65). Só
compensa quando o código usa threads de verdade em trabalho de CPU: com 4 threads, a 3.14t foi cerca de 2× mais
rápida nestes runners. No Lambda gerenciado isso ainda nem é opção: o runtime Python 3.14 não permite desligar a GIL
([AWS Compute Blog, 18/11/2025](https://aws.amazon.com/blogs/compute/python-3-14-runtime-now-available-in-aws-lambda/),
acesso em 22/11/2026), e o `python3.15` está em prévia pública, fora do SLA
([Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html), acesso em 22/11/2026).

| Decisão | Para que tipo de carga | Efeito medido |
|---|---|---|
| 3.13 → 3.14 ou 3.15 | código Python puro, uma thread | −14,0 % a −16,7 % de duração e de custo de execução |
| padrão → free-threaded, 1 thread | código sem threads | +10,5 % a +11,4 % de duração |
| padrão → free-threaded, 4 threads | CPU em Python, cada thread com os seus dados | cerca de 2× mais rápido |
| padrão → 3.15t, objeto compartilhado | threads lendo o mesmo objeto | sem ganho (0,96×) |

**O que não se pode afirmar.**

- Que uma aplicação real terá esses ganhos: os benchmarks são CPU-bound e em Python puro. Funções serverless costumam
  passar boa parte do tempo esperando rede ou banco de dados, e essa parte nenhuma versão acelera.
- Que o ganho sem GIL é de 2× em qualquer máquina: os runners têm 4 vCPUs (2 núcleos físicos com hyperthreading).
  Com mais núcleos o resultado pode ser outro, e isso não foi medido.
- Que a economia vale para outros provedores ou para Arm: a conta usa só o preço x86 do Lambda numa região, e no
  Lambda a fatia de CPU depende da memória configurada.
- Que a regressão da 3.15t com objeto compartilhado vai continuar: medimos uma versão de patch (3.15.2), e o
  resultado é exploratório.
- Que bibliotecas com extensões em C se comportam igual: elas podem não ter versão para o free-threaded ou religar a
  GIL ao serem importadas.

## 9. Conclusões

**O que o estudo mostrou.**

1. **As versões novas cumprem a promessa de velocidade.** Em código de uma thread, a 3.14 é cerca de 16 % e a 3.15
   cerca de 20 % mais rápida que a 3.13, em praticamente todos os benchmarks, nas duas coletas. O ganho varia muito
   de benchmark para benchmark (de quase zero a 50 %), então a média é um resumo, não uma promessa para cada programa.
2. **O free-threading amadureceu na 3.14.** O custo de tirar a GIL caiu de cerca de 34 % (3.13t) para cerca de 11 %
   (3.14t e 3.15t), dentro da faixa anunciada pela 3.14 e do limite de 15 % da PEP 779. A promessa original da PEP 703
   (5 a 6 %) não se cumpriu na 3.13.
3. **Sem GIL, as threads trazem paralelismo real.** Com 4 threads em código de CPU, o ganho foi de cerca de 2×
   nestes runners de 2 núcleos físicos, enquanto com GIL foi nenhum. O controle (`hashlib`) escalou igual nas duas
   compilações, como previsto, o que dá confiança de que medimos o efeito da GIL.
4. **Há um caso em que a 3.15t não entrega**: threads trabalhando sobre o mesmo objeto não ganham nada, enquanto a
   3.13t e a 3.14t ganham. Não está anunciado e se repetiu nas duas coletas; é uma análise exploratória, de uma
   versão de patch (3.15.2).
5. **O custo de memória é pequeno** (+4 a 6 % no pico de processos pequenos).

**O que isso significa para quem usa Python.** Atualizar da 3.13 para a 3.14 ou a 3.15 é o ganho mais fácil: código
Python puro fica mais rápido sem mudar nada (cerca de 14 % menos tempo de execução, e de custo, numa função
serverless). O free-threading só vale para quem já usa threads em trabalho de CPU, porque cobra cerca de 11 % de quem
não usa; e, na 3.15, quem compartilha objetos entre threads precisa medir antes de adotar. Os números valem para
código CPU-bound em Python puro, em máquinas pequenas; aplicações reais, que esperam rede e banco de dados, e
bibliotecas com extensões em C ficam fora do que podemos afirmar.

**O que veio dos labs anteriores e o que é novo.**

| De onde | O que reaproveitamos |
|---|---|
| Lab01 | coleta automatizada de ponta a ponta e o Kanban no GitHub Projects |
| Lab02 | desenho com tratamentos e grupo de controle |
| Lab04 | escolha do teste (Wilcoxon), tamanho do efeito e o relatório gerado por código (`build.py`) |
| **Novo neste lab** | um software real em operação como objeto; desenho fatorial em blocos com ordem sorteada; controle dentro do instrumento; validação 100 % automática com issue aberta em caso de falha; replicação com regra de decisão definida antes; confronto com os números anunciados oficialmente |

## 10. Histórico de execuções

| Execução | Modo | Blocos | Validação | Avisos |  |
|---|---|---|---|---|---|
| `20261204-1930_completo_47408984534` | completo | 10 | ✅ | 1 | [relatório](data/processed/20261204-1930_completo_47408984534/VALIDACAO.md) |
| `20261120-2001_completo_44807518024` | completo | 10 | ✅ | 1 | [relatório](data/processed/20261120-2001_completo_44807518024/VALIDACAO.md) |
| `20261120-1758_piloto_44788346764` | piloto | 2 | ✅ | 0 | [relatório](data/processed/20261120-1758_piloto_44788346764/VALIDACAO.md) |

## 11. Reproduzir

- **Coleta:** aba *Actions* → *benchmark* → *Run workflow* (modo `teste`, `piloto` ou `completo`; nº de blocos), ou
  `gh workflow run benchmark.yml -f modo=completo -f blocos=10`. A validação e o README saem sozinhos.
- **Dados congelados:** tags `dataset-<execução>` (dicionário em [`data/DICIONARIO.md`](data/DICIONARIO.md); registro
  das coletas em [`data/DIARIO.md`](data/DIARIO.md)).
- **Análise local:** `pip install -r requirements.txt && python build.py`
