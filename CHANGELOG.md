# Histórico de versões

As versões seguem o formato `MAIOR.MENOR.CORREÇÃO`. Cada versão publicada no GitHub recebe um DOI
próprio no Zenodo; o DOI de todas as versões aponta sempre para a mais recente.

## [Não publicado]

Primeira organização do repositório (novembro de 2026), a publicar como `v1.0.0` depois de ligado
ao Zenodo.

### Conteúdo

- Notebooks de apoio às aulas teóricas 06 a 11 (2026/2): equidistantes, equivalentes, conformes,
  sistemas TM, transporte de coordenadas no UTM e sistemas de coordenadas locais. Copiados sem
  alteração, com as saídas salvas.
- Notebook da prática 03 (2026/2, v2), na versão corrigida em 2026: fator de área do Web Mercator
  (sec² φ) na Observação da célula 26.

### Adaptações para o repositório

- Prática 03: download automático da malha das UFs do IBGE no lugar da leitura no Drive do
  professor; montagem do Drive tornada opcional; selo de licença alinhado a CC BY-NC 4.0. Detalhes
  em `praticas/pratica03_projecoes_customizadas/README.md`.

### Infraestrutura

- README geral e um README por pasta, com a correspondência entre aulas e capítulos do livro.
- Página no GitHub Pages com os notebooks convertidos em HTML e links para o Colab.
- `CITATION.cff`, `.zenodo.json`, licenças MIT (código) e CC BY-NC 4.0 (conteúdo), `NOTICE`.
- `requirements.txt` e `environment.yml`.
