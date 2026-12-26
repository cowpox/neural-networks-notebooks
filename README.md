# Neural networks notebooks

**English** · [Português](README.pt-BR.md)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25648205.svg)](https://doi.org/10.5281/zenodo.25648205)

Python notebooks of an open course on artificial neural networks, in Portuguese and English. The course is free and is published at:

- <https://redesneurais.ia.br/> (Portuguese)
- <https://redesneurais.ia.br/en/> (English), also reachable at <https://ann.ia.br/>, which redirects to the English version

## The course

The course has 38 lessons in seven modules, from the McCulloch–Pitts neuron to unsupervised networks: foundations and data; geometry and calculus; error; a single neuron (Perceptron and Adaline); multilayer networks, gradient descent and backpropagation; learning without labels (PCA, autoencoders, VAE, Hebbian learning, Hopfield networks, self-organizing maps); applications and ethics.

On the site, each lesson has the full text with derivations, figures and references, interactive experiments that run in the browser, questions and flashcards. 35 lessons have a notebook: the code that reproduces the lesson's numbers and figures. The site shows each notebook already executed, with its outputs, and the numbers in the text were checked against those outputs.

## This repository

| Folder | Contents |
| --- | --- |
| `pt/` | the 35 notebooks in Portuguese |
| `en/` | the same 35 notebooks in English |
| `data/` | the dataset used by lesson 28, unmodified, with its attribution (CC BY 4.0) |

The English notebooks are translations of the Portuguese ones: text, comments and labels are translated, and the computations and numerical results are the same. A file has the same name in both folders.

The notebooks are generated from the course pages and copied here automatically whenever they change. Do not edit them here: corrections are made at the source and arrive in the next update. To report an error, open an issue.

## How to use

- **Google Colab:** use the "Open in Colab" button in the index below. Colab already has every library the notebooks use.
- **On your computer:** Python 3 with Jupyter, NumPy, SciPy, scikit-learn, pandas, matplotlib and PyTorch. The reference run used Python 3.11.

The files have no outputs: run the cells in order, starting with the setup cell. The notebook of lesson 28 uses a third-party dataset kept, unmodified, in [`data/`](data/README.md): when the file is not in the notebook's folder, the notebook downloads it from this repository, at a fixed commit, and checks its SHA-256.

## Index

### A. Foundations and data

| Lesson | Executed notebook | File | Colab |
| --- | --- | --- | --- |
| 02. [McCulloch–Pitts Neuron and Logic Gates](https://redesneurais.ia.br/en/lessons/mcculloch-pitts-neuron-logic-gates/) | [on the site](https://redesneurais.ia.br/en/notebooks/mcculloch-pitts-neuron-logic-gates/) | [`02_neuronio-mcp-portas-logicas.ipynb`](en/02_neuronio-mcp-portas-logicas.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/02_neuronio-mcp-portas-logicas.ipynb) |
| 03. [Instance Space](https://redesneurais.ia.br/en/lessons/instance-space/) | [on the site](https://redesneurais.ia.br/en/notebooks/instance-space/) | [`03_espaco-instancias.ipynb`](en/03_espaco-instancias.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/03_espaco-instancias.ipynb) |
| 04. [Datasets](https://redesneurais.ia.br/en/lessons/datasets/) | [on the site](https://redesneurais.ia.br/en/notebooks/datasets/) | [`04_conjuntos-dados.ipynb`](en/04_conjuntos-dados.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/04_conjuntos-dados.ipynb) |
| 05. [Feature Types](https://redesneurais.ia.br/en/lessons/feature-types/) | [on the site](https://redesneurais.ia.br/en/notebooks/feature-types/) | [`05_tipos-atributos.ipynb`](en/05_tipos-atributos.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/05_tipos-atributos.ipynb) |
| 06. [Target](https://redesneurais.ia.br/en/lessons/target/) | [on the site](https://redesneurais.ia.br/en/notebooks/target/) | [`06_atributo-alvo.ipynb`](en/06_atributo-alvo.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/06_atributo-alvo.ipynb) |

Lesson 01 has no notebook.

### B. Geometry and calculus

| Lesson | Executed notebook | File | Colab |
| --- | --- | --- | --- |
| 07. [Equation of a Line](https://redesneurais.ia.br/en/lessons/equation-of-a-line/) | [on the site](https://redesneurais.ia.br/en/notebooks/equation-of-a-line/) | [`07_equacao-reta.ipynb`](en/07_equacao-reta.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/07_equacao-reta.ipynb) |
| 08. [Derivative](https://redesneurais.ia.br/en/lessons/derivative/) | [on the site](https://redesneurais.ia.br/en/notebooks/derivative/) | [`08_derivada.ipynb`](en/08_derivada.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/08_derivada.ipynb) |
| 09. [Hyperplane](https://redesneurais.ia.br/en/lessons/hyperplane/) | [on the site](https://redesneurais.ia.br/en/notebooks/hyperplane/) | [`09_hiperplano.ipynb`](en/09_hiperplano.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/09_hiperplano.ipynb) |
| 10. [Linearly Separable Problems](https://redesneurais.ia.br/en/lessons/linearly-separable-problems/) | [on the site](https://redesneurais.ia.br/en/notebooks/linearly-separable-problems/) | [`10_problemas-linearmente-separaveis.ipynb`](en/10_problemas-linearmente-separaveis.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/10_problemas-linearmente-separaveis.ipynb) |
| 11. [Hypothesis Space](https://redesneurais.ia.br/en/lessons/hypothesis-space/) | [on the site](https://redesneurais.ia.br/en/notebooks/hypothesis-space/) | [`11_espaco-hipoteses.ipynb`](en/11_espaco-hipoteses.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/11_espaco-hipoteses.ipynb) |

### C. Error

| Lesson | Executed notebook | File | Colab |
| --- | --- | --- | --- |
| 12. [Types of Error](https://redesneurais.ia.br/en/lessons/types-of-error/) | [on the site](https://redesneurais.ia.br/en/notebooks/types-of-error/) | [`12_tipos-erro.ipynb`](en/12_tipos-erro.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/12_tipos-erro.ipynb) |
| 13. [Implications of the Types of Error in Real Datasets](https://redesneurais.ia.br/en/lessons/error-with-real-data/) | [on the site](https://redesneurais.ia.br/en/notebooks/error-with-real-data/) | [`13_implicacoes-erro-dados-reais.ipynb`](en/13_implicacoes-erro-dados-reais.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/13_implicacoes-erro-dados-reais.ipynb) |

### D. A single neuron

| Lesson | Executed notebook | File | Colab |
| --- | --- | --- | --- |
| 14. [Perceptron](https://redesneurais.ia.br/en/lessons/perceptron/) | [on the site](https://redesneurais.ia.br/en/notebooks/perceptron/) | [`14_perceptron.ipynb`](en/14_perceptron.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/14_perceptron.ipynb) |
| 15. [Adaline](https://redesneurais.ia.br/en/lessons/adaline/) | [on the site](https://redesneurais.ia.br/en/notebooks/adaline/) | [`15_adaline.ipynb`](en/15_adaline.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/15_adaline.ipynb) |
| 16. [Theoretical Limits of the Perceptron/Adaline](https://redesneurais.ia.br/en/lessons/theoretical-limits-perceptron-adaline/) | [on the site](https://redesneurais.ia.br/en/notebooks/theoretical-limits-perceptron-adaline/) | [`16_limites-teoricos-perceptron-adaline.ipynb`](en/16_limites-teoricos-perceptron-adaline.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/16_limites-teoricos-perceptron-adaline.ipynb) |

### E. Multilayer networks

| Lesson | Executed notebook | File | Colab |
| --- | --- | --- | --- |
| 17. [Role of Layers (Single Layer vs. Multiple Layers)](https://redesneurais.ia.br/en/lessons/role-of-layers/) | [on the site](https://redesneurais.ia.br/en/notebooks/role-of-layers/) | [`17_papel-camadas.ipynb`](en/17_papel-camadas.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/17_papel-camadas.ipynb) |
| 18. [Universal Function Approximators](https://redesneurais.ia.br/en/lessons/universal-approximators/) | [on the site](https://redesneurais.ia.br/en/notebooks/universal-approximators/) | [`18_aproximadores-universais.ipynb`](en/18_aproximadores-universais.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/18_aproximadores-universais.ipynb) |
| 19. [Gradient](https://redesneurais.ia.br/en/lessons/gradient/) | [on the site](https://redesneurais.ia.br/en/notebooks/gradient/) | [`19_gradiente.ipynb`](en/19_gradiente.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/19_gradiente.ipynb) |
| 20. [Gradient Descent Algorithm](https://redesneurais.ia.br/en/lessons/gradient-descent/) | [on the site](https://redesneurais.ia.br/en/notebooks/gradient-descent/) | [`20_gradiente-descendente.ipynb`](en/20_gradiente-descendente.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/20_gradiente-descendente.ipynb) |
| 21. [Error Function / Cost Function](https://redesneurais.ia.br/en/lessons/error-function/) | [on the site](https://redesneurais.ia.br/en/notebooks/error-function/) | [`21_funcao-erro.ipynb`](en/21_funcao-erro.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/21_funcao-erro.ipynb) |
| 22. [Error Surface, Local and Global Minima](https://redesneurais.ia.br/en/lessons/error-surface-minima/) | [on the site](https://redesneurais.ia.br/en/notebooks/error-surface-minima/) | [`22_superficie-erro-minimos.ipynb`](en/22_superficie-erro-minimos.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/22_superficie-erro-minimos.ipynb) |
| 23. [Multilayer Perceptron (MLP)](https://redesneurais.ia.br/en/lessons/multilayer-perceptron/) | [on the site](https://redesneurais.ia.br/en/notebooks/multilayer-perceptron/) | [`23_perceptron-multicamada.ipynb`](en/23_perceptron-multicamada.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/23_perceptron-multicamada.ipynb) |
| 24. [Activation Functions](https://redesneurais.ia.br/en/lessons/activation-functions/) | [on the site](https://redesneurais.ia.br/en/notebooks/activation-functions/) | [`24_funcoes-ativacao.ipynb`](en/24_funcoes-ativacao.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/24_funcoes-ativacao.ipynb) |
| 25. [Backpropagation (Backward Propagation of Errors)](https://redesneurais.ia.br/en/lessons/backpropagation/) | [on the site](https://redesneurais.ia.br/en/notebooks/backpropagation/) | [`25_backpropagation.ipynb`](en/25_backpropagation.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/25_backpropagation.ipynb) |
| 26. [PyTorch in Practice (Autograd, nn.Module, Optimizers)](https://redesneurais.ia.br/en/lessons/pytorch-in-practice/) | [on the site](https://redesneurais.ia.br/en/notebooks/pytorch-in-practice/) | [`26_pytorch-pratica.ipynb`](en/26_pytorch-pratica.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/26_pytorch-pratica.ipynb) |
| 27. [Network Nomenclature: Counting Layers and Components](https://redesneurais.ia.br/en/lessons/network-nomenclature/) | [on the site](https://redesneurais.ia.br/en/notebooks/network-nomenclature/) | [`27_nomenclatura-das-redes.ipynb`](en/27_nomenclatura-das-redes.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/27_nomenclatura-das-redes.ipynb) |

### F. Learning without labels

| Lesson | Executed notebook | File | Colab |
| --- | --- | --- | --- |
| 28. [PCA and Linear Dimensionality Reduction](https://redesneurais.ia.br/en/lessons/pca/) | [on the site](https://redesneurais.ia.br/en/notebooks/pca/) | [`28_pca.ipynb`](en/28_pca.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/28_pca.ipynb) |
| 29. [Intrinsic Dimensionality](https://redesneurais.ia.br/en/lessons/intrinsic-dimension/) | [on the site](https://redesneurais.ia.br/en/notebooks/intrinsic-dimension/) | [`29_dimensionalidade-intrinseca.ipynb`](en/29_dimensionalidade-intrinseca.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/29_dimensionalidade-intrinseca.ipynb) |
| 30. [Manifolds](https://redesneurais.ia.br/en/lessons/manifolds/) | [on the site](https://redesneurais.ia.br/en/notebooks/manifolds/) | [`30_manifolds.ipynb`](en/30_manifolds.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/30_manifolds.ipynb) |
| 31. [Unsupervised Artificial Neural Networks](https://redesneurais.ia.br/en/lessons/unsupervised-networks/) | [on the site](https://redesneurais.ia.br/en/notebooks/unsupervised-networks/) | [`31_redes-nao-supervisionadas.ipynb`](en/31_redes-nao-supervisionadas.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/31_redes-nao-supervisionadas.ipynb) |
| 32. [Autoassociative Artificial Neural Networks (Autoencoders)](https://redesneurais.ia.br/en/lessons/autoassociative-networks/) | [on the site](https://redesneurais.ia.br/en/notebooks/autoassociative-networks/) | [`32_redes-autoassociativas.ipynb`](en/32_redes-autoassociativas.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/32_redes-autoassociativas.ipynb) |
| 33. [Instance Synthesis](https://redesneurais.ia.br/en/lessons/instance-synthesis/) | [on the site](https://redesneurais.ia.br/en/notebooks/instance-synthesis/) | [`33_sintese-instancias.ipynb`](en/33_sintese-instancias.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/33_sintese-instancias.ipynb) |
| 34. [Hebbian Learning](https://redesneurais.ia.br/en/lessons/hebbian-learning/) | [on the site](https://redesneurais.ia.br/en/notebooks/hebbian-learning/) | [`34_aprendizado-hebbiano.ipynb`](en/34_aprendizado-hebbiano.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/34_aprendizado-hebbiano.ipynb) |
| 35. [Hopfield Networks](https://redesneurais.ia.br/en/lessons/hopfield-networks/) | [on the site](https://redesneurais.ia.br/en/notebooks/hopfield-networks/) | [`35_redes-hopfield.ipynb`](en/35_redes-hopfield.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/35_redes-hopfield.ipynb) |
| 36. [Self-Organizing Maps (SOM)](https://redesneurais.ia.br/en/lessons/self-organizing-maps/) | [on the site](https://redesneurais.ia.br/en/notebooks/self-organizing-maps/) | [`36_mapas-auto-organizaveis.ipynb`](en/36_mapas-auto-organizaveis.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/en/36_mapas-auto-organizaveis.ipynb) |

### G. Applications and society

Lessons 37 and 38 have no notebook.

## How to cite

The notebooks are published on Zenodo as *Artificial Neural Networks: Python Notebooks for an Interactive Bilingual Course*, version 1.0.0 (December 26, 2026). Cite the version you used:

- DOI of version 1.0.0: [10.5281/zenodo.25648205](https://doi.org/10.5281/zenodo.25648205)
- DOI for all versions (always resolves to the latest one): [10.5281/zenodo.25648204](https://doi.org/10.5281/zenodo.25648204)

APA:

> Brandao, A. L. U. (2026). *Artificial neural networks: Python notebooks for an interactive bilingual course* (Version 1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25648205

BibTeX:

```bibtex
@software{brandao2026notebooks,
  author    = {Brandao, Adriano Lucio Uchoa},
  title     = {Artificial Neural Networks: Python Notebooks for an Interactive Bilingual Course},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25648205},
  url       = {https://doi.org/10.5281/zenodo.25648205}
}
```

The same data are in [`CITATION.cff`](CITATION.cff); GitHub shows them in the "Cite this repository" menu. Other styles, including ABNT, are on the course's [About page](https://redesneurais.ia.br/en/about/#citar).

The course itself is a separate work on Zenodo. To cite it:

> Brandao, A. L. U. (2026). *Artificial neural networks: An interactive bilingual course* (Version 1.0.0) [Online course]. Zenodo. https://doi.org/10.5281/zenodo.25648183

(DOI for all versions of the course: [10.5281/zenodo.25648182](https://doi.org/10.5281/zenodo.25648182))

## License

- Code cells: MIT license ([`LICENSE`](LICENSE)).
- Text cells (Markdown): Creative Commons Attribution-NonCommercial 4.0 International, CC BY-NC 4.0 ([`LICENSE-content.md`](LICENSE-content.md)).
- Third-party material (a photo and some datasets) keeps its own license: see [`CREDITS.md`](CREDITS.md).

## Author

Adriano Lucio Uchoa Brandao, ORCID [0009-0000-2871-9787](https://orcid.org/0009-0000-2871-9787). The notebooks are the author's individual work.

How the course began, and the credits for resources adapted from an earlier project, are on the course's [About page](https://redesneurais.ia.br/en/about/#origem).
