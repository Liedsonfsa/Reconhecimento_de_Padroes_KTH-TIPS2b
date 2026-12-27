# 🖼️ Classificação de Texturas com Descritores de Imagens e Aprendizado de Máquina

Este projeto tem como objetivo investigar e comparar diferentes descritores de características visuais na tarefa de **classificação de texturas**, utilizando técnicas tradicionais de Processamento Digital de Imagens e algoritmos de Aprendizado de Máquina.

O experimento utiliza a base de imagens **KTH-TIPS2-b**, extraindo características por meio dos descritores GLCM (Gray-Level Co-occurrence Matrix), LBP (Local Binary Patterns) e Gabor. Posteriormente, diferentes classificadores são avaliados para identificar quais combinações de representação e algoritmo apresentam os melhores resultados.

## 🎯 Objetivos

- Investigar a capacidade de diferentes descritores na representação de texturas.
- Comparar descritores individuais e combinações de características.
- Avaliar diferentes algoritmos de classificação.
- Investigar o impacto da combinação de descritores no desempenho da classificação.
- Comparar os resultados utilizando métricas de avaliação de modelos multiclasse.

## 📚 Base de dados

O experimento utiliza a base **KTH-TIPS2-b**, composta por imagens de diferentes materiais e texturas.

A base contém 11 classes, distribuídas igualmente entre as categorias, totalizando 4.752 imagens.

| Classe | Quantidade de imagens |
|---|---:|
| Aluminium Foil | 432 |
| Brown Bread | 432 |
| Corduroy | 432 |
| Cork | 432 |
| Cotton | 432 |
| Cracker | 432 |
| Lettuce Leaf | 432 |
| Linen | 432 |
| White Bread | 432 |
| Wood | 432 |
| Wool | 432 |
| **Total** | **4.752** |

Cada classe possui quatro amostras, identificadas como `sample_a`, `sample_b`, `sample_c` e `sample_d`.

