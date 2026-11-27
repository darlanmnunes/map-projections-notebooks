# Aula 06: Projeções equidistantes

Notebook: [`EAM431_pratica_aula06_20262_Equidistantes.ipynb`](EAM431_pratica_aula06_20262_Equidistantes.ipynb)  
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula06_equidistantes/EAM431_pratica_aula06_20262_Equidistantes.ipynb)

Capítulos do livro: 8 (Projeções azimutais) e 11 (Projeções equidistantes, policônicas e de compromisso).

Este notebook reproduz, passo a passo, **os cálculos e as figuras da nota de aula 06 (Projeções Equidistantes)**. Cada parte indica os slides a que corresponde. Cada número da aula pode ser recalculado, conferido por um segundo caminho e, depois, alterado.

## Partes do notebook

- Parte 0. Configuração do ambiente
- Parte 1. O que é equidistância e como ela aparece nas QFG (slides 3 e 4)
- Parte 2. Esfera modelo e coeficiente de escala (slide 5)
- Parte 3. Família azimutal: perspectiva geral (slides 10 a 12)
- Parte 4. QFG do caso polar (slides 13 a 15)
- Parte 5. Das condições às equações ρ(δ) (slides 16 e 17)
- Parte 6. Azimutais equidistantes: Postel e ortográfica (slides 18, 19, 22 e 23)
- Parte 7. Azimutal equidistante oblíqua: exemplo em Viçosa (slides 20 e 21)
- Parte 8. Cilíndrica equidistante: equirretangular (slides 24 e 25)
- Parte 9. Cassini-Soldner (slides 26 e 27)
- Parte 10. Cônica equidistante (slides 28 a 30)
- Parte 11. Comparando as famílias e síntese (slides 31 e 32)
- Parte 12. Implementação: PROJ, EPSG e `pyproj` (slide 33)
- Parte 13. Exercícios propostos
- Referências

## Bibliotecas

`numpy`, `pandas`, `plotly`, `pyproj`, `scipy`, `sympy`.

## Dados

As terras emersas do Natural Earth (1:110 m) são baixadas da internet na execução. As figuras são interativas (Plotly) e ficam no próprio notebook.
