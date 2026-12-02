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

## Vizinhos e densidade

O `StandardScaler` é ajustado sobre os oito atributos das 904 amostras. Para cada amostra, calcula-se a distância ao décimo vizinho, excluindo a própria amostra. O limiar de densidade é o quantil 0,90 dessas distâncias. A base de referência para os vizinhos mantém as amostras com distância menor ou igual a esse limiar.

Para uma nova entrada, os dez vizinhos mais próximos são buscados nessa base filtrada. Cada vizinho recebe o peso:

`w_i = 1 / (d_i + 10^-12)`

em que `d_i` é a distância euclidiana entre os atributos padronizados da nova entrada e do vizinho. O peso relativo exibido é `w_i / soma(w_i)`.

## CL e AL

A Concordância Local compara a classe observada de cada vizinho com a classe predita para a nova entrada:

`CL = soma(w_i × [classe observada do vizinho = classe predita]) / soma(w_i)`

O Ajuste Local considera os acertos das predições fora do treino dos vizinhos:

`AL = soma(w_i × correct_oof_i) / soma(w_i)`

Os dois critérios devem ser atendidos: CL ≥ 0,80 e AL ≥ 0,75. A implementação utiliza tolerância numérica de 10^-8 nas comparações.

O filtro de densidade seleciona as amostras da base de referência; não recusa automaticamente uma nova entrada pela distância absoluta aos vizinhos. Valores fora das faixas observadas geram aviso, sem alterar esses critérios. CL e AL são indicadores empíricos, não probabilidades de acerto.

## SHAP

A explicação é calculada para cada entrada pelo Tree SHAP nativo do XGBoost, com `pred_contribs=True` e `approx_contribs=False`. Não usa valores previamente calculados para a nova entrada.

As oito contribuições, somadas ao valor de base, reconstituem a margem do modelo em log-odds, dentro da tolerância numérica. A transformação logística da margem fornece a probabilidade estimada. As contribuições não são pontos percentuais de probabilidade nem efeitos causais.

## Domínio de aplicação

A base representa corpos de prova de concreto de dimensões reduzidas, aquecidos sem carregamento mecânico externo e sem restrição imposta à deformação. Não cobre diretamente elementos estruturais carregados ou restringidos. Valores individuais dentro das faixas observadas não garantem suporte para uma combinação nova.

## Referências técnicas

- [Predição e contribuições SHAP no XGBoost](https://xgboost.readthedocs.io/en/stable/python/python_api.html#xgboost.Booster.predict).
- [Persistência do modelo XGBoost](https://xgboost.readthedocs.io/en/stable/tutorials/saving_model.html).
