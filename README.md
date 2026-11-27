<p align="center">
  <img src="assets/identidade/eam_selo.png" alt="Selo da Engenharia de Agrimensura e Cartográfica da UFV" width="96">
</p>

<h1 align="center">Projeções Cartográficas em código</h1>

<p align="center">
  Notebooks Python de apoio às aulas teóricas e práticas da disciplina <b>EAM 431 - Projeções Cartográficas</b>
  do curso de graduação em Engenharia de Agrimensura e Cartográfica | Universidade Federal de Viçosa (UFV) |
  Prof. Dr. Darlan Miranda Nunes
</p>

<p align="center">
  <a href="https://darlanmnunes.github.io/map-projections-notebooks/"><b>Ver no navegador</b></a> |
  <a href="#conteúdo">Notebooks</a> |
  <a href="#para-alunos-sua-cópia-no-colab">Sua cópia no Colab</a> |
  <a href="#como-citar">Como citar</a> |
  <a href="https://github.com/darlanmnunes/map-projections-notebooks/releases">Versões</a>
</p>

<p align="center">
  <a href="https://github.com/darlanmnunes/map-projections-notebooks/releases/latest"><img alt="Versão" src="https://img.shields.io/github/v/release/darlanmnunes/map-projections-notebooks?label=vers%C3%A3o&color=1F3864"></a>
  <a href="https://darlanmnunes.github.io/map-projections-notebooks/"><img alt="Notebooks no navegador" src="https://img.shields.io/badge/notebooks-no%20navegador-8C1A1D"></a>
  <img alt="6 aulas teóricas e 1 prática" src="https://img.shields.io/badge/notebooks-6%20te%C3%B3ricas%20%7C%201%20pr%C3%A1tica-C9A227">
  <a href="https://doi.org/10.5281/zenodo.24586031"><img alt="DOI 10.5281/zenodo.24586031" src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24586031-0F6FB6"></a>
  <img alt="Licenças: MIT (código) e CC BY-NC 4.0 (conteúdo)" src="https://img.shields.io/badge/licen%C3%A7as-MIT%20%2B%20CC%20BY--NC%204.0-56607A">
</p>

---

## Sobre

Este repositório reúne os cadernos Jupyter usados nas aulas teóricas e práticas da EAM 431. Cada
notebook acompanha uma aula e refaz, passo a passo, os cálculos e as figuras dos slides, para que o
aluno possa conferir cada número, ver de onde ele vem e alterá-lo.

Três princípios guiam todos os notebooks:

- **Fórmulas da aula.** Cada valor é calculado pelas equações vistas em sala, escritas em Python,
  na esfera ou no elipsoide GRS80.
- **Conferência independente.** Sempre que possível, o mesmo número é recalculado pelo `pyproj`
  (PROJ) e os dois resultados são comparados.
