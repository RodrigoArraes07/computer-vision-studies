# Atividade 2: suavização, remoção de ruído e detecção de bordas

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RodrigoArraes07/computer-vision-studies/blob/main/02-suavizacao-e-bordas/atividade2-suavizacao-e-bordas.ipynb)

Nesta atividade, apliquei filtros de suavização e comparei operadores de detecção de bordas, antes e depois de suavizar, em recortes do rosto dos bonecos do dataset.

📓 Notebook: [`atividade2-suavizacao-e-bordas.ipynb`](atividade2-suavizacao-e-bordas.ipynb)

## O que fiz

- **Seleção das imagens:** 4 recortes com zoom no rosto (2 do Itachi e 2 do Kratos), com registro das degradações de cada um.
- **Suavização:** filtros de média, gaussiano e mediana, comparados visualmente e pela variância.
- **Bordas sem suavização:** Sobel, Prewitt e Canny, com contagem de pixels de borda.
- **Bordas após suavização:** os mesmos operadores depois de uma mediana 3x3, comparando a quantidade de bordas, as bordas falsas e a continuidade dos contornos.

## Resultados

- **Degradações:** o que predominou nas minhas imagens foi o desfoque causado pelo zoom digital, e não um ruído gaussiano forte. As imagens mais desfocadas tiveram o pior desempenho em quase todas as etapas.
- **Filtros:** a média e o gaussiano tiveram efeito parecido. A mediana preservou melhor as bordas, porque escolhe o valor central em vez de misturar os dois lados de uma transição. Por isso, foi o filtro que escolhi para a etapa final.
- **Operadores:** Sobel e Prewitt se comportaram de forma parecida, com o Prewitt detectando entre 79% e 88% das bordas do Sobel. O Canny produziu contornos finos e contínuos e foi o mais seletivo.
- **Efeito da suavização:** na maioria das imagens, a quantidade de bordas caiu depois da mediana, o que indica remoção de bordas falsas sem perder o contorno do rosto. A exceção foi a imagem que já era mais desfocada.

## Como executar

Abra no Colab e, quando a célula de upload pedir, envie as imagens da pasta [`imagens/`](imagens/).
