# Aula 07: Projeções equivalentes

Notebook: [`EAM431_pratica_aula07_20262_Equivalentes.ipynb`](EAM431_pratica_aula07_20262_Equivalentes.ipynb)  
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula07_equivalentes/EAM431_pratica_aula07_20262_Equivalentes.ipynb)

Capítulos do livro: 9 (Projeções equivalentes).

Este notebook reproduz, passo a passo, todos os cálculos e figuras usados na Aula 07. Cada valor que aparece nos slides é recalculado aqui, de duas formas sempre que possível: pelas fórmulas da aula, escritas à mão em Python, e pelo `pyproj`, que serve como verificação independente.

## Partes do notebook

- Parte 0. Configuração do ambiente
- Parte 1. Fator de área σ calculado pelas QFG (slides 3 a 5)
- Parte 2. Construção simbólica de uma projeção equivalente (slide 6)
- Parte 3. Esfera autálica do GRS80 (slide 7)
- Parte 4. Albers e o caso SIRGAS 2000 / Brazil Albers (slides 8 a 11)
- Parte 5. Cilíndricas equivalentes (slides 15 a 19)
- Parte 6. Lambert azimutal equivalente (slides 12 a 14)
- Parte 7. Bonne, Sanson-Flamsteed e Werner (slides 20 a 27)
- Parte 8. Mollweide (slides 28 e 29)
- Parte 9. Quadro-resumo em Viçosa (slide 30)
- Parte 10. Comparação sobre o território brasileiro (slide 31)
- Parte 11. Exercícios propostos
- Referências

## Bibliotecas

`geopandas`, `matplotlib`, `numpy`, `pandas`, `pyproj`, `scipy`, `shapely`, `sympy`.

## Dados

Os contornos do Natural Earth (escala 1:110 m ou 1:50 m) são baixados da internet na execução. As figuras são salvas na pasta `figs_aula07/`, criada pelo próprio notebook e não versionada.
