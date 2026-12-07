# Treinamento de Redes Neurais com Transfer Learning

Este projeto foi desenvolvido para o desafio do bootcamp de Machine Learning da [DIO](https://dio.me).

## Sobre o projeto
O objetivo foi aplicar a técnica de **Transfer Learning** (Aprendizado por Transferência) para ensinar uma inteligência artificial a diferenciar fotos de **gatos e cachorros** (`cats_vs_dogs`).

Para ver a diferença na prática, o código compara dois caminhos:
1. Primeiro, treinamos uma rede neural simples do zero com poucas imagens.
2. Depois, usamos uma rede já pronta e muito maior (**VGG16**), reaproveitando o que ela já sabia e trocando apenas a camada final para as nossas 2 classes (gatos e cachorros).

## O que eu pratiquei aqui
- Uso do **Google Colab** para rodar códigos em Python na nuvem.
- Carregamento e organização de imagens usando o `tensorflow_datasets`.
- Separação dos dados em treino, validação e teste.
- Adaptação de um modelo pré-treinado (`VGG16` com Keras/TensorFlow) e ajuste de parâmetros como `epochs` e `batch_size`.
- Publicação do projeto no **GitHub**.

## Arquivo do projeto
- `Cópia_de_transfer_learning.ipynb`: Notebook com todo o código executado, gráficos de comparação e o teste final com uma imagem.
