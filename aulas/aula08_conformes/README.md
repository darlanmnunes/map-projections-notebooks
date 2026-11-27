# Aula 08: Projeções conformes

Notebook: [`EAM431_pratica_aula08_20262_Conformes.ipynb`](EAM431_pratica_aula08_20262_Conformes.ipynb)  
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula08_conformes/EAM431_pratica_aula08_20262_Conformes.ipynb)

Capítulos do livro: 10 (Projeções conformes).

Este notebook reproduz os cálculos e as figuras da Aula 08. Cada valor que aparece nos slides é recalculado aqui de duas formas sempre que possível: pelas fórmulas da aula, escritas em Python, e pelo `pyproj`, que funciona como verificação independente.

## Partes do notebook

- Parte 0. Configuração do ambiente
- Parte 1. Conforme × equivalente (slides 3 e 4)
- Parte 2. Latitude isométrica e Cauchy-Riemann (slides 5 e 6)
- Parte 3. Esfera conforme de Gauss (slide 7)
- Parte 4. Dedução simbólica da família conforme normal (slides 8 e 9)
- Parte 5. Cônica conforme de Lambert (slides 10 a 14)
- Parte 6. Mercator, loxodromia e geodésica (slides 15 a 19)
- Parte 7. Estereográfica polar e UPS (slides 20 e 21)
- Parte 8. Transversa de Mercator (slides 22 a 24)
- Parte 9. Quadro-resumo e comparação sobre o Brasil (slides 25 e 26)
- Parte 10. Exercícios propostos
- Referências

## Bibliotecas

`geopandas`, `matplotlib`, `numpy`, `pandas`, `pyproj`, `scipy`, `shapely`, `sympy`.

## Dados

Os contornos do Natural Earth (escala 1:110 m ou 1:50 m) são baixados da internet na execução. As figuras são salvas na pasta `figs_aula08/`, criada pelo próprio notebook e não versionada.
