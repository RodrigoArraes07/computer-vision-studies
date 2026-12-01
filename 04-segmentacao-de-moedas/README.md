# Atividade 4: segmentação e contagem de moedas

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RodrigoArraes07/computer-vision-studies/blob/main/04-segmentacao-de-moedas/atividade4-segmentacao.ipynb)

Nesta atividade, montei um pipeline completo de análise de imagens: segmentar os objetos, refinar a máscara com morfologia, identificar cada objeto e extrair suas características. A imagem é a de moedas do scikit-image (`skimage.data.coins`), que tem objetos parecidos e um fundo com iluminação desigual.

📓 Notebook: [`atividade4-segmentacao.ipynb`](atividade4-segmentacao.ipynb)

## Pipeline

```mermaid
flowchart LR
    A[Imagem original] --> B[Correção da<br/>iluminação de fundo]
    B --> C[Limiarização<br/>Otsu]
    C --> D[Morfologia<br/>fechamento]
    D --> E[Componentes<br/>conectados]
    E --> F[Extração de<br/>características]
```

## O que fiz

- **Segmentação:** testei o Otsu direto e, depois, o Otsu sobre a imagem com a iluminação de fundo estimada e subtraída.
- **Morfologia:** comparei erosão, dilatação, abertura, fechamento e abertura seguida de fechamento, medindo os pixels e os buracos de cada máscara.
- **Identificação:** rotulei os componentes conectados e removi fragmentos pequenos de borda.
- **Características:** área, diâmetro equivalente, circularidade, brilho médio e posição de cada moeda, em tabela e gráficos.

## Resultados

- **Segmentação:** o Otsu direto falhou na fileira de cima, porque o fundo mais claro foi confundido com moeda. Só funcionou bem depois da correção de fundo.
- **Morfologia:** o fechamento sozinho foi a melhor opção, porque fechou os buracos sem alterar o contorno das moedas.
- **Contagem:** o pipeline encontrou as **24 moedas**, depois de remover dois fragmentos de canto.
- **Características:** a área (de 1.092 a 3.092 pixels) e o diâmetro são as medidas que mais diferenciam as moedas. A circularidade ficou entre 0,88 e 0,94 em 23 delas. A única fora do padrão (0,65) foi uma moeda de canto que herdou um pedaço de fundo da segmentação, o que mostrou como um erro numa etapa aparece nas seguintes.
- **Limitação:** alguns parâmetros, como a área mínima de 300 pixels e o raio do elemento estruturante, foram ajustados para esta imagem e precisariam de ajuste para outras fotos.

## Como executar

Abra no Colab e execute todas as células. A imagem já vem no scikit-image, sem necessidade de upload.
