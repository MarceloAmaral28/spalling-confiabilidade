# Spalling do concreto

**[English version](README.en.md)**

Aplicativo web para predição da ocorrência de spalling do concreto, avaliação da confiabilidade pontual pelo método DCAL e explicação local por valores SHAP.

**[Acessar o aplicativo](https://spalling-confiabilidade.streamlit.app/)**

O modelo XGBoost utiliza oito atributos e foi treinado com 904 amostras de 47 referências bibliográficas. O modelo e os critérios de decisão permanecem fixos durante o uso.

## Uso

1. Preencha os oito campos nas unidades indicadas e clique em **Avaliar**.
2. Consulte a classe predita, a probabilidade estimada e os indicadores CL e AL.
3. Nos quadros abaixo do resultado, consulte as contribuições SHAP e as informações dos dez vizinhos.

**Carregar exemplo** preenche uma amostra da base de treinamento. **Limpar campos** remove o preenchimento e o resultado atual, preservando o histórico.

Cada avaliação válida acrescenta uma linha ao histórico. Use **Baixar histórico de avaliações (.xlsx)** para salvar os resultados. O histórico é temporário e é apagado ao recarregar a página.

| Atributo | Unidade de entrada |
|---|---|
| Relação água/aglomerante | Razão, por exemplo 0,30 |
| Relação sílica ativa/aglomerante | Razão, por exemplo 0,10 |
| Tamanho máximo do agregado | mm |
| Quantidade de fibras de polipropileno | kg/m³ |
| Taxa de aquecimento | °C/min |
| Temperatura máxima de exposição | °C |
| Comprimento característico | mm |
| Teor de umidade | %, por exemplo 3 para 3% |

O comprimento característico é a menor distância de escape do vapor entre o centroide e a superfície do corpo de prova. O teor de umidade informado em porcentagem é convertido para fração antes do cálculo.

## Confiabilidade pontual pelo DCAL

O DCAL avalia a confiabilidade individual das predições. Aplicado após a predição, combina um filtro de densidade com dois indicadores: **Concordância Local (CL)** e **Ajuste Local (AL)**.

A CL avalia a concordância entre a classe predita e as classes reais das amostras vizinhas. O AL considera o desempenho histórico do classificador nessas amostras, obtido por predições fora do treinamento. Nos dois indicadores, os vizinhos mais próximos recebem maior peso.

<p align="center">
  <img src="docs/figuras/dcal-fluxo.png" width="640" alt="Fluxo do DCAL: filtro de densidade, seleção dos vizinhos, cálculo de CL e AL e classificação de confiabilidade.">
</p>

*Fluxo da avaliação de confiabilidade pontual por filtro de densidade, Concordância Local e Ajuste Local. Fonte: [Amaral e Real (2026)](https://doi.org/10.1590/s1678-86212026000101027).*

Neste aplicativo, uma predição é classificada como confiável quando CL ≥ 0,80 e AL ≥ 0,75. Esses limiares são escolhas operacionais para a base analisada. Os indicadores não representam probabilidades de acerto, e a classificação como confiável não garante que a predição esteja correta.

As fórmulas, os parâmetros e o exemplo ilustrativo do DCAL estão em [Metodologia](docs/METODOLOGIA.md).

## Limites de aplicação

A ocorrência de spalling é predita quando a probabilidade estimada é maior ou igual a 0,50.

A base representa corpos de prova de dimensões reduzidas, sem carregamento mecânico externo e sem restrição imposta à deformação. Os resultados não representam diretamente elementos estruturais carregados ou restringidos. O aviso de extrapolação identifica valores fora das faixas individuais observadas; estar dentro dessas faixas não garante suporte para uma combinação de atributos.

## Execução local

Ambiente testado: Python 3.12. Na pasta do repositório, crie um ambiente virtual e instale as dependências:

```bash
python -m venv .venv
```

Ative o ambiente no Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

No Linux ou macOS:

```bash
source .venv/bin/activate
```

Em seguida:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Os arquivos necessários do modelo e da base operacional acompanham o repositório. Não é necessário treinar o modelo para executar o aplicativo.

## Testes

```bash
python -m unittest discover -s tests -v
```

Os testes verificam resultados numéricos de referência, entradas inválidas, fluxo do formulário e exportação do histórico. Eles verificam a implementação e não substituem a validação experimental do modelo.

## Dados e referências

O [Fire-Induced Concrete Spalling Dataset](https://github.com/MarceloAmaral28/Fire-Induced-Concrete-Spalling-Dataset) reúne os 904 registros e o [mapeamento das 47 referências bibliográficas](https://github.com/MarceloAmaral28/Fire-Induced-Concrete-Spalling-Dataset/blob/main/reference_mapping.csv).

A base operacional `assets/reference.csv` contém os oito atributos usados pelo app, os identificadores dos registros e referências, as classes observadas e os acertos das predições fora do treino obtidas por LOROCV. Essa base é necessária ao cálculo de CL e AL.

Referência científica relacionada:

Amaral, M. M. do; Real, M. de V. **Podemos confiar na predição de spalling do concreto sob incêndio por aprendizado de máquina?** Ambiente Construído, v. 26, e155274, 2026. [DOI](https://doi.org/10.1590/s1678-86212026000101027). O artigo descreve uma etapa anterior, com 855 amostras; seus resultados não devem ser atribuídos diretamente à versão atual do aplicativo.

## Versão de referência e citação

Versão de referência: [v1.0.0](https://github.com/MarceloAmaral28/spalling-confiabilidade/releases/tag/v1.0.0).

Sugestão de citação do software:

> AMARAL, Marcelo Mesquita do. Spalling do concreto: aplicativo de predição e confiabilidade pontual. 2026. Versão 1.0.0. Disponível em: https://github.com/MarceloAmaral28/spalling-confiabilidade.

## Licença

O código-fonte e a documentação de autoria de Marcelo Mesquita do Amaral estão sob a [licença MIT](LICENSE). O modelo treinado e os arquivos de dados não estão abrangidos por essa licença. Consulte [Abrangência da licença](docs/LICENCA.md).
