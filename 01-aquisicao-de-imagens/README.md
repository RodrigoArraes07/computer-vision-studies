# Atividade 1: aquisição e representação de imagens

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RodrigoArraes07/computer-vision-studies/blob/main/01-aquisicao-de-imagens/atividade1-aquisicao.ipynb)

Nesta atividade, montei o mini dataset usado nas outras atividades e testei como as decisões de aquisição e de representação mudam uma imagem.

📓 Notebook: [`atividade1-aquisicao.ipynb`](atividade1-aquisicao.ipynb)

## O que fiz

- **Captura do dataset:** 10 fotos de dois bonecos de LEGO (Itachi e Kratos), com smartphone, variando iluminação (janela, lâmpada e flash), distância e ângulo.
- **Resolução:** versões com 100%, 50% e 20% da resolução original.
- **Espaços de cor:** a mesma imagem em RGB, HSV e escala de cinza.
- **Quantização:** versões com 256, 64, 32 e 2 níveis de cinza.
- **Formato de arquivo:** JPEG com compressão (qualidade 30) contra PNG sem perdas.
- **Estruturação:** organização das imagens em pastas por classe, com nomes padronizados.

## Resultados

- **Resolução:** com 20%, a imagem fica pixelada e os detalhes do rosto somem, mas a cor e a silhueta ainda bastam para separar as duas classes numa classificação simples.
- **Espaços de cor:** o HSV parece "errado" quando exibido diretamente, porque o `imshow` interpreta matiz, saturação e brilho como se fossem R, G e B.
- **Quantização:** até 64 níveis quase não há perda visível. Com 32 níveis, os reflexos da mesa perdem a transição suave, e com 2 níveis sobra só o preto e branco.
- **Formato:** o JPEG ficou com 30,90 KB e o PNG com 1.482,94 KB, quase 48 vezes maior. Nessa resolução, o JPEG mostra artefatos em blocos ao redor do cabelo.

## Como executar

Abra no Colab e, quando a célula de upload pedir, envie as fotos da pasta [`dataset/`](../dataset/).
