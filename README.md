# Cobertura documental de datasets de pesquisa científica da Baía do Almirantado, Ilha Rei George

A análise combina os metadados do dataset em data/fotografias.csv com os polígonos da linha de costa dá Ilha, em data/linha_de_costa.geojson. Cada linha do CSV conta como um registro fotográfico. A URL referencia a imagem, e os cálculos usam os metadados e as coordenadas. As campanhas são agrupadas pelo ano explícito no acervo.

[Veja o relatório HTML](relatorio.html). Para ler com as figuras, clone ou baixe o repositório e abra `relatorio.html` no navegador.

<a id="reprodução"></a>

## Como executar

Os notebooks de análise incluem saídas salvas para leitura no GitHub. Para rodar as células e explorar os mapas interativos, abra a raiz do projeto no VS Code com as extensões Python e Jupyter. Com Python 3.13 instalado, crie o ambiente a partir da raiz. No PowerShell:

```powershell
py -3.13 -m venv .venv
.venv/Scripts/python.exe -m pip install ipykernel==7.4.0 ipython==9.19.1 pandas==3.1.2 numpy==2.5.5 geopandas==1.2.1 pyogrio==0.13.0 shapely==2.2.0 pyproj==3.8.0 scipy==1.18.1 scikit-learn==1.10.0 matplotlib==3.11.2 seaborn==0.13.2 folium==1.0.0 branca==0.8.2 nbformat==5.11.1 nbclient==0.11.0 jinja2==3.1.6
```

Em Linux e macOS, use `python3.13 -m venv .venv` e comece o comando de instalação com `.venv/bin/python`. Selecione o Python de `.venv` como kernel, abra o notebook **01** e execute todas as células. Os cinco notebooks temáticos podem ser executados de forma independente. Ao executar o **07**, abra o `relatorio.html` gerado na raiz do projeto.

### Abrir no Jupyter Notebook pelo navegador

Depois de criar o ambiente acima, execute estes comandos na raiz do projeto para instalar a interface do Jupyter Notebook, registrar o kernel no ambiente e iniciar o servidor.

```powershell
.venv/Scripts/python.exe -m pip install notebook
.venv/Scripts/python.exe -m ipykernel install --sys-prefix --name antartica-notebooks --display-name "Python (.venv - Antartica)"
.venv/Scripts/python.exe -m notebook
```

Em Linux e macOS, substitua `.venv/Scripts/python.exe` por `.venv/bin/python` nos três comandos.

No navegador, entre na pasta `notebooks/` e abra [01 · Limpeza e pré-processamento](notebooks/01_limpeza_e_preprocessamento.ipynb). Se o Jupyter pedir um kernel, escolha **Python (.venv - Antartica)**. No menu **Run**, clique em **Run All Cells**.

## Notebooks

| Notebook | O que investiga ou entrega | Competências demonstradas |
| --- | --- | --- |
| [01 · Limpeza e pré-processamento](notebooks/01_limpeza_e_preprocessamento.ipynb) | Audita os metadados e as coordenadas, mapeia os registros em relação à costa e testa o efeito de usar a posição alternativa armazenada no CSV. | Limpeza de dados, auditoria de repetições e valores ausentes, reprojeção e teste ponto em polígono. |
| [02 · Cobertura em grades](notebooks/02_cobertura_em_grades.ipynb) | Localiza concentrações e lacunas documentais em uma grade de referência de 250 m. Compara a cobertura quando o tamanho ou a origem da grade muda. | Agregação espacial, recorte de polígonos, cálculo de densidade por área e análise de sensibilidade. |
| [03 · Proximidade da costa](notebooks/03_proximidade_da_costa.ipynb) | Compara as distâncias à costa por registro e por posição única. Também compara a participação dos registros e a área terrestre disponível em cada faixa. | Distâncias e áreas em projeção métrica, estatística descritiva e escolha de denominadores. |
| [04 · Comparação das campanhas](notebooks/04_comparacao_das_campanhas.ipynb) | Identifica células exclusivas e compartilhadas, mede a sobreposição com Jaccard e estima a cobertura esperada para um mesmo volume de registros. | Comparação espacial entre campanhas, operações com conjuntos e rarefação por amostragem sem reposição. |
| [05 · Agrupamentos espaciais com DBSCAN](notebooks/05_dbscan.ipynb) | Identifica concentrações e pontos classificados como ruído. Testa a estabilidade dos grupos com outros parâmetros e com posições únicas. | Aprendizado não supervisionado, análise de sensibilidade e comparação de partições pelo índice de Rand ajustado. |
| [07 · Síntese e relatório HTML](notebooks/07_sintese.ipynb) | Executa os cinco notebooks temáticos e reúne os indicadores, gráficos e mapas estáticos em um relatório HTML local. | Execução reproduzível e comunicação de resultados e limitações. |

## Stack e papel de cada biblioteca

| Ferramenta ou biblioteca | Uso no projeto |
| --- | --- |
| **Python 3.13, Jupyter, IPython e ipykernel** | Executam as análises em células e mostram tabelas, texto e visualizações no notebook. |
| **pandas e NumPy** | pandas lê o CSV, converte tipos, audita campos e agrega registros. NumPy verifica valores finitos, gera os índices da grade, monta matrizes de coordenadas e confere somas com tolerância numérica. |
| **GeoPandas e Pyogrio** | GeoPandas carrega a camada costeira, associa geometrias aos atributos e reprojeta as camadas. Pyogrio é o motor de leitura vetorial usado pelo GeoPandas. |
| **Shapely e pyproj** | Shapely valida, une e recorta polígonos, testa a inclusão de pontos e calcula distâncias. pyproj define os sistemas de coordenadas, dá suporte à transformação cartográfica e estima fatores de escala locais. |
| **SciPy** | Usa a distribuição hipergeométrica para estimar quantas células cada campanha ocuparia ao comparar amostras com o mesmo número de registros. |
| **scikit-learn** | Aplica DBSCAN às coordenadas em metros e usa o índice de Rand ajustado para comparar os agrupamentos obtidos com diferentes parâmetros. |
| **Matplotlib e Seaborn** | Matplotlib constrói gráficos e mapas estáticos. Seaborn aplica o tema e traça curvas de distribuição acumulada, gráficos de sensibilidade e mapas de calor. |
| **Folium e Branca** | Folium cria mapas interativos com Leaflet, marcadores, pop-ups e controle de camadas. Branca fornece escalas de cor e legendas para os mapas temáticos. |
| **nbformat, nbclient e Jinja2** | nbformat lê, valida e gera arquivos `.ipynb`. nbclient executa as análises em kernels novos para a síntese. Jinja2 renderiza o relatório HTML a partir das tabelas e figuras. |

## Licença e dados

O código do projeto usa a [licença MIT](LICENSE). As fotos referenciadas pelo CSV têm seus próprios termos.
