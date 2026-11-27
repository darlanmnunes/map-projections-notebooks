# Projeções Cartográficas em código

**Notebooks Python de apoio às aulas teóricas da disciplina EAM 431, Projeções Cartográficas**
Engenharia de Agrimensura e Cartográfica | Universidade Federal de Viçosa (UFV)
Prof. Dr. Darlan Miranda Nunes

[Ver os notebooks no navegador](https://darlanmnunes.github.io/map-projections-notebooks/) ·
[Conteúdo](#conteúdo) ·
[Para alunos](#para-alunos-sua-cópia-do-notebook-no-colab) ·
[Como citar](#como-citar) ·
[Versões](https://github.com/darlanmnunes/map-projections-notebooks/releases)

[![Versão](https://img.shields.io/github/v/release/darlanmnunes/map-projections-notebooks?label=vers%C3%A3o)](https://github.com/darlanmnunes/map-projections-notebooks/releases)
[![Notebooks no navegador](https://img.shields.io/badge/notebooks-no%20navegador-1f6feb)](https://darlanmnunes.github.io/map-projections-notebooks/)
![7 notebooks](https://img.shields.io/badge/conte%C3%BAdo-7%20notebooks-555)
[![DOI](https://img.shields.io/badge/DOI-a%20definir-lightgrey)](#como-citar)
![Licenças](https://img.shields.io/badge/licen%C3%A7as-MIT%20(c%C3%B3digo)%20%7C%20CC%20BY--NC%204.0%20(conte%C3%BAdo)-555)

## Sobre

Este repositório reúne os cadernos Jupyter que acompanham as aulas teóricas da EAM 431 e o livro
*Projeções Cartográficas: da teoria das distorções às aplicações em engenharia e geociências*
(Série Didática da Editora UFV). Cada notebook refaz, passo a passo, os cálculos e as figuras de
uma aula: as fórmulas são programadas em Python e cada resultado é conferido de forma
independente com o `pyproj` (PROJ). Os valores numéricos dos exemplos do livro saem destes
cadernos.

Os notebooks estão salvos com as saídas (tabelas e figuras), de modo que podem ser lidos sem
executar nada, no GitHub, na [página do repositório](https://darlanmnunes.github.io/map-projections-notebooks/)
ou no Colab.

Material relacionado, em repositórios próprios:

- vídeos animados das aulas: [map-projections-repo](https://github.com/darlanmnunes/map-projections-repo)
  ([DOI 10.5281/zenodo.24574295](https://doi.org/10.5281/zenodo.24574295));
- simulador web de projeções: [simul_projcarto](https://darlanmnunes.github.io/simul_projcarto/).

## Conteúdo

### Notebooks de apoio às aulas teóricas (`aulas/`)

| Aula | Tema | Capítulos do livro | Notebook | Colab |
|---|---|---|---|---|
| 06 | Projeções equidistantes | 8 e 11 | [abrir](aulas/aula06_equidistantes/EAM431_pratica_aula06_20262_Equidistantes.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula06_equidistantes/EAM431_pratica_aula06_20262_Equidistantes.ipynb) |
| 07 | Projeções equivalentes | 9 | [abrir](aulas/aula07_equivalentes/EAM431_pratica_aula07_20262_Equivalentes.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula07_equivalentes/EAM431_pratica_aula07_20262_Equivalentes.ipynb) |
| 08 | Projeções conformes | 10 | [abrir](aulas/aula08_conformes/EAM431_pratica_aula08_20262_Conformes.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula08_conformes/EAM431_pratica_aula08_20262_Conformes.ipynb) |
| 09 | Sistemas TM: UTM, RTM e LTM | 13 e 14 | [abrir](aulas/aula09_sistemas_tm/EAM431_pratica_aula09_20262_TM_UTM.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula09_sistemas_tm/EAM431_pratica_aula09_20262_TM_UTM.ipynb) |
| 10 | Transporte de coordenadas no UTM | 15 | [abrir](aulas/aula10_transporte_coordenadas/EAM431_pratica_aula10_20262_Transporte_UTM.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula10_transporte_coordenadas/EAM431_pratica_aula10_20262_Transporte_UTM.ipynb) |
| 11 | Sistemas de coordenadas locais | 16 | [abrir](aulas/aula11_sistemas_locais/EAM431_pratica_aula11_20262_Sistemas_Locais.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula11_sistemas_locais/EAM431_pratica_aula11_20262_Sistemas_Locais.ipynb) |

Cada pasta de aula tem um `README.md` com as partes do notebook e os slides a que cada uma corresponde.

### Notebooks das aulas práticas (`praticas/`)

| Prática | Tema | Capítulos do livro | Notebook | Colab |
|---|---|---|---|---|
| 03 | Projeções customizadas (WKT), QFG numéricas e áreas: Albers × Policônica | 5, 6 e 9 | [abrir](praticas/pratica03_projecoes_customizadas/EAM431_pratica03_20262_v2_corrigido.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/praticas/pratica03_projecoes_customizadas/EAM431_pratica03_20262_v2_corrigido.ipynb) |

A pasta `praticas/` está preparada para receber, no futuro, os roteiros das demais práticas.

### Estrutura

```
map-projections-notebooks/
├── aulas/                      notebooks de apoio às aulas teóricas (um por pasta)
│   └── aulaNN_tema/
│       ├── README.md           partes do notebook e slides correspondentes
│       └── *.ipynb
├── praticas/                   notebooks e, no futuro, roteiros das aulas práticas
│   └── pratica03_projecoes_customizadas/
│       ├── README.md
│       └── *.ipynb             baixa os próprios dados (IBGE) na execução
├── .github/workflows/pages.yml  publica a página e os notebooks em HTML
├── index.html                  página do GitHub Pages
├── requirements.txt            dependências para rodar fora do Colab
├── environment.yml             o mesmo ambiente, para conda/mamba
├── CITATION.cff, .zenodo.json  metadados de citação e do DOI
├── CHANGELOG.md                histórico das versões
└── LICENSE, LICENSE-CONTEUDO, NOTICE
```

## Para alunos: sua cópia do notebook no Colab

Você não precisa instalar nada nem ter conta no GitHub; basta uma conta Google.

1. Clique no botão **Abrir no Colab** do notebook, na tabela acima ou na
   [página do repositório](https://darlanmnunes.github.io/map-projections-notebooks/).
   O Colab abre o notebook direto do GitHub, ainda sem salvar nada na sua conta.
2. No menu do Colab, escolha **Arquivo → Salvar uma cópia no Drive**. A cópia vai para a pasta
   `Colab Notebooks` do seu Google Drive e abre numa nova aba. Trabalhe nessa cópia: é sua, e
   tudo o que você alterar fica salvo.
3. Execute as células em ordem (**Ambiente de execução → Executar tudo**, ou Shift+Enter célula a
   célula). Os dados de que o notebook precisa são baixados automaticamente.

Os arquivos gerados durante a execução (figuras, tabelas, dados baixados) ficam no ambiente
temporário do Colab e somem quando a sessão termina. Para guardá-los, baixe-os pelo painel
**Arquivos**, à esquerda, ou monte o seu Drive (`from google.colab import drive;
drive.mount('/content/drive')`) e salve-os lá.

Quando o professor atualizar um notebook, a sua cópia não muda. Para pegar a versão nova, abra de
novo pelo botão e salve outra cópia.

## Uso no computador

Com conda ou mamba:

```bash
git clone https://github.com/darlanmnunes/map-projections-notebooks.git
cd map-projections-notebooks
conda env create -f environment.yml
conda activate eam431-notebooks
jupyter lab
```

Ou, com `pip`, num ambiente Python 3.11 ou mais recente: `pip install -r requirements.txt`.

**Dados.** Nenhum dado de terceiros é distribuído no repositório. Os contornos de países e
estados (Natural Earth) e a malha das unidades da federação do IBGE (prática 03) são baixados
pelos próprios notebooks. As figuras que os notebooks salvam (`figs_aulaNN/`), os dados baixados
(`base_dados/`) e os resultados (`resultados/`) são gerados na execução e não são versionados.

## Como citar

> Nunes, D. M. (2026). *Projeções Cartográficas em código: notebooks Python de apoio às aulas
> teóricas da disciplina EAM 431, Projeções Cartográficas (UFV)* (versão 1.0.0) [Software].
> Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

O DOI será atribuído pelo Zenodo na primeira versão publicada. O GitHub também gera a citação a
partir do arquivo [`CITATION.cff`](CITATION.cff) (botão "Cite this repository").

## Para quem mantém o repositório

**Página.** A cada push em `main`, o workflow `.github/workflows/pages.yml` converte os notebooks
em HTML com o `nbconvert`, usando as saídas salvas, sem executar nada, e publica junto com o
`index.html`. Notebook salvo sem saídas aparece na página sem tabelas nem figuras.

**Regras para cada notebook**, para que funcione na cópia do aluno no Colab:

- ser autossuficiente: a cópia no Colab leva só o `.ipynb`, não as pastas do repositório. Dados
  externos são baixados por URL dentro do notebook (como na prática 03), nunca lidos de um
  caminho do Drive do professor;
- instalar na primeira célula o que o Colab não traz (`%pip install ... -q`);
- salvar figuras e resultados em pastas relativas (`figs_aulaNN/`, `resultados/`), que o
  `.gitignore` já exclui;
- manter o cabeçalho (disciplina, aula, autor, semestre) e a licença CC BY-NC 4.0.

**Adicionar uma aula ou prática.**

1. Crie a pasta `aulas/aulaNN_tema/` ou `praticas/praticaNN_tema/`, com o notebook e um
   `README.md` no modelo das pastas existentes (link do Colab, capítulos do livro, partes,
   bibliotecas, dados).
2. Acrescente a linha nas tabelas de [Conteúdo](#conteúdo) deste README e o cartão no
   `index.html`.
3. Se a prática tiver um roteiro de outro autor, registre autoria e licença no `NOTICE` antes de
   incluí-lo.
4. Registre a mudança no `CHANGELOG.md`.

**Publicar uma versão e o DOI** (Zenodo ligado ao GitHub).

1. Em <https://zenodo.org/account/settings/github/>, ative a chave deste repositório (uma vez só).
2. Atualize `version` e `date-released` no `CITATION.cff` e a seção do `CHANGELOG.md`.
3. Crie a release no GitHub com a tag `vX.Y.Z`. O Zenodo arquiva a versão e gera o DOI, lendo os
   metadados do `.zenodo.json`.
4. Na primeira versão, copie o DOI de todas as versões (*concept DOI*) para o selo e para a seção
   "Como citar" deste README, para o `CITATION.cff` e para o `index.html`. É esse DOI que vai no
   livro.

## Autor

Prof. Dr. Darlan Miranda Nunes ([ORCID 0000-0001-5566-7919](https://orcid.org/0000-0001-5566-7919))
Departamento de Engenharia Civil, Universidade Federal de Viçosa

## Licença

- Código (células Python e arquivos de configuração): [MIT](LICENSE).
- Conteúdo didático (textos dos notebooks, figuras e tabelas geradas, READMEs das aulas):
  [CC BY-NC 4.0](LICENSE-CONTEUDO).
- Dados de terceiros (IBGE, Natural Earth) seguem as licenças das fontes; detalhes em [NOTICE](NOTICE).
