# Metodologia

## Modelo e entradas

O aplicativo utiliza um modelo XGBoost com oito atributos, treinado com 904 amostras de 47 referências bibliográficas. O modelo salvo é carregado sem retreinamento. A ordem dos atributos, unidades, parâmetros e hashes de integridade estão em `assets/metadata.json`.

O teor de umidade é informado em porcentagem e dividido por 100 antes do cálculo. As razões água/aglomerante e sílica ativa/aglomerante não têm unidade. Os outros atributos mantêm as unidades indicadas no formulário.

A classe predita é 1 (ocorrência de spalling) quando a probabilidade estimada é maior ou igual a 0,50; caso contrário, é 0 (não ocorrência). A classificação usa os atributos sem padronização. A padronização descrita a seguir é usada no cálculo das distâncias.

## Base operacional

`assets/reference.csv` contém:

- `idx_original`: identificador do registro no dataset processado;
- `Reference`: identificador da referência bibliográfica;
- oito atributos, na ordem definida nos metadados;
- `output`: classe observada (0 = não ocorrência; 1 = ocorrência);
- `correct_oof`: indicador de acerto fora do treino (0 = erro; 1 = acerto).

As predições fora do treino foram obtidas por LOROCV, excluindo do treinamento, em cada rodada, todas as amostras provenientes de uma mesma referência bibliográfica. O AL utiliza esses acertos, e não os acertos do modelo final sobre os próprios dados de treinamento.

O dataset completo e as referências das fontes estão no [repositório do dataset](https://github.com/MarceloAmaral28/Fire-Induced-Concrete-Spalling-Dataset).

## Método DCAL: avaliação da confiabilidade pontual

O DCAL é um método de avaliação da confiabilidade pontual aplicado após a predição. Possui caráter agnóstico em relação à arquitetura do classificador, podendo ser aplicado a diferentes modelos. Neste aplicativo, é utilizado com o classificador XGBoost e os oito atributos selecionados.

O método combina um filtro de densidade com os indicadores Concordância Local (CL) e Ajuste Local (AL). O filtro seleciona as amostras de treinamento situadas em regiões de maior densidade. Entre essas amostras, são selecionados os vizinhos utilizados no cálculo dos dois indicadores. Essa seleção não interfere no treinamento do classificador nem constitui um teste de pertencimento da nova amostra à distribuição de treinamento.

### Filtro de densidade e seleção dos vizinhos

O `StandardScaler` é ajustado sobre os oito atributos das 904 amostras. Para cada amostra, calcula-se a distância ao décimo vizinho, excluindo a própria amostra. O limiar de densidade é o quantil 0,90 dessas distâncias. A base de referência para os vizinhos mantém as amostras com distância menor ou igual a esse limiar.

Para uma nova amostra, os dez vizinhos mais próximos são buscados nessa base filtrada, utilizando a distância euclidiana entre os atributos padronizados. Cada vizinho recebe o peso:

`w_i = 1 / (d_i + 10^-12)`

em que `d_i` é a distância entre a amostra avaliada e o vizinho. O peso relativo exibido é `w_i / soma(w_i)`.

### Concordância Local

A Concordância Local (CL) avalia a concordância entre a classe predita para a amostra avaliada e as classes reais de seus vizinhos. É calculada pela proporção ponderada dos vizinhos cuja classe real coincide com a classe predita:

`CL = soma(w_i × [classe real do vizinho = classe predita]) / soma(w_i)`

A CL varia entre 0 e 1, assumindo valores maiores quando há maior concordância, especialmente entre os vizinhos mais próximos.

### Ajuste Local

O Ajuste Local (AL) avalia o desempenho histórico do classificador na vizinhança da amostra avaliada. Considera os mesmos vizinhos e pesos utilizados no cálculo da CL, mas utiliza os acertos e erros das respectivas predições fora da dobra (*out-of-fold*, OOF).

Neste aplicativo, esse histórico foi obtido por LOROCV: em cada rodada, todas as amostras de uma referência bibliográfica foram reservadas para avaliação, enquanto o classificador foi treinado com as amostras das demais referências. O histórico permanece fixo durante a utilização do app.

O AL é calculado pela proporção ponderada dos vizinhos corretamente classificados:

`AL = soma(w_i × correct_oof_i) / soma(w_i)`

O AL varia entre 0 e 1, assumindo valores maiores quando há maior proporção ponderada de acertos nas amostras vizinhas, especialmente naquelas mais próximas.

### Parâmetros e regra conjunta de confiabilidade

O aplicativo utiliza dez vizinhos no filtro de densidade, excluindo aproximadamente a fração 0,10 das amostras com maiores raios, e dez vizinhos para o cálculo de CL e AL. Uma predição é classificada como confiável quando satisfaz simultaneamente CL ≥ 0,80 e AL ≥ 0,75. A implementação utiliza tolerância numérica de 10^-8 nas comparações.

Os parâmetros e limiares foram definidos empiricamente para a base analisada e não representam valores universais. CL e AL são indicadores empíricos, não probabilidades de acerto. A classificação de uma predição como confiável pelo DCAL não garante seu acerto.

O método pressupõe que as distâncias entre os atributos padronizados sejam relevantes para representar a similaridade entre as amostras. O filtro de densidade não recusa automaticamente uma nova amostra pela distância absoluta aos vizinhos. Valores fora das faixas observadas geram aviso, sem alterar os critérios de confiabilidade.

### Exemplo bidimensional

![Exemplo bidimensional de CL e AL, com classes reais, acertos, erros e amostras de baixa densidade.](figuras/dcal-exemplo-bidimensional.png)

*Exemplo bidimensional da avaliação de confiabilidade pontual por Concordância Local e Ajuste Local (Figura 4.14 da tese). Fonte: [Amaral e Real (2026)](https://doi.org/10.1590/s1678-86212026000101027).*

O exemplo considera cinco vizinhos para facilitar a visualização; o aplicativo utiliza dez. As amostras 1 e 3 têm o mesmo AL, mas diferem em CL devido à distância ao vizinho cuja classe real diverge da classe predita. As amostras 2 e 4 têm a mesma CL, mas diferem em AL devido à distância ao vizinho cuja predição foi incorreta. A amostra 5 ilustra como a remoção de observações em regiões de menor densidade altera a composição da vizinhança de referência.

## SHAP

A explicação é calculada para cada entrada pelo Tree SHAP nativo do XGBoost, com `pred_contribs=True` e `approx_contribs=False`. Não usa valores previamente calculados para a nova entrada.

As oito contribuições, somadas ao valor de base, reconstituem a margem do modelo em log-odds, dentro da tolerância numérica. A transformação logística da margem fornece a probabilidade estimada. As contribuições não são pontos percentuais de probabilidade nem efeitos causais.

## Domínio de aplicação

A base representa corpos de prova de concreto de dimensões reduzidas, aquecidos sem carregamento mecânico externo e sem restrição imposta à deformação. Não cobre diretamente elementos estruturais carregados ou restringidos. Valores individuais dentro das faixas observadas não garantem suporte para uma combinação nova.

## Referências técnicas

- [Predição e contribuições SHAP no XGBoost](https://xgboost.readthedocs.io/en/stable/python/python_api.html#xgboost.Booster.predict).
- [Persistência do modelo XGBoost](https://xgboost.readthedocs.io/en/stable/tutorials/saving_model.html).
