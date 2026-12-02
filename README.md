# Cálculo Numérico — UNIFESP

Atividades da disciplina de Cálculo Numérico (Profa. Raquel Lobosco), do Bacharelado em Ciência e Tecnologia da UNIFESP, em São José dos Campos.

**Autor:** Felipe Yuta Ueno

## Conteúdo

| Notebook | Tema | Principais tópicos |
|---|---|---|
| [Atividade 1](Atividade%201.ipynb) | Erros numéricos | Arredondamento e truncamento; erros absoluto e relativo; Hagen-Poiseuille; escoamento em nanocateter |
| [Atividade 2](Atividade%202.ipynb) | Simulação de escoamento | Estabilidade, passo de tempo, refinamento de malha e perfil de velocidade |
| [Atividade 3](Atividade%203.ipynb) | Raízes de funções | Bisseção, Newton e secante, com animações |
| [Atividade 4](Atividade%204.ipynb) | Sistemas lineares (métodos diretos) | Eliminação de Gauss, pivoteamento parcial e decomposição LU |
| [Atividade 5](Atividade%205.ipynb) | Lista de exercícios | Eliminação de Gauss e modelo de balanço térmico |
| [Atividade 6](Atividade%206.ipynb) | Métodos iterativos | Gauss-Seidel |
| [Atividade 8](Atividade%208.ipynb) | Interpolação | Splines, nós de Chebyshev, ruído e análise de erros |

## Tecnologias

Python, Jupyter/Google Colab, NumPy, pandas, Matplotlib, SciPy, Pillow e imageio.

## Como executar

**No Google Colab:** acesse [colab.research.google.com](https://colab.research.google.com), vá em *Arquivo → Abrir notebook → GitHub* e cole o endereço deste repositório.

**Localmente:**

```bash
git clone https://github.com/FelipeYutaUeno/Calculo_Numerico.git
cd Calculo_Numerico
pip install numpy pandas matplotlib scipy pillow imageio jupyter
jupyter notebook
```

## Visualizações

![Escoamento em um nanocateter](nanocateter.gif)

![Quadro-síntese](quadro_sintese.png)

## Outros arquivos

- `index.html`: página sobre eliminação de Gauss, passo a passo
- `Stencil 1.pdf` e `Stencil 2.pdf`: material complementar
