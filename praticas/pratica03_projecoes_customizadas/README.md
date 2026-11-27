# Prática 03: Projeções customizadas em Python

Notebook: [`EAM431_pratica03_20262_v2_corrigido.ipynb`](EAM431_pratica03_20262_v2_corrigido.ipynb)  
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/praticas/pratica03_projecoes_customizadas/EAM431_pratica03_20262_v2_corrigido.ipynb)

Capítulos do livro: 5 (Geometria diferencial aplicada: as quantidades fundamentais de Gauss),
6 (Coeficientes de escala e deformações) e 9 (Projeções equivalentes).

Pergunta que orienta a prática: por que dois sistemas de projeção diferentes, aplicados ao mesmo
dado, produzem áreas diferentes, e qual deles está certo? A prática constrói um CRS personalizado
por WKT (Albers equivalente do IBGE), calcula numericamente as quantidades fundamentais de Gauss
e compara as áreas das unidades da federação em Albers e na Policônica (EPSG:5880) com a área
geodésica.

## Partes do notebook

- Trabalhando com projeções customizadas em Python (dados, CRS por WKT, reprojeção e áreas)
- Quantidades fundamentais de Gauss calculadas numericamente
- Visualização tridimensional da superfície de referência e da superfície de projeção
- Exercícios

## Bibliotecas

`pandas`, `geopandas`, `fiona`, `pyproj`, `shapely`, `numpy`, `matplotlib`, `folium`, `plotly` e
`cartopy`. No Colab, a primeira célula de código instala `fiona` e `cartopy`; as demais já vêm
instaladas.

## Dados

A malha das unidades da federação do IBGE (edição 2025, SIRGAS 2000) não é distribuída neste
repositório. O notebook a baixa direto do IBGE na primeira execução, para a pasta `base_dados/`:

- página das malhas: <https://www.ibge.gov.br/geociencias/organizacao-do-territorio/malhas-territoriais/15774-malhas.html>
- arquivo: <https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_municipais/municipio_2025/Brasil/BR_UF_2025.zip> (14,8 MB)

Sem acesso ao servidor do IBGE, baixe o arquivo pelo navegador e coloque-o em `base_dados/`: o
notebook então pula o download. A tabela `resultados/areas_comparativas.csv` é gerada na
execução. As pastas `base_dados/` e `resultados/` não são versionadas.

## Histórico desta versão

- **Correção de conteúdo (novembro de 2026).** Na Observação da célula 26, o fator de área do
  Web Mercator passou de 1/cos φ para sec² φ = 1/cos² φ, com a ressalva de que o Web Mercator não
  é rigorosamente conforme no elipsoide WGS 84. Essa é a versão `_corrigido` do notebook
  `EAM431_pratica03_20262_v2.ipynb`.
- **Adaptação para o repositório (novembro de 2026).** A célula que montava o Google Drive do
  professor passou a ser opcional e comentada; a mudança de pasta (`%cd`) foi trocada pelo
  download automático da malha do IBGE; o texto da base de dados ganhou o link direto do arquivo;
  o selo de licença passou a CC BY-NC 4.0, a mesma do rodapé e do repositório. Nenhuma célula de
  cálculo foi alterada.
- **Verificação.** O notebook foi executado do início ao fim num ambiente limpo, criado a partir
  do `requirements.txt`. A tabela de áreas gerada é idêntica, valor a valor, à da execução de
  setembro de 2026.

O notebook está salvo sem saídas: execute-o para ver tabelas e figuras.
