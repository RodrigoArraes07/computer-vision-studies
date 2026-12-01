# 👁️ Visão Computacional: estudos práticos

Atividades práticas que desenvolvi na **Capacitação Básica em Visão Computacional (60 h) do programa RESTIC 43**, em Python, cobrindo desde a aquisição de imagens até segmentação e descritores de imagem.

Quando comecei, eu nunca tinha trabalhado com visão computacional. Em cada atividade, apliquei as técnicas em imagens reais, comparei os resultados e escrevi a análise a partir dos números e gráficos obtidos. Quase todas usam um **mini dataset próprio**, com fotos que tirei de dois bonecos de LEGO.

## Atividades

| # | Atividade | Técnicas | Principal resultado |
| --- | --- | --- | --- |
| 1 | [Aquisição e representação de imagens](01-aquisicao-de-imagens/) | Resolução, espaços de cor (RGB, HSV, cinza), quantização, JPEG x PNG, estruturação de dataset | O JPEG com qualidade 30 ficou cerca de 48 vezes menor que o PNG, mas com artefatos visíveis nessa resolução |
| 2 | [Suavização e detecção de bordas](02-suavizacao-e-bordas/) | Filtros de média, gaussiano e mediana; Sobel, Prewitt e Canny | A mediana preservou melhor as bordas, e o Canny gerou os contornos mais finos e contínuos |
| 3 | [Filtragem no domínio da frequência](03-dominio-da-frequencia/) | FFT, ruído gaussiano e sal-e-pimenta, filtros passa-baixa e passa-alta gaussianos | Um sigma maior no passa-baixa equilibrou melhor a remoção de ruído e a preservação de detalhes |
| 4 | [Segmentação e contagem de moedas](04-segmentacao-de-moedas/) | Otsu, correção de iluminação de fundo, morfologia, componentes conectados, extração de características | Com a correção de fundo, o pipeline encontrou as 24 moedas da imagem |
| 5 | [Descritores globais, locais e de textura](05-descritores-de-imagem/) | Estatísticas globais, histogramas, Shi-Tomasi, blob_log, ORB + matching, GLCM, LBP | O ORB foi o único descritor que separou as classes; os histogramas agruparam as fotos pela iluminação |

## Dataset próprio

<p align="center">
  <img src="docs/dataset-preview.jpg" alt="Fotos do dataset: Itachi na primeira linha e Kratos na segunda" width="90%">
</p>

Duas classes (**Itachi** e **Kratos**), com 5 fotos cada, tiradas com smartphone em resolução de 1200 x 1200 pixels. Variei de propósito a iluminação (janela, lâmpada e flash), a distância e o ângulo, para ver como a aquisição afeta cada técnica. As fotos estão em [`dataset/`](dataset/).

## Tecnologias

| Uso | Bibliotecas |
| --- | --- |
| Processamento de imagens | OpenCV, scikit-image |
| Cálculo e dados | NumPy, SciPy, pandas |
| Visualização | Matplotlib |
| Ambiente | Google Colab (Jupyter Notebook) |

## O que aprendi

- **A aquisição pesa tanto quanto a técnica.** Flash, distância e ângulo mudaram mais alguns resultados do que a diferença entre as classes.
- **Não existe método certo para tudo.** O Otsu direto falhou nas moedas por causa da iluminação, e o histograma de cor, que eu esperava ser o melhor descritor, acabou medindo a luz e não o objeto.
- **Cada etapa depende da anterior.** Um erro pequeno na segmentação apareceu no fim, como uma medida de circularidade fora do padrão.
- **Analisar é tão importante quanto rodar o código.** Em todas as atividades, registrei o que funcionou, o que não funcionou, por quê e o que ficou sem testar.

## Como executar

Os notebooks foram executados no Google Colab e estão salvos com as saídas, então dá para ver todos os resultados direto no GitHub.

Para rodar de novo, abra o notebook no Colab pelo botão no README de cada atividade. Quando a célula de upload pedir, envie as imagens indicadas. A Atividade 4 usa uma imagem que já vem no scikit-image e não precisa de upload.

## Estrutura

```
computer-vision-studies/
├── dataset/                      # fotos originais (Itachi e Kratos)
├── 01-aquisicao-de-imagens/
├── 02-suavizacao-e-bordas/
├── 03-dominio-da-frequencia/
├── 04-segmentacao-de-moedas/
├── 05-descritores-de-imagem/
└── docs/                         # imagem de prévia do dataset
```
