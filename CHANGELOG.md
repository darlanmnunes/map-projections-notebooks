# Histórico de versões

As versões seguem o formato `MAIOR.MENOR.CORREÇÃO`. Cada versão publicada no GitHub recebe um DOI
próprio no Zenodo; o DOI de todas as versões aponta sempre para a mais recente.

## [1.0.0] - 2026-11-27

Primeira versão publicada, arquivada no Zenodo: DOI da versão 10.5281/zenodo.24586032; DOI de todas as versões
10.5281/zenodo.24586031.

### Conteúdo

- Notebooks de apoio às aulas teóricas 06 a 11 (2026/2), em `aulas_teoricas/`: equidistantes,
  equivalentes, conformes, sistemas TM, transporte de coordenadas no UTM e sistemas de coordenadas
  locais. Salvos com as saídas.
- Notebook da prática 03 (2026/2, v2), em `aulas_praticas/`, na versão corrigida em 2026: fator de
  área do Web Mercator (sec² φ) na Observação da célula 26.

### Adaptações para o repositório

- Prática 03: download automático da malha das UFs do IBGE no lugar da leitura no Drive do
  professor; montagem do Drive tornada opcional; selo de licença alinhado a CC BY-NC 4.0. Detalhes
  em `aulas_praticas/pratica03_projecoes_customizadas/README.md`.
- Aulas 07 a 10: separador do cabeçalho do notebook trocado por " | ". Nenhuma outra célula foi
  alterada.

### Infraestrutura

- README geral, no padrão do repositório dos vídeos da disciplina, e um README por pasta, com as
  partes de cada notebook e os slides correspondentes.
- Página no GitHub Pages com a identidade visual da disciplina, miniaturas tiradas das figuras dos
  próprios notebooks, os notebooks convertidos em HTML e links para o Colab.
- `CITATION.cff`, `.zenodo.json`, licenças MIT (código) e CC BY-NC 4.0 (conteúdo), `NOTICE`.
- `requirements.txt` e `environment.yml`.