- **Prontos para ler.** Os notebooks das aulas teóricas estão salvos com as tabelas e figuras e
  podem ser lidos [no navegador](https://darlanmnunes.github.io/map-projections-notebooks/) sem
  executar nada. Os das aulas práticas são feitos para executar no Colab.

Material relacionado, em repositórios próprios: os vídeos animados das aulas,
[Projeções Cartográficas em movimento](https://github.com/darlanmnunes/map-projections-repo)
([DOI 10.5281/zenodo.24574295](https://doi.org/10.5281/zenodo.24574295)), e o
[simulador web de projeções](https://darlanmnunes.github.io/simul_projcarto/).

## Conteúdo

### Aulas teóricas (`aulas_teoricas/`)

| Aula | Tema | Slides | Notebook | Colab |
|---|---|---|---|---|
| 06 | Projeções equidistantes | 3 a 33 | [abrir](aulas_teoricas/aula06_equidistantes/EAM431_pratica_aula06_20262_Equidistantes.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas_teoricas/aula06_equidistantes/EAM431_pratica_aula06_20262_Equidistantes.ipynb) |
| 07 | Projeções equivalentes | 3 a 31 | [abrir](aulas_teoricas/aula07_equivalentes/EAM431_pratica_aula07_20262_Equivalentes.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas_teoricas/aula07_equivalentes/EAM431_pratica_aula07_20262_Equivalentes.ipynb) |
| 08 | Projeções conformes | 3 a 26 | [abrir](aulas_teoricas/aula08_conformes/EAM431_pratica_aula08_20262_Conformes.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas_teoricas/aula08_conformes/EAM431_pratica_aula08_20262_Conformes.ipynb) |
| 09 | Sistemas TM: UTM, RTM e LTM | 3 a 27 | [abrir](aulas_teoricas/aula09_sistemas_tm/EAM431_pratica_aula09_20262_TM_UTM.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas_teoricas/aula09_sistemas_tm/EAM431_pratica_aula09_20262_TM_UTM.ipynb) |
| 10 | Transporte de coordenadas no UTM | 3 a 22 | [abrir](aulas_teoricas/aula10_transporte_coordenadas/EAM431_pratica_aula10_20262_Transporte_UTM.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas_teoricas/aula10_transporte_coordenadas/EAM431_pratica_aula10_20262_Transporte_UTM.ipynb) |
| 11 | Sistemas de coordenadas locais | - | [abrir](aulas_teoricas/aula11_sistemas_locais/EAM431_pratica_aula11_20262_Sistemas_Locais.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas_teoricas/aula11_sistemas_locais/EAM431_pratica_aula11_20262_Sistemas_Locais.ipynb) |

Cada pasta tem um `README.md` com as partes do notebook e os slides a que cada uma corresponde.

### Aulas práticas (`aulas_praticas/`)

| Prática | Tema | Aulas teóricas | Notebook | Colab |
|---|---|---|---|---|
| 03 | Projeções customizadas (WKT), QFG numéricas e áreas em Albers e na Policônica | 03 e 04 | [abrir](aulas_praticas/pratica03_projecoes_customizadas/EAM431_pratica03_20262_v2_corrigido.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas_praticas/pratica03_projecoes_customizadas/EAM431_pratica03_20262_v2_corrigido.ipynb) |

## Estrutura

```mermaid
flowchart LR
    R["Repositório<br/><i>map-projections-notebooks</i>"] --> T["aulas_teoricas/<br/><i>aulas 06 a 11</i>"]
    R --> P["aulas_praticas/<br/><i>prática 03</i>"]
    T --> N["Notebook .ipynb<br/><i>fórmulas da aula + pyproj</i>"]
    P --> N
    D["Dados abertos<br/><i>IBGE e Natural Earth</i>"] -.-> N
    N --> W["Página<br/><i>HTML no navegador</i>"]
    N --> C["Colab<br/><i>cópia do aluno</i>"]
```

1. **Aulas teóricas.** Uma pasta por aula (`aulaNN_tema/`), com o notebook e um `README.md` que
   lista as partes do notebook e os slides correspondentes.
2. **Aulas práticas.** Uma pasta por prática (`praticaNN_tema/`), no mesmo formato. É aqui que
   entrarão as próximas práticas.
3. **Notebook.** Fórmulas da aula em Python, conferidas com o `pyproj`. Cada notebook é
   autossuficiente: instala o que o Colab não traz e baixa os próprios dados.
4. **Dados abertos.** Nenhum dado de terceiros é guardado no repositório. Os contornos do Natural
   Earth e a malha das unidades da federação do IBGE são baixados na execução.
5. **Página.** A cada atualização, os notebooks são convertidos em HTML, com as saídas salvas, e
   publicados em <https://darlanmnunes.github.io/map-projections-notebooks/>.
6. **Colab.** O botão "Abrir no Colab" abre o notebook direto do GitHub; o aluno salva a própria
   cópia no Drive.

## Para alunos: sua cópia no Colab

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

Quando um notebook for atualizado, a sua cópia não muda. Para pegar a versão nova, abra de novo
pelo botão e salve outra cópia.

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

As figuras que os notebooks salvam (`figs_aulaNN/`), os dados baixados (`base_dados/`) e os
resultados (`resultados/`) são gerados na execução e não são versionados.

## Como citar

> Nunes, D. M. (2026). *Projeções Cartográficas em código: notebooks Python de apoio às aulas
> teóricas e práticas da disciplina EAM 431 - Projeções Cartográficas (UFV)* (versão 1.0.0)
> [Software]. Zenodo. https://doi.org/10.5281/zenodo.24586031

O DOI acima (10.5281/zenodo.24586031) reúne todas as versões e leva sempre à mais recente. Para citar
exatamente a versão 1.0.0, use https://doi.org/10.5281/zenodo.24586032. O GitHub também gera a citação a partir
do arquivo [`CITATION.cff`](CITATION.cff) (botão "Cite this repository").

## Autor

Prof. Dr. Darlan Miranda Nunes ([ORCID 0000-0001-5566-7919](https://orcid.org/0000-0001-5566-7919))  
Setor de Engenharia de Agrimensura e Cartográfica  
Departamento de Engenharia Civil  
Universidade Federal de Viçosa (UFV)

## Licença

- Código (células Python e arquivos de configuração): [MIT](LICENSE).
- Conteúdo didático (textos dos notebooks, figuras e tabelas geradas, READMEs das aulas):
  [CC BY-NC 4.0](LICENSE-CONTEUDO).
- Dados de terceiros (IBGE, Natural Earth) e logotipos institucionais (UFV, EAM) ficam fora dessas
  licenças; detalhes em [NOTICE](NOTICE).

<p align="center">
  <img src="assets/identidade/ufv.png" alt="Universidade Federal de Viçosa" height="48">
  &nbsp;&nbsp;
  <img src="assets/identidade/eam_nome.png" alt="EAM, Engenharia de Agrimensura e Cartográfica" height="48">
</p>