**Fonte:** [KTH-TIPS2-b Dataset](https://www.csc.kth.se/cvap/databases/kth-tips/)

## 🧪 Metodologia

O experimento está organizado em quatro etapas principais:

1. Preparação e organização da base de imagens.
2. Extração de características utilizando diferentes descritores.
3. Treinamento e avaliação dos classificadores.
4. Análise comparativa dos resultados.

### 1. Pré-processamento

As imagens são carregadas, redimensionadas para a resolução de 128 × 128 pixels e convertidas para escala de cinza.

Essa etapa padroniza as dimensões das imagens e prepara os dados para a extração de características.

### 2. Extração de características

Foram utilizados três descritores individuais e duas combinações de características.

| Descritor | Descrição | Quantidade de atributos |
|---|---|---:|
| GLCM | Representa relações espaciais entre níveis de cinza. | 12 |
| LBP | Descreve padrões locais de textura. | 26 |
| Gabor | Analisa respostas de filtros em diferentes orientações e frequências. | 24 |
| GLCM + LBP | Combina características estatísticas e padrões locais. | 38 |
| Todos | Combina GLCM, LBP e Gabor. | 62 |

**Configurações utilizadas:**

- **GLCM:** distâncias 1, 2 e 4; quatro orientações; seis propriedades estatísticas: contraste, dissimilaridade, homogeneidade, energia, correlação e ASM. Para cada propriedade são calculadas média e desvio-padrão.
- **LBP:** 24 pontos, raio 3 e método `uniform`, resultando em um histograma de 26 atributos.
- **Gabor:** comprimentos de onda 4, 8 e 16, combinados com quatro orientações. São calculadas média e desvio-padrão das respostas dos filtros.

### 3. Classificadores

Foram utilizados quatro algoritmos de aprendizado de máquina:

| Classificador | Configuração |
|---|---|
| KNN | 5 vizinhos |
| SVM | Kernel RBF, C = 10 e gamma = scale |
| Naive Bayes | Gaussian Naive Bayes |
| Random Forest | 300 árvores e class_weight = balanced |

A padronização dos atributos com `StandardScaler` é aplicada aos classificadores KNN, SVM e Naive Bayes por meio de pipelines.

### 4. Avaliação dos modelos

Para avaliar os classificadores, foi utilizada a validação cruzada **GroupKFold com quatro divisões (4-Fold)**.

A separação dos dados considera os identificadores das amostras, garantindo que imagens pertencentes ao mesmo grupo não sejam distribuídas simultaneamente entre treinamento e teste.

Foram utilizadas as seguintes métricas:

- **Accuracy:** proporção de classificações corretas.
- **Precision:** precisão média entre as classes.
- **Recall:** capacidade de identificar corretamente os elementos de cada classe.
- **IoU:** interseção sobre união entre as classes reais e preditas.
- **Dice:** medida de similaridade entre as classes reais e preditas.

As métricas são calculadas por classe e agregadas por média macro, considerando as 11 categorias.

## 📊 Resultados experimentais

A melhor combinação identificada no experimento foi **GLCM + LBP utilizando SVM com kernel RBF**.

<text weight="medium" size="sm" color="secondary">Melhor combinação — resultados médios dos quatro folds</text>

| Métrica | Resultado |
|---|---:|
| Accuracy | 70,12% |
| Precision | 69,50% |
| Recall | 70,12% |
| IoU | 57,96% |
| Dice | 68,51% |

### Comparação das melhores combinações

| Descritor | Classificador | Accuracy | Dice |
|---|---|---:|---:|
| GLCM + LBP | SVM | 70,12% | 68,51% |
| GLCM + LBP | Random Forest | 66,69% | 64,46% |
| Todos | SVM | 66,20% | 64,32% |
| Todos | Random Forest | 65,07% | 62,83% |
| GLCM + LBP | KNN | 64,75% | 62,48% |

Os resultados indicam que a combinação de GLCM e LBP apresentou o melhor desempenho entre as representações avaliadas. A inclusão dos atributos Gabor não proporcionou uma melhoria na classificação em relação à combinação GLCM + LBP neste experimento.

Também foram geradas matrizes de confusão e métricas individuais por classe para permitir uma análise mais detalhada dos resultados.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem de programação |
| OpenCV | Processamento e manipulação de imagens |
| NumPy | Operações numéricas |
| Pandas | Organização e análise dos dados |
| Scikit-image | Extração de características GLCM e LBP |
| Scikit-learn | Classificação e avaliação dos modelos |
| Matplotlib | Visualização dos resultados |
| Seaborn | Construção de gráficos |
| Jupyter Notebook | Desenvolvimento e execução do experimento |
| tqdm | Acompanhamento do processamento |

## 📁 Estrutura do projeto

```text
projeto/
│
├── data/
│   ├── kth-tips2-b_col_200x200.tar
│   └── kth-tips2-b/
│
├── outputs/
│   ├── comparacao_descritores_classificadores.csv
│   └── metricas_por_classe.csv
│
├── main.ipynb
└── README.md
```

**Observação:** os diretórios `data/` e `outputs/` são criados automaticamente durante a execução do notebook. O conjunto de imagens também é baixado automaticamente caso ainda não esteja disponível localmente.

## 🚀 Como executar o projeto

### Pré-requisitos

- Python 3.10 ou superior.
- Git.
- Jupyter Notebook ou JupyterLab.

### 1. Clonar o repositório

```bash
git clone https://github.com/Liedsonfsa/Reconhecimento_de_Padroes_KTH-TIPS2b.git
```

### 2. Acessar o diretório

```bash
cd Reconhecimento_de_Padroes_KTH-TIPS2b
```

### 3. Criar um ambiente virtual

Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 4. Instalar as dependências

```bash
pip install numpy pandas opencv-python scikit-image scikit-learn matplotlib seaborn tqdm jupyter
```

### 5. Iniciar o Jupyter Notebook

```bash
jupyter notebook
```

Abra o arquivo `main.ipynb` e execute as células sequencialmente.

## 🔬 Replicação do experimento

Esta seção descreve os procedimentos necessários para reproduzir o experimento e obter os resultados apresentados neste repositório.

### 1. Preparação da base de dados

O notebook realiza automaticamente o download da base KTH-TIPS2-b a partir do endereço:

```text
https://www.csc.kth.se/cvap/databases/kth-tips/kth-tips2-b_col_200x200.tar
```

O arquivo é armazenado no diretório `data/` e extraído automaticamente.

Caso a base já esteja disponível, o notebook utiliza os arquivos locais.

### 2. Configuração experimental

Para manter a consistência entre as execuções, foram definidas as seguintes configurações:

| Parâmetro | Valor |
|---|---|
| Semente aleatória | 42 |
| Dimensão das imagens | 128 × 128 |
| Número de classes | 11 |
| Quantidade de imagens | 4.752 |
| Número de amostras por classe | 4 |
| Validação cruzada | GroupKFold |
| Número de folds | 4 |

A semente aleatória é configurada utilizando:

```python
SEED = 42
np.random.seed(SEED)
```

### 3. Extração dos descritores

Para cada imagem, são extraídos os atributos dos cinco tipos de representação:

```python
descriptor_names = [
    "GLCM",
    "LBP",
    "Gabor",
    "GLCM+LBP",
    "Todos"
]
```

A extração é realizada individualmente para cada imagem e os vetores resultantes são organizados em uma estrutura de dados para utilização na etapa de classificação.

### 4. Separação dos dados

A validação cruzada utiliza quatro grupos, correspondentes às amostras identificadas na base.

```python
cv = GroupKFold(n_splits=4)
```

Em cada divisão, uma amostra é utilizada para teste, enquanto as outras três são destinadas ao treinamento.

A utilização dos grupos evita que imagens de uma mesma amostra estejam presentes simultaneamente nos conjuntos de treinamento e teste.

### 5. Treinamento e avaliação

Cada representação é avaliada utilizando os quatro classificadores definidos no experimento.

Isso resulta em:

- 5 representações de características;
- 4 classificadores;
- 4 divisões de validação cruzada.

Portanto, são realizadas **80 avaliações de modelos** ao longo do experimento.

As métricas são calculadas para cada fold e posteriormente agregadas pela média dos resultados.

### 6. Geração dos resultados

Ao final da execução, o notebook apresenta:

- Comparação entre descritores e classificadores.
- Gráficos comparativos das métricas.
- Matriz de confusão da melhor combinação.
- Métricas individuais por classe.
- Comparação de IoU e Dice entre as classes.

Os resultados tabulares são exportados automaticamente para o diretório `outputs/`:

```text
outputs/
├── comparacao_descritores_classificadores.csv
└── metricas_por_classe.csv
```

Para reproduzir o experimento integralmente, execute todas as células do notebook `main.ipynb`, na ordem apresentada.

## 📈 Visualizações

Durante a execução, são produzidas visualizações para auxiliar na interpretação dos resultados, incluindo:

- Exemplos de imagens pertencentes às classes da base.
- Comparação de Accuracy, Precision, Recall, IoU e Dice.
- Matriz de confusão da melhor combinação.
- Gráficos de IoU e Dice por classe.

## 👨‍💻 Autor

**Liedson**

- GitHub: [@Liedsonfsa](https://github.com/Liedsonfsa)

## 📄 Referências

- KTH-TIPS2-b: [KTH Textures Database](https://www.csc.kth.se/cvap/databases/kth-tips/)
- OpenCV: [Documentação oficial](https://docs.opencv.org/)
- Scikit-image: [Documentação oficial](https://scikit-image.org/)
- Scikit-learn: [Documentação oficial](https://scikit-learn.org/)

## ⚖️ Considerações finais

Este projeto apresenta uma investigação experimental sobre a utilização de descritores tradicionais de textura na classificação de imagens. A comparação entre diferentes representações e classificadores permite analisar como a escolha dos atributos influencia o desempenho dos modelos, contribuindo para a compreensão de técnicas clássicas de processamento digital de imagens e reconhecimento de padrões.