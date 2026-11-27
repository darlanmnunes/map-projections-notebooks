# Aula 11: Sistemas de coordenadas locais

Notebook: [`EAM431_pratica_aula11_20262_Sistemas_Locais.ipynb`](EAM431_pratica_aula11_20262_Sistemas_Locais.ipynb)  
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula11_sistemas_locais/EAM431_pratica_aula11_20262_Sistemas_Locais.ipynb)

Capítulos do livro: 16 (Sistemas de coordenadas locais).

Este notebook reproduz os cálculos e as figuras da Aula 11. As fórmulas da aula são programadas em Python e conferidas com o `pyproj`: a terna topocêntrica pelo `+proj=topocentric` do PROJ, a TM pelo `Proj` (Poder/Engsager) e as geodésicas pelo `Geod` (Karney, 2013).

## Partes do notebook

- Parte 0. Configuração do ambiente
- Parte 1. Motivação: a grade UTM em Minas Gerais
- Parte 2. Do geodésico ao geocêntrico e ao topocêntrico
- Parte 3. Plano tangente × elipsoide
- Parte 4. Fator de elevação e altitudes
- Parte 5. Faixas de coordenadas: por que X_L ≈ 150 000 e Y_L ≈ 250 000
- Parte 6. Do UTM ao STL em Viçosa
- Parte 7. Figuras 3D usadas nos slides
- Parte 8. Exercícios propostos

## Bibliotecas

`PIL`, `matplotlib`, `numpy`, `pandas`, `pyproj`.

## Dados

Os contornos do Natural Earth (escala 1:110 m ou 1:50 m) são baixados da internet na execução. As figuras são salvas na pasta `figs_aula11/`, criada pelo próprio notebook e não versionada.
