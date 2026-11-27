# Aula 09: Sistemas de projeção TM (UTM, RTM e LTM)

Notebook: [`EAM431_pratica_aula09_20262_TM_UTM.ipynb`](EAM431_pratica_aula09_20262_TM_UTM.ipynb)  
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula09_sistemas_tm/EAM431_pratica_aula09_20262_TM_UTM.ipynb)

Capítulos do livro: 13 (A projeção transversa de Mercator e o sistema UTM) e 14 (Sistemas RTM, LTM e TM municipais).

Este notebook reproduz os cálculos e as figuras da Aula 09. Cada número dos slides é calculado aqui pelas fórmulas da aula, escritas em Python, e conferido com o `pyproj`, que funciona como verificação independente.

## Partes do notebook

- Parte 0. Configuração do ambiente
- Parte 1. Do cilindro normal ao transverso secante (slide 3)
- Parte 2. Fusos UTM no mundo e no Brasil (slides 8 a 11)
- Parte 3. Como encontrar o fuso, o MC e a banda (slides 12 a 14)
- Parte 4. Fator de escala e linhas de secância (slides 15 a 18)
- Parte 5. Convergência meridiana (slides 19 e 20)
- Parte 6. Problemas direto e inverso no elipsoide (slides 21 a 23)
- Parte 7. RTM, LTM e comparação com o UTM (slides 24 a 27)
- Parte 8. Exercícios propostos

## Bibliotecas

`geopandas`, `matplotlib`, `numpy`, `pandas`, `pyproj`, `scipy`, `shapely`.

## Dados

Os contornos do Natural Earth (escala 1:110 m ou 1:50 m) são baixados da internet na execução. As figuras são salvas na pasta `figs_aula09/`, criada pelo próprio notebook e não versionada.
