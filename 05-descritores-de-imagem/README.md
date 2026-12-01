# Atividade 5: descritores globais, locais e de textura

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RodrigoArraes07/computer-vision-studies/blob/main/05-descritores-de-imagem/atividade5-descritores.ipynb)

Nesta atividade, comparei diferentes descritores de imagem no meu dataset de LEGO (Itachi e Kratos), guiado por uma pergunta: **o que cada descritor preserva e o que ele perde?**

📓 Notebook: [`atividade5-descritores.ipynb`](atividade5-descritores.ipynb)

## O que fiz

- **Hipótese inicial:** registrei antes o que eu esperava de cada descritor e quais fatores da aquisição poderiam atrapalhar.
- **Análise global:** média, variância, desvio padrão e entropia; histogramas de intensidade e de cor (RGB e HSV); comparação com versões derivadas (redução de resolução, quantização e JPEG forte).
- **Análise local:** cantos com Shi-Tomasi, blobs com `blob_log`, pontos e descritores ORB, matching com BFMatcher (distância de Hamming) e teste de robustez a rotação e desfoque.
- **Textura:** GLCM (contraste, homogeneidade, energia e correlação em quatro ângulos) e LBP uniforme, em recortes do tronco de cada boneco.
- **Síntese:** tabela comparativa e conclusão sobre qual descritor foi mais e menos útil.

## Resultados

| Descritor | Funcionou no meu dataset? |
| --- | --- |
| Estatísticas globais | **Não.** As médias por classe ficaram quase iguais (141,2 e 137,1), e a variação dentro de cada classe foi muito maior que a diferença entre elas |
| Histogramas | **Pouco.** Agruparam as fotos pela iluminação (janela x flash), não pelo boneco |
| ORB + matching | **Sim, foi o melhor.** Separou as classes com pose parecida (81 matches bons na mesma classe contra 20 entre classes) e resistiu a rotação e desfoque |
| GLCM | **Em parte.** A energia diferiu (0,449 contra 0,228), mas por causa do conteúdo do recorte, não de uma textura própria |
| LBP | **Pouco.** Capturou bordas e microestruturas, mas os histogramas das classes ficaram parecidos |

**O que mais me surpreendeu:** eu esperava que os histogramas de cor fossem os mais úteis, mas, na imagem inteira, o fundo domina a contagem de pixels. O ORB funcionou melhor porque ignora a mesa lisa e foca nos pontos do boneco. A aquisição também pesou muito: as fotos com flash mudaram completamente as estatísticas globais, e a mudança de ângulo foi o que mais prejudicou o ORB.

**Limitação:** com 5 fotos por classe e poucos pares comparados, os resultados são indicações e não conclusões gerais.

## Como executar

Abra no Colab e, quando a célula de upload pedir, envie as 10 fotos da pasta [`dataset/`](../dataset/). O notebook organiza as imagens em pastas por classe automaticamente.
