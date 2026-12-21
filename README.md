# Processamento Digital de Imagens

Notebooks desenvolvidos na disciplina de Processamento Digital de Imagens do curso de Engenharia de Software da UniEVANGÉLICA, cobrindo o pipeline clássico de visão computacional: leitura e manipulação de canais, transformações geométricas, realce de contraste, limiarização, morfologia, contornos, contagem de objetos e segmentação por cor.

## Stack

- **Python**
- **OpenCV** (`cv2`) — processamento e análise de imagens
- **NumPy** — operações matriciais sobre os pixels
- **Matplotlib** — visualização e histogramas
- Notebooks executados originalmente no **Google Colab**

## Projetos

| Notebook | O que faz | Técnicas |
|---|---|---|
| [01-contagem-de-objetos](projetos/01-contagem-de-objetos.ipynb) | Conta parafusos em uma imagem e calcula a área média dos objetos | Blur gaussiano, limiarização de Otsu invertida, abertura/fechamento morfológicos, contornos externos com filtro de área |
| [02-deteccao-de-mudanca-wally](projetos/02-deteccao-de-mudanca-wally.ipynb) | Detecta o que mudou entre duas imagens (o "Wally que sumiu") e marca as regiões alteradas | Diferença absoluta (`absdiff`), blur, limiarização, dilatação morfológica, contornos |
| [03-area-queimada](projetos/03-area-queimada.ipynb) | Estima o percentual de área queimada em imagem de mapa/satélite | Conversão para HSV, máscara de tons escuros (`inRange`), morfologia, contornos com filtro de área |
| [04-remocao-de-fundo-claro](projetos/04-remocao-de-fundo-claro.ipynb) | Remove fundo claro de uma imagem gerando PNG com transparência | Limiarização manual por canais, canal alfa |
| [05-remocao-de-fundo-chroma-key](projetos/05-remocao-de-fundo-chroma-key.ipynb) | Remove fundo verde (chroma key) gerando PNG com transparência | Conversão BGR→HSV, máscara `inRange`, inversão de máscara, `bitwise_and`, canal alfa |
| [06-limiarizacao](projetos/06-limiarizacao.ipynb) | Compara métodos de segmentação por limiarização | Histograma (média/mediana/moda), limiar global, Otsu e adaptativo gaussiano |

## Exercícios

Fundamentos e atividades da disciplina, na pasta [`exercicios/`](exercicios/):

| Notebook | Tema |
|---|---|
| [01-fundamentos](exercicios/01-fundamentos.ipynb) | Leitura com OpenCV, conversão BGR→RGB/cinza, redimensionamento e interpolação, quantização de níveis, remoção de canais |
| [02-transformacoes-geometricas](exercicios/02-transformacoes-geometricas.ipynb) | Rotação, translação e escala com `warpAffine` |
| [03-contraste-equalizacao-gama](exercicios/03-contraste-equalizacao-gama.ipynb) | Equalização de histograma e correção gama via LUT |
| [04-canais-de-cor](exercicios/04-canais-de-cor.ipynb) | Remoção individual dos canais R, G e B e conversão para cinza |
| [05-cisalhamento-e-recorte](exercicios/05-cisalhamento-e-recorte.ipynb) | Transformação afim de cisalhamento (shear) e recorte central |
| [06-histograma-manchas-moedas](exercicios/06-histograma-manchas-moedas.ipynb) | Histograma e estatísticas, contagem de manchas e contagem de moedas com estimativa de valor |
| [07-deteccao-de-bordas](exercicios/07-deteccao-de-bordas.ipynb) | Detecção de bordas com Canny e extração de contornos |

## Como rodar

**No Google Colab:** abra qualquer notebook pelo botão "Open in Colab" do GitHub ou faça upload do arquivo `.ipynb` em [colab.research.google.com](https://colab.research.google.com). OpenCV, NumPy e Matplotlib já vêm instalados.

**Localmente:**

```bash
pip install opencv-python numpy matplotlib jupyter
jupyter notebook
```

## Observações

- Alguns notebooks dependem de imagens de exemplo carregadas localmente no Colab (ex.: `/content/imagem.jpg`) que **não estão incluídas** neste repositório. Para executá-los, basta fornecer uma imagem própria e ajustar o caminho no `cv2.imread`.
- As saídas salvas nos notebooks mostram os resultados obtidos com as imagens originais da disciplina.
- No exercício de canais de cor, os rótulos R/B foram corrigidos para refletir a ordem BGR do OpenCV (canal 0 = azul, canal 2 = vermelho); as imagens de saída salvas são da execução original.

---

Eduardo Henrique de Sousa Silva · Engenharia de Software — UniEVANGÉLICA · [github.com/xDumoon](https://github.com/xDumoon)
