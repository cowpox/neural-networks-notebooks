# Notebooks de redes neurais

[English](README.md) · **Português**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25648205.svg)](https://doi.org/10.5281/zenodo.25648205)

Notebooks em Python de um curso aberto de redes neurais artificiais, em português e em inglês. O curso é gratuito e está publicado em:

- <https://redesneurais.ia.br/> (português)
- <https://redesneurais.ia.br/en/> (inglês), também pelo endereço <https://ann.ia.br/>, que redireciona para a versão em inglês

## O curso

O curso tem 38 aulas em sete módulos, do neurônio de McCulloch-Pitts às redes não supervisionadas: fundamentos e dados; geometria e cálculo; erro; um neurônio (Perceptron e Adaline); redes multicamadas, gradiente descendente e backpropagation; aprendizado sem rótulos (PCA, autoencoders, VAE, aprendizado hebbiano, redes de Hopfield, mapas auto-organizáveis); aplicações e ética.

No site, cada aula tem o texto completo, com as deduções, as figuras e as referências, experimentos interativos que rodam no navegador, questões e flashcards. 35 aulas têm um notebook: o código que reproduz os números e as figuras da aula. O site mostra cada notebook já executado, com as saídas, e os números do texto foram conferidos contra essas saídas.

## Este repositório

| Pasta | Conteúdo |
| --- | --- |
| `pt/` | os 35 notebooks em português |
| `en/` | os mesmos 35 notebooks em inglês |
| `data/` | o conjunto de dados usado pela aula 28, sem alterações, com a atribuição (CC BY 4.0) |

Os notebooks em inglês são traduções dos notebooks em português: o texto, os comentários e os rótulos são traduzidos, e as contas e os resultados numéricos são os mesmos. Um arquivo tem o mesmo nome nas duas pastas.

Os notebooks são gerados a partir das páginas do curso e copiados para cá automaticamente quando mudam. Não os edite aqui: as correções são feitas na origem e chegam na atualização seguinte. Para avisar de um erro, abra uma issue.

## Como usar

- **Google Colab:** use o botão "Abrir no Colab" do índice abaixo. O Colab já tem todas as bibliotecas que os notebooks usam.
- **No seu computador:** Python 3 com Jupyter, NumPy, SciPy, scikit-learn, pandas, matplotlib e PyTorch. A execução de referência usou o Python 3.11.

Os arquivos vêm sem as saídas: rode as células em ordem, começando pela de preparação. O notebook da aula 28 usa um conjunto de dados de terceiros guardado, sem alterações, em [`data/`](data/README.md): quando o arquivo não está na pasta do notebook, ele o baixa deste repositório, num commit fixo, e confere o SHA-256.

## Índice

### A. Fundamentos e dados

| Aula | Notebook executado | Arquivo | Colab |
| --- | --- | --- | --- |
| 02. [Neurônio de McCulloch-Pitts e Portas Lógicas](https://redesneurais.ia.br/aulas/neuronio-mcp-portas-logicas/) | [no site](https://redesneurais.ia.br/notebooks/neuronio-mcp-portas-logicas/) | [`02_neuronio-mcp-portas-logicas.ipynb`](pt/02_neuronio-mcp-portas-logicas.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/02_neuronio-mcp-portas-logicas.ipynb) |
| 03. [Espaço de Instâncias](https://redesneurais.ia.br/aulas/espaco-instancias/) | [no site](https://redesneurais.ia.br/notebooks/espaco-instancias/) | [`03_espaco-instancias.ipynb`](pt/03_espaco-instancias.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/03_espaco-instancias.ipynb) |
| 04. [Conjuntos de Dados](https://redesneurais.ia.br/aulas/conjuntos-dados/) | [no site](https://redesneurais.ia.br/notebooks/conjuntos-dados/) | [`04_conjuntos-dados.ipynb`](pt/04_conjuntos-dados.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/04_conjuntos-dados.ipynb) |
| 05. [Tipos de Atributos](https://redesneurais.ia.br/aulas/tipos-atributos/) | [no site](https://redesneurais.ia.br/notebooks/tipos-atributos/) | [`05_tipos-atributos.ipynb`](pt/05_tipos-atributos.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/05_tipos-atributos.ipynb) |
| 06. [Atributo Alvo](https://redesneurais.ia.br/aulas/atributo-alvo/) | [no site](https://redesneurais.ia.br/notebooks/atributo-alvo/) | [`06_atributo-alvo.ipynb`](pt/06_atributo-alvo.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/06_atributo-alvo.ipynb) |

A aula 01 não tem notebook.

### B. Geometria e cálculo

| Aula | Notebook executado | Arquivo | Colab |
| --- | --- | --- | --- |
| 07. [Equação da Reta](https://redesneurais.ia.br/aulas/equacao-reta/) | [no site](https://redesneurais.ia.br/notebooks/equacao-reta/) | [`07_equacao-reta.ipynb`](pt/07_equacao-reta.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/07_equacao-reta.ipynb) |
| 08. [Derivada](https://redesneurais.ia.br/aulas/derivada/) | [no site](https://redesneurais.ia.br/notebooks/derivada/) | [`08_derivada.ipynb`](pt/08_derivada.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/08_derivada.ipynb) |
| 09. [Hiperplano](https://redesneurais.ia.br/aulas/hiperplano/) | [no site](https://redesneurais.ia.br/notebooks/hiperplano/) | [`09_hiperplano.ipynb`](pt/09_hiperplano.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/09_hiperplano.ipynb) |
| 10. [Problemas Linearmente Separáveis](https://redesneurais.ia.br/aulas/problemas-linearmente-separaveis/) | [no site](https://redesneurais.ia.br/notebooks/problemas-linearmente-separaveis/) | [`10_problemas-linearmente-separaveis.ipynb`](pt/10_problemas-linearmente-separaveis.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/10_problemas-linearmente-separaveis.ipynb) |
| 11. [Espaço de Hipóteses](https://redesneurais.ia.br/aulas/espaco-hipoteses/) | [no site](https://redesneurais.ia.br/notebooks/espaco-hipoteses/) | [`11_espaco-hipoteses.ipynb`](pt/11_espaco-hipoteses.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/11_espaco-hipoteses.ipynb) |

### C. Erro

| Aula | Notebook executado | Arquivo | Colab |
| --- | --- | --- | --- |
| 12. [Tipos de Erro](https://redesneurais.ia.br/aulas/tipos-erro/) | [no site](https://redesneurais.ia.br/notebooks/tipos-erro/) | [`12_tipos-erro.ipynb`](pt/12_tipos-erro.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/12_tipos-erro.ipynb) |
| 13. [Implicações dos Tipos de Erro em Conjuntos de Dados Reais](https://redesneurais.ia.br/aulas/implicacoes-erro-dados-reais/) | [no site](https://redesneurais.ia.br/notebooks/implicacoes-erro-dados-reais/) | [`13_implicacoes-erro-dados-reais.ipynb`](pt/13_implicacoes-erro-dados-reais.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/13_implicacoes-erro-dados-reais.ipynb) |

### D. Um neurônio

| Aula | Notebook executado | Arquivo | Colab |
| --- | --- | --- | --- |
| 14. [Perceptron](https://redesneurais.ia.br/aulas/perceptron/) | [no site](https://redesneurais.ia.br/notebooks/perceptron/) | [`14_perceptron.ipynb`](pt/14_perceptron.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/14_perceptron.ipynb) |
| 15. [Adaline](https://redesneurais.ia.br/aulas/adaline/) | [no site](https://redesneurais.ia.br/notebooks/adaline/) | [`15_adaline.ipynb`](pt/15_adaline.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/15_adaline.ipynb) |
| 16. [Limites Teóricos do Perceptron/Adaline](https://redesneurais.ia.br/aulas/limites-teoricos-perceptron-adaline/) | [no site](https://redesneurais.ia.br/notebooks/limites-teoricos-perceptron-adaline/) | [`16_limites-teoricos-perceptron-adaline.ipynb`](pt/16_limites-teoricos-perceptron-adaline.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/16_limites-teoricos-perceptron-adaline.ipynb) |

### E. Redes multicamadas

| Aula | Notebook executado | Arquivo | Colab |
| --- | --- | --- | --- |
| 17. [Papel das Camadas (Camada Única vs. Múltiplas Camadas)](https://redesneurais.ia.br/aulas/papel-camadas/) | [no site](https://redesneurais.ia.br/notebooks/papel-camadas/) | [`17_papel-camadas.ipynb`](pt/17_papel-camadas.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/17_papel-camadas.ipynb) |
| 18. [Aproximadores Universais de Função](https://redesneurais.ia.br/aulas/aproximadores-universais/) | [no site](https://redesneurais.ia.br/notebooks/aproximadores-universais/) | [`18_aproximadores-universais.ipynb`](pt/18_aproximadores-universais.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/18_aproximadores-universais.ipynb) |
| 19. [Gradiente](https://redesneurais.ia.br/aulas/gradiente/) | [no site](https://redesneurais.ia.br/notebooks/gradiente/) | [`19_gradiente.ipynb`](pt/19_gradiente.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/19_gradiente.ipynb) |
| 20. [Algoritmo do Gradiente Descendente](https://redesneurais.ia.br/aulas/gradiente-descendente/) | [no site](https://redesneurais.ia.br/notebooks/gradiente-descendente/) | [`20_gradiente-descendente.ipynb`](pt/20_gradiente-descendente.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/20_gradiente-descendente.ipynb) |
| 21. [Função de Erro / Função de Custo](https://redesneurais.ia.br/aulas/funcao-erro/) | [no site](https://redesneurais.ia.br/notebooks/funcao-erro/) | [`21_funcao-erro.ipynb`](pt/21_funcao-erro.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/21_funcao-erro.ipynb) |
| 22. [Superfície de Erro, Mínimos Locais e Globais](https://redesneurais.ia.br/aulas/superficie-erro-minimos/) | [no site](https://redesneurais.ia.br/notebooks/superficie-erro-minimos/) | [`22_superficie-erro-minimos.ipynb`](pt/22_superficie-erro-minimos.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/22_superficie-erro-minimos.ipynb) |
| 23. [Perceptron Multicamada (MLP)](https://redesneurais.ia.br/aulas/perceptron-multicamada/) | [no site](https://redesneurais.ia.br/notebooks/perceptron-multicamada/) | [`23_perceptron-multicamada.ipynb`](pt/23_perceptron-multicamada.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/23_perceptron-multicamada.ipynb) |
| 24. [Funções de Ativação](https://redesneurais.ia.br/aulas/funcoes-ativacao/) | [no site](https://redesneurais.ia.br/notebooks/funcoes-ativacao/) | [`24_funcoes-ativacao.ipynb`](pt/24_funcoes-ativacao.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/24_funcoes-ativacao.ipynb) |
| 25. [Backpropagation (Retropropagação do Erro)](https://redesneurais.ia.br/aulas/backpropagation/) | [no site](https://redesneurais.ia.br/notebooks/backpropagation/) | [`25_backpropagation.ipynb`](pt/25_backpropagation.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/25_backpropagation.ipynb) |
| 26. [PyTorch na Prática (Autograd, nn.Module, Otimizadores)](https://redesneurais.ia.br/aulas/pytorch-pratica/) | [no site](https://redesneurais.ia.br/notebooks/pytorch-pratica/) | [`26_pytorch-pratica.ipynb`](pt/26_pytorch-pratica.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/26_pytorch-pratica.ipynb) |
| 27. [Nomenclatura das Redes: Contagem de Camadas e Componentes](https://redesneurais.ia.br/aulas/nomenclatura-das-redes/) | [no site](https://redesneurais.ia.br/notebooks/nomenclatura-das-redes/) | [`27_nomenclatura-das-redes.ipynb`](pt/27_nomenclatura-das-redes.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/27_nomenclatura-das-redes.ipynb) |

### F. Aprender sem rótulos

| Aula | Notebook executado | Arquivo | Colab |
| --- | --- | --- | --- |
| 28. [PCA e Redução de Dimensionalidade Linear](https://redesneurais.ia.br/aulas/pca/) | [no site](https://redesneurais.ia.br/notebooks/pca/) | [`28_pca.ipynb`](pt/28_pca.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/28_pca.ipynb) |
| 29. [Dimensionalidade Intrínseca](https://redesneurais.ia.br/aulas/dimensionalidade-intrinseca/) | [no site](https://redesneurais.ia.br/notebooks/dimensionalidade-intrinseca/) | [`29_dimensionalidade-intrinseca.ipynb`](pt/29_dimensionalidade-intrinseca.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/29_dimensionalidade-intrinseca.ipynb) |
| 30. [Manifolds (Variedades)](https://redesneurais.ia.br/aulas/manifolds/) | [no site](https://redesneurais.ia.br/notebooks/manifolds/) | [`30_manifolds.ipynb`](pt/30_manifolds.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/30_manifolds.ipynb) |
| 31. [Redes Neurais Artificiais Não Supervisionadas](https://redesneurais.ia.br/aulas/redes-nao-supervisionadas/) | [no site](https://redesneurais.ia.br/notebooks/redes-nao-supervisionadas/) | [`31_redes-nao-supervisionadas.ipynb`](pt/31_redes-nao-supervisionadas.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/31_redes-nao-supervisionadas.ipynb) |
| 32. [Redes Neurais Artificiais Autoassociativas (Autoencoders)](https://redesneurais.ia.br/aulas/redes-autoassociativas/) | [no site](https://redesneurais.ia.br/notebooks/redes-autoassociativas/) | [`32_redes-autoassociativas.ipynb`](pt/32_redes-autoassociativas.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/32_redes-autoassociativas.ipynb) |
| 33. [Síntese de Instâncias](https://redesneurais.ia.br/aulas/sintese-instancias/) | [no site](https://redesneurais.ia.br/notebooks/sintese-instancias/) | [`33_sintese-instancias.ipynb`](pt/33_sintese-instancias.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/33_sintese-instancias.ipynb) |
| 34. [Aprendizado Hebbiano](https://redesneurais.ia.br/aulas/aprendizado-hebbiano/) | [no site](https://redesneurais.ia.br/notebooks/aprendizado-hebbiano/) | [`34_aprendizado-hebbiano.ipynb`](pt/34_aprendizado-hebbiano.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/34_aprendizado-hebbiano.ipynb) |
| 35. [Redes de Hopfield](https://redesneurais.ia.br/aulas/redes-hopfield/) | [no site](https://redesneurais.ia.br/notebooks/redes-hopfield/) | [`35_redes-hopfield.ipynb`](pt/35_redes-hopfield.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/35_redes-hopfield.ipynb) |
| 36. [Mapas Auto-Organizáveis (SOM)](https://redesneurais.ia.br/aulas/mapas-auto-organizaveis/) | [no site](https://redesneurais.ia.br/notebooks/mapas-auto-organizaveis/) | [`36_mapas-auto-organizaveis.ipynb`](pt/36_mapas-auto-organizaveis.ipynb) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cowpox/neural-networks-notebooks/blob/main/pt/36_mapas-auto-organizaveis.ipynb) |

### G. Aplicações e sociedade

As aulas 37 e 38 não têm notebook.

## Como citar

Os notebooks estão publicados no Zenodo como *Artificial Neural Networks: Python Notebooks for an Interactive Bilingual Course*, versão 1.0.0 (26 de dezembro de 2026). Cite a versão que você usou:

- DOI da versão 1.0.0: [10.5281/zenodo.25648205](https://doi.org/10.5281/zenodo.25648205)
- DOI de todas as versões (leva sempre à mais recente): [10.5281/zenodo.25648204](https://doi.org/10.5281/zenodo.25648204)

ABNT (NBR 6023), com a data em que você acessou:

> BRANDAO, Adriano Lucio Uchoa. **Artificial Neural Networks**: Python notebooks for an interactive bilingual course. Versão 1.0.0. [S. l.]: Zenodo, 2026. DOI: 10.5281/zenodo.25648205. Disponível em: https://doi.org/10.5281/zenodo.25648205. Acesso em: dd mmm. aaaa.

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

Os mesmos dados estão em [`CITATION.cff`](CITATION.cff); o GitHub os mostra no menu "Cite this repository". As referências também estão na [página Sobre](https://redesneurais.ia.br/sobre/#citar) do curso.

O curso é uma obra separada no Zenodo. Para citá-lo:

> BRANDAO, Adriano Lucio Uchoa. **Artificial Neural Networks**: an interactive bilingual course. Versão 1.0.0. [S. l.]: Zenodo, 2026. DOI: 10.5281/zenodo.25648183. Disponível em: https://doi.org/10.5281/zenodo.25648183. Acesso em: dd mmm. aaaa.

(DOI de todas as versões do curso: [10.5281/zenodo.25648182](https://doi.org/10.5281/zenodo.25648182))

## Licença

- Células de código: licença MIT ([`LICENSE`](LICENSE)).
- Células de texto (Markdown): Creative Commons Atribuição-NãoComercial 4.0 Internacional, CC BY-NC 4.0 ([`LICENSE-content.md`](LICENSE-content.md)).
- O material de terceiros (uma foto e alguns conjuntos de dados) segue a própria licença: ver [`CREDITS.md`](CREDITS.md).

## Autoria

Adriano Lucio Uchoa Brandao, ORCID [0009-0000-2871-9787](https://orcid.org/0009-0000-2871-9787). Os notebooks são de autoria individual.

A origem do curso e os créditos dos recursos adaptados de um projeto anterior estão na [página Sobre](https://redesneurais.ia.br/sobre/#origem) do curso.
