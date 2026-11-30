# Level Code

Caderno de estudos para quem quer trabalhar com ciência de dados. Roda inteiro no navegador, inclusive no celular, com exercícios corrigidos por testes automáticos, XP e revisão espaçada.

**Site publicado:** <https://mah-amaral.github.io/level-code/>

![Lição de Python com o exemplo executado no navegador](docs/img/licao.webp)

## Contexto

Construí o Level Code para estudar para a transição de analista de dados para cientista de dados. Cursos online costumam separar a teoria da prática e exigem ambiente instalado. Aqui, cada lição explica um conceito, mostra um exemplo que dá para editar e executar, mostra um erro comum acontecendo e termina com exercícios corrigidos na hora. O conteúdo segue uma rota: Python, manipulação de dados, visualização, estatística e machine learning.

## O que foi feito

- **7 trilhas, 33 módulos, 156 lições, 624 exercícios e 67 desafios:** Python, SQL, Visualização de dados, Estatística, Machine Learning, Linux e terminal, e Git e GitHub.
- **Python de verdade no navegador:** o código roda no [Pyodide](https://pyodide.org) dentro de um Web Worker, com tempo limite para laços infinitos. Os pacotes (pandas, matplotlib, seaborn, SciPy, statsmodels, scikit-learn) são instalados a partir dos `import` do código.
- **Correção por testes:** cada exercício de código tem testes em Python que rodam depois do código da pessoa. Nos exercícios de gráfico, os testes conferem a própria figura do matplotlib: tipo, dados, cores, títulos e legendas.
- **SQL num banco SQLite fictício de compras**, recriado a cada execução. A correção compara o resultado da consulta com o da consulta esperada.
- **Terminal e Git simulados em Python** (`js/minishell.py` e `js/minigit.py`): bash, Git e um GitHub em memória, com `push`, `pull`, pull requests e um "colega" que envia commits para praticar conflitos.
- **Dados fictícios gerados com semente fixa** (`ferramentas/gerar_dados.py`) para as trilhas de Estatística e Machine Learning: entregas de fornecedores, um teste A/B, vendas diárias e uma base de clientes para prever cancelamento.
- **Gamificação:** XP por exercício, níveis, sequência diária, 29 conquistas e repetição espaçada (cada exercício volta em 1, 3, 7, 15 e 30 dias).
- **Funciona sem internet** depois do primeiro acesso (service worker) e pode ser instalado no celular como app.
- **Sem servidor e sem login:** o progresso fica no navegador e pode ser exportado e importado em `.json`.
- **Validador de conteúdo** (`validar.html`): roda a solução de cada exercício contra os testes e confirma que o código inicial falha.

| Trilha | Módulos | Lições | Exercícios |
|---|---|---|---|
| Python | 8 | 51 | 204 |
| SQL | 5 | 25 | 100 |
| Visualização de dados | 4 | 16 | 64 |
| Estatística | 4 | 16 | 64 |
| Machine Learning | 4 | 16 | 64 |
| Linux e terminal | 4 | 16 | 64 |
| Git e GitHub | 4 | 16 | 64 |

O conteúdo de cada módulo, as regras de XP e o formato das lições estão no [manual](docs/manual.md).

## Imagens

| Trilhas e rota | Gráficos com matplotlib | Git simulado |
|---|---|---|
| ![Tela de trilhas](docs/img/trilhas.webp) | ![Quatro gráficos gerados no navegador](docs/img/grafico.webp) | ![Saída do git status e do git commit](docs/img/terminal.webp) |

## Tecnologias

- **Execução:** Pyodide 0.26.4 (Python, NumPy, pandas, matplotlib, seaborn, SciPy, statsmodels, scikit-learn e SQLite) em Web Worker
- **Front-end:** HTML, CSS e JavaScript sem framework, CodeMirror 5 como editor
- **Offline:** service worker e manifest de aplicativo (PWA)
- **Conteúdo:** arquivos JavaScript em `content/`, separados do código do app

## Como executar

**Online:** abra <https://mah-amaral.github.io/level-code/>. No celular, use "Adicionar à tela inicial" para abrir como app.

**No computador:** na pasta do projeto, rode o comando abaixo e abra <http://localhost:8000>. No Windows, também dá para dar dois cliques em `abrir.bat`.

```bash
python -m http.server 8000
```

No primeiro acesso, o app baixa o Python do navegador (cerca de 10 MB). As bibliotecas de dados são baixadas na primeira lição que as usa.

## Estrutura do repositório

```
index.html, validar.html   app e validador de conteúdo
content/                   trilhas, módulos, banco SQL e dados fictícios
js/runner.js               Pyodide em Web Worker, com tempo limite
js/exercise.js             tipos de exercício, dicas, solução e XP
js/state.js                progresso, revisão espaçada, exportar e importar
js/minishell.py, minigit.py  terminal, Git e GitHub simulados
ferramentas/gerar_dados.py gera os dados das trilhas de Estatística e ML
sw.js                      funcionamento sem internet
```

## Limitações

- O progresso fica no navegador. Limpar os dados do navegador apaga o progresso, por isso vale exportar de vez em quando.
- O terminal simulado cobre os comandos mais usados, mas não tem `git rebase`, editores interativos, rede nem `sudo`.
- A primeira execução com SciPy, statsmodels ou scikit-learn demora alguns segundos, enquanto os pacotes são baixados.
