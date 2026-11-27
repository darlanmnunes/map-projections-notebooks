# Aula 10: Transporte de coordenadas no sistema UTM

Notebook: [`EAM431_pratica_aula10_20262_Transporte_UTM.ipynb`](EAM431_pratica_aula10_20262_Transporte_UTM.ipynb)  
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darlanmnunes/map-projections-notebooks/blob/main/aulas/aula10_transporte_coordenadas/EAM431_pratica_aula10_20262_Transporte_UTM.ipynb)

Capítulos do livro: 15 (Transporte de coordenadas no sistema UTM).

Este notebook reproduz os cálculos e as figuras da Aula 10. As fórmulas da aula são programadas em Python e cada resultado é conferido com o `pyproj`: o `Geod` resolve a geodésica no elipsoide GRS80 (Karney, 2013) e o `Proj` faz a TM exata (Poder/Engsager). Assim, o transporte feito "na grade" pode ser comparado com o mesmo problema resolvido diretamente no elipsoide.

## Partes do notebook

- Parte 0. Configuração do ambiente
- Parte 1. Do terreno ao elipsoide: fator de altitude (slides 3 a 6)
- Parte 2. Do elipsoide à grade: fator de escala da linha (slide 7)
- Parte 3. Fator combinado (slide 8)
- Parte 4. Geodésica projetada, corda, ψ e γ (slides 9 a 12)
- Parte 5. Problema direto (slides 13, 14 e 16 a 18)
- Parte 6. Problema inverso (slides 15 e 18)
- Parte 7. Quanto vale cada correção e quando simplificar (slides 19 e 22)
- Parte 8. Conferência do gabarito das ofertas anteriores (slide 21)
- Parte 9. Exercícios propostos

## Bibliotecas

`matplotlib`, `numpy`, `pandas`, `pyproj`.

## Dados

O notebook não usa dados externos. As figuras são salvas na pasta `figs_aula10/`, criada pelo próprio notebook e não versionada.
