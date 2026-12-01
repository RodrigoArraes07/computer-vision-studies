# Atividade 3: filtragem no domínio da frequência

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RodrigoArraes07/computer-vision-studies/blob/main/03-dominio-da-frequencia/atividade3-dominio-da-frequencia.ipynb)

Nesta atividade, adicionei ruído a duas imagens do dataset e usei filtros no domínio da frequência para reduzir o ruído e realçar detalhes.

📓 Notebook: [`atividade3-dominio-da-frequencia.ipynb`](atividade3-dominio-da-frequencia.ipynb)

## O que fiz

- **Ruído:** inseri ruído gaussiano e ruído sal-e-pimenta (5% dos pixels) em um recorte de cada classe.
- **Transformada de Fourier:** levei as imagens para o domínio da frequência com a FFT.
- **Passa-baixa gaussiano:** testei valores diferentes de sigma para reduzir o ruído.
- **Passa-alta gaussiano:** realcei bordas e detalhes finos.
- **Comparação final:** tabela com o resultado de cada etapa para as duas imagens.

## Resultados

- **Qual ruído degradou mais:** o sal-e-pimenta chama mais atenção, mas o gaussiano foi mais prejudicial, porque afeta todos os pixels e reduz a nitidez da imagem inteira. O sal-e-pimenta deixou 95% dos pixels intactos.
- **Passa-baixa:** com σ = 15, o filtro removeu quase todo o ruído, mas apagou detalhes como as rachaduras do rosto do Itachi. Com σ = 50, o equilíbrio foi melhor: boa parte do ruído saiu e os traços continuaram reconhecíveis. Ou seja, o passa-baixa troca ruído por perda de detalhe, e o sigma controla essa troca.
- **Passa-alta:** destacou o contorno do cabelo, do rosto e as rachaduras como linhas claras, e deixou as regiões uniformes escuras.
- **Resolução:** o recorte do Kratos tem só 83 x 83 pixels, e o ruído foi visivelmente mais agressivo nele do que no recorte maior do Itachi.

## Como executar

Abra no Colab e, quando a célula de upload pedir, envie as imagens da pasta [`imagens/`](imagens/).
