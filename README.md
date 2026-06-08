# 🎯 Detecção de Objetos — YOLOv8

Detecção de objetos em imagens usando YOLOv8, modelo estado da arte capaz de identificar 80 categorias de objetos do mundo real em tempo real.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccasnn/deteccao-objetos/blob/main/deteccao_objetos.ipynb)

> ⚡ Ative a GPU no Colab: **Runtime > Change runtime type > GPU**

## Como funciona

O YOLO (You Only Look Once) analisa a imagem inteira de uma vez — diferente de abordagens anteriores que varriam a imagem em janelas. A rede divide a imagem em uma grade e cada célula prevê simultaneamente a classe do objeto, a posição e o tamanho da bounding box. Isso torna o YOLO extremamente rápido, capaz de rodar em tempo real.

O modelo `yolov8n` (nano) foi pré-treinado no dataset COCO com 80 categorias — pessoas, veículos, animais, móveis, eletrônicos e muito mais. Nenhum treinamento adicional foi necessário.

## Base de conhecimento

Dataset COCO — 80 categorias de objetos do mundo real:

`pessoa · carro · ônibus · cachorro · gato · cadeira · celular · bicicleta · avião · ...`

## Resultados

Objetos detectados nas imagens de teste:
- **Imagem 1** (rua com ônibus) — ônibus, pessoas
- **Imagem 2** (Zidane) — pessoas

## Tecnologias

- Python 3
- Ultralytics YOLOv8 — detecção de objetos
- OpenCV — processamento de imagens
- PIL — carregamento de imagens
- matplotlib — visualizações

## Como rodar

1. Ative a GPU: **Runtime > Change runtime type > GPU**
2. Clique no badge **Open in Colab** acima
3. Vá em `Runtime > Run all`
4. O modelo YOLOv8 é baixado automaticamente

## Resultado

### Detecções
![Detecção YOLO](deteccao_yolo.png)

### Objetos mais detectados
![Objetos Detectados](objetos_detectados.png)
