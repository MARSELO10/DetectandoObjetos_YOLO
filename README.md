---------------![emptyCat(1)](https://github.com/user-attachments/assets/106d6773-6d8b-4d5b-a407-050d64b93c85)---------------

---

# 😼🐈 Treinamento de Rede YOLO - Dataset Gatos

[![Python](https://img.shields.io/badge/Python-3.12.6-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)]()

---

## 📋 - Descrição 

Este projeto é uma tarefa dada aos estudantes do BairesDev - Machine Learning Training, um bootcamp da plataforma [DIO](https://www.dio.me/).

---

## 🎯 - Sobre o Projeto de Treinamento de rede YOLO

Este projeto implementa um pipeline completo de visão computacional utilizando a tecnologia YOLOv8 para detecção de gatos em imagens.

O dataset utilizado é o Oxford-IIIT Pet Dataset, que contém cães e gatos de diversas raças. O código faz a conversão automática das anotações originais do dataset para o formato YOLO, filtrando apenas as classes correspondentes a gatos.

O projeto permite total flexibilidade para ajustes no modelo, dataset e métricas, tornando-o ideal para aprendizado em detecção de objetos e para criação de sistemas reais de classificação automática de imagens de gatos.

---

## 🚀 Funcionalidades

* ✅ Download automático do dataset Oxford-IIIT Pet
* ✅ Extração e organização das imagens em pastas de treino e validação
* ✅ Conversão automática das anotações XML para o formato YOLO
* ✅ Filtragem para manter apenas a classe gato
* ✅ Treinamento do modelo YOLOv8 (arquitetura ajustável: n, s, m, l, x)
* ✅ Teste do modelo em imagens reais do conjunto de validação
* ✅ Visualização das predições com bounding boxes desenhadas sobre os gatos

---

## 📁 Instrução de Uso Google Collab

1- Todas as instruções estão documentadas no próprio arquivo do Colab.

2.1- O dataset Oxford-IIIT Pet será baixado automaticamente.

2.2- As imagens e anotações serão extraídas e convertidas para o formato YOLO.

2.3- O modelo YOLOv8 será treinado com as imagens organizadas em treino (80%) e validação (20%).

3- Conseguimos ver como o modelo enxerga a imagem

<img width="808" height="548" alt="visaoYOLO" src="https://github.com/user-attachments/assets/bf22b6ca-882d-4849-8b8f-2567a7d4ee4b" />

Na imagem vemos que ele consegue identificar aonde está o gato e a confiança que ele tem que é um gato, coloca ele como na classe cat e tem a confiança de 91% de ser um gato

---

## 🛠️ Tecnologias Utilizadas

* Python
* Ultralytics YOLO (treinamento e inferência de modelos YOLOv8)
* OpenCV (leitura, manipulação e exibição de imagens)
* Matplotlib (visualização das predições e bounding boxes)
* tqdm (barra de progresso durante processamento de imagens)
* Shutil / OS / Zipfile (manipulação de arquivos e organização do dataset)
* Google Colab / Jupyter Notebook (ambiente de execução e experimentação)

---

## 📁 Estrutura do Projeto

```

projeto
├── YOLODatasetPreparer (class)            # Classe para preparar dataset no formato YOLO
│   ├── __init__()                         # Define paths de dataset, subsets e cria pastas
│   ├── convert_bbox()                     # Converte bounding box VOC para YOLO
│   ├── split_dataset()                    # Divide imagens em treino e validação
│   ├── process_annotations()              # Processa anotações XML e gera labels YOLO
│   ├── save_image_and_label()             # Salva imagens e labels convertidos
│   ├── generate_yaml()                    # Cria arquivo data.yaml para treinamento YOLO
│   └── prepare()                          # Executa toda a preparação do dataset
│
└── main (sequência do script)             # Cria instância de YOLODatasetPreparer e chama .prepare()

```

---

## 📊 Aplicações em Visão Computacional

* Detecção de gatos em imagens
* Conversão das anotações originais para o formato YOLO
* Treinamento de modelos YOLOv8 em diferentes tamanhos
* Ajuste de hiperparâmetros (épocas, tamanho da imagem, batch size, confiança mínima).
* Visualização da predição em imagens reais do dataset.

---

## 🤝 Patrocinadores ou Afins

- [DIO](https://www.dio.me/): plataforma de cursos e bootcamps online.
- [Baires Dev](https://www.bairesdev.com/): A BairesDev é uma empresa multinacional americana de outsourcing de TI e desenvolvimento de software
- [Matplotlib](https://matplotlib.org/): Biblioteca para criação de gráficos de métricas e comparação de modelos.
- [Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/):Conjunto de dados contendo imagens e anotações de 37 raças de cães e gatos, usado para treinar o modelo de detecção.
- [Ultralytics YOLO](https://docs.ultralytics.com/pt/):Framework que implementa os modelos YOLOv8 para tarefas de detecção, segmentação e classificação.
- [OpenCV](https://opencv.org/):Biblioteca de visão computacional utilizada para manipulação e exibição de imagens.
- [TQDM](https://tqdm.github.io/): Ferramenta para exibir barras de progresso durante o pré-processamento e conversão das anotações.
- [Python](https://www.python.org/): Linguagem de programação utilizada em todo o projeto.
- [Google Collab](https://colab.google/): O Google Colab (ou Colaboratory) é um ambiente de desenvolvimento integrado (IDE) gratuito e baseado em nuvem que permite escrever e executar código Python diretamente no navegador, sem necessidade de instalação ou configuração.

---

# Contribuição

Contribuições são bem-vindas!\
Se você encontrar algum problema ou tiver sugestões de melhorias, por favor abra uma **issue** ou envie um **pull request** para o repositório.\
Ao contribuir para este projeto, siga as convenções de commits e envie suas alterações em um **branch** ou **file** separado.\
Saiba mais sobre o código de conduta acessando o link: [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

---

# Licença

Este repositório possui licença [MIT](https://github.com/MARSELO10/DetectandoObjetos_YOLO)
