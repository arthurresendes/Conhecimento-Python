# Conhecimento-Python

Repositório pessoal de estudos em Python, organizado por assuntos, exercícios e desafios. O material percorre desde fundamentos da linguagem até orientação a objetos, manipulação de arquivos e dados, consumo de APIs, testes e exemplos pontuais de análise de dados.

## Objetivo

Registrar e praticar conceitos de Python por meio de exemplos independentes e exercícios progressivos. O repositório funciona como um caderno de aprendizagem.

## Stack Tecnológica

| Finalidade | Tecnologia | Uso observado |
|---|---|---|
| Linguagem e runtime | Python 3 | Linguagem usada nos scripts e exercícios. |
| Dados tabulares | pandas | Criação e transformação de `DataFrame`, leitura de planilhas, agrupamentos e exemplos de visualização. |
| Cálculos numéricos | NumPy | Importado em exemplos de análise com pandas. |
| Visualização | Matplotlib | Gráfico de barras em `Aprendizado/Conhecimento/PANDAS/Graficos/barras.py`. |
| Requisições HTTP | requests | Consultas a serviços externos nos exemplos de CEP e cotação de moedas. |
| API web | FastAPI e Pydantic | API de filmes em `Aprendizado/Desafios/dia2112/apifilmes.py`, com modelo de entrada `Filme`. |
| Servidor ASGI | Uvicorn | Inicialização local da API de filmes. |
| Banco relacional local | SQLite (`sqlite3`) | Criação da tabela `filme` e operações de consulta e inserção no exemplo da API. |
| Conector de banco | `mysql.connector` | Exemplo de conexão com MySQL em `Aprendizado/Conhecimento/mySql/inicio.py`. |
| Testes | `unittest`, `assert` e doctest | Exemplos de testes unitários, assertivas e documentação executável. |
| Concorrência assíncrona | `asyncio` | Exercícios de corrotinas, esperas e limites de tempo. |

Os exemplos também usam módulos da biblioteca padrão, como `csv`, `json`, `pickle`, `datetime`, `collections` e `sqlite3`. Eles não exigem instalação separada com `pip`.

## Estrutura do Projeto

Árvore representativa das áreas de conteúdo, destacando os agrupamentos que ajudam a navegar pelo material.

```text
Conhecimento-Python/
├── .gitattributes
├── README.md
├── alunos.csv
├── files.csv
├── produtos.csv
└── Aprendizado/
    ├── arquivo.json
    ├── arquivo.txt
    ├── informacoes.csv
    ├── informacoes.json
    ├── prods.json
    ├── Basico_Exercicios/
    │   ├── Desafios/
    │   │   ├── Variaveis/
    │   │   ├── for/
    │   │   │   ├── lista/
    │   │   │   ├── range/
    │   │   │   └── string/
    │   │   └── ...
    │   ├── ExerciciosCurso/
    │   │   ├── Arquivo/
    │   │   ├── Decorators/
    │   │   ├── Funcoes/
    │   │   ├── Listas/
    │   │   ├── POO/
    │   │   └── loops/
    │   └── ExerciciosDiversos/
    │       ├── APII/
    │       ├── Arquivo/
    │       ├── CSV E JSON/
    │       ├── Comprensão/
    │       ├── Condição/
    │       ├── Datetime/
    │       ├── Decoretors/
    │       ├── Dicionarios/
    │       ├── Erros/
    │       ├── Funcoes/
    │       ├── FunçõesIntegradas/
    │       ├── Generatorr/
    │       ├── Iterador/
    │       ├── POO/
    │       ├── Testes/
    │       └── Tipagem/
    ├── Conhecimento/
    │   ├── Arquivos/
    │   ├── CSV e JSON/
    │   ├── Coleções/
    │   ├── Comprehensios/
    │   ├── Condição/
    │   ├── Datetime/
    │   ├── Decoradores/
    │   ├── Funções/
    │   │   └── Assincronas/
    │   ├── Funções Integradas/
    │   ├── Introdução/
    │   │   └── loops/
    │   ├── Iterador/
    │   │   └── generatorr/
    │   ├── Modulos/
    │   ├── mySql/
    │   ├── PANDAS/
    │   │   ├── Dataframes/
    │   │   ├── Exercicios/
    │   │   └── Graficos/
    │   ├── POO/
    │   ├── Testes/
    │   ├── Tipagem/
    │   ├── TratandoErros/
    │   └── Variaveis/
    └── Desafios/
        ├── LeetCode/
        ├── dia1301/
        ├── dia2112/
        ├── dia_1101/
        ├── dia_1912/
        ├── cinema.py
        ├── destrincharPOO.py
        ├── love.py
        ├── pares.py
        └── tabuada.py
```

### Arquivos da raiz

- `.gitattributes`: configura a detecção de arquivos de texto e a normalização de finais de linha (`* text=auto`).
- `README.md`: documentação do repositório.
- `alunos.csv`: dados tabulares de alunos e notas.
- `files.csv`: exemplo de dados de filmes, com título, gênero e duração.
- `produtos.csv`: dados de demonstração de produtos, preço e estoque.

Há também arquivos de texto, CSV e JSON diretamente em `Aprendizado/`. Eles são dados de apoio para exercícios de leitura, escrita e serialização.

### `Aprendizado/Conhecimento/`

Reúne exemplos organizados por conceito. A divisão permite estudar um tópico isoladamente e, em alguns casos, comparar implementações próximas — por exemplo, leitura e escrita de arquivos, funções síncronas e assíncronas ou diferentes formas de trabalhar com coleções.

- **`Introdução/`**: exemplos iniciais de sintaxe e execução. A subpasta `loops/` inclui `for`, `while`, `range` e controle de fluxo.
- **`Variaveis/`**: exemplos sobre tipos básicos, escopo e operações com valores.
- **`Condição/` e `loops/`**: exercícios de decisões e repetição, fundamentos usados em grande parte dos desafios.
- **`Coleções/` e `Comprehensios/`**: organização, consulta e transformação de estruturas de dados, incluindo exercícios de listas, dicionários e conjuntos.
- **`Funções/` e `Funções Integradas/`**: definição de funções, argumentos, retorno e uso de funções embutidas. `Funções/Assincronas/` contém exemplos com `asyncio`.
- **`Decoradores/`**: exemplos de funções que envolvem e alteram o comportamento de outras funções.
- **`Iterador/`**: material sobre iteráveis, iteradores e geradores. Em `generatorr/fib001.py`, uma sequência de Fibonacci é produzida tanto por uma lista quanto por uma função com `yield`.
- **`POO/`**: classes e objetos, encapsulamento, herança e métodos. Em `abstracaoEncapsulamento.py`, por exemplo, a classe `Conta` guarda atributos de instância e implementa operações de depósito e saque.
- **`Arquivos/`**: operações com arquivos de texto, modos de abertura, navegação pelo conteúdo e uso de `with`.
- **`CSV e JSON/`**: leitura e escrita de formatos de dados, serialização com JSON e pickle e consumo de uma API HTTP em `apiJson.py`.
- **`TratandoErros/`**: exemplos didáticos de exceções, como `TypeError`, `KeyError` e `NameError`.
- **`Tipagem/`**: anotações e exemplos que discutem tipagem dinâmica e estática.
- **`Datetime/`, `Ordenacao/` e `Memoria/`**: tópicos específicos relacionados a datas e horários, ordenação e comportamento de memória.
- **`PANDAS/`**: exemplos de DataFrames, leitura de planilhas, filtragem, agrupamentos e gráficos. `Graficos/barras.py` constrói um gráfico de barras com Matplotlib.
- **`Testes/`**: exemplos com `unittest`, assertivas e doctest. `robo_testes.py` testa métodos da classe `Robo`, definida no arquivo `robo.py`.
- **`Modulos/`**: material explicativo sobre módulos, pacotes e formas de importação.
- **`mySql/`**: exemplo inicial de conexão com MySQL.
- **`IoT/`, `Fotos/` e `Novos Recursos/`**: diretórios temáticos presentes na estrutura. A finalidade específica de cada implementação não foi confirmada nesta documentação.

### `Aprendizado/Basico_Exercicios/`

Agrupa exercícios práticos em três linhas:

- **`Desafios/`**: problemas curtos organizados por tema. A árvore inclui exercícios de variáveis e subpastas para laços `for`, listas, intervalos e strings; há também exercícios como `forca.py`, `matriz5por5.py` e `verificaTriangulo.py`.
- **`ExerciciosCurso/`**: atividades agrupadas por assuntos de um curso, com exemplos de arquivos, decorators, funções, listas, POO e laços.
- **`ExerciciosDiversos/`**: coleção ampla de exercícios temáticos. Entre os diretórios identificados estão `Arquivo/`, `CSV E JSON/`, `Comprensão/`, `Condição/`, `Datetime/`, `Decoretors/`, `Dicionarios/`, `Erros/`, `Funcoes/`, `FunçõesIntegradas/`, `Generatorr/`, `Iterador/`, `POO/`, `Testes/` e `Tipagem/`. Há também o exemplo `APII/cep.py`, que consulta um serviço externo de CEP.

Essa área reforça os conceitos apresentados em `Conhecimento/` por meio de pequenos programas independentes. Os arquivos não formam um pacote único e podem ter entradas, dados e dependências próprias.

### `Aprendizado/Desafios/`

Contém desafios independentes, exercícios de lógica e soluções de problemas. `LeetCode/` inclui arquivos cujos nomes indicam problemas de listas, números, strings e busca, como `twoSum.py`, `mergeSortedTwoList.py` e `searchInsert.py`. Também há exercícios avulsos e pastas identificadas por datas ou sessões de estudo.

A pasta `dia2112/` contém um exemplo mais integrado: `apifilmes.py` expõe operações HTTP para filmes e `banco.py` implementa acesso a uma base SQLite local. A relação entre esses arquivos é detalhada em [Principais Implementações](#principais-implementações).

## Principais Implementações

### Exercícios fundamentais e resolução de problemas

**Objetivo:** praticar lógica e construções básicas da linguagem com problemas pequenos e isolados.

**Como são construídos:** os arquivos distribuem exercícios por assunto e usam estruturas de controle, funções e coleções para resolver tarefas delimitadas. Exemplos incluem validação de triângulo, manipulação de matriz, tabuada e exercícios com listas, intervalos e strings.

**Arquivos e diretórios:** `Aprendizado/Basico_Exercicios/Desafios/`, `ExerciciosCurso/`, `ExerciciosDiversos/` e `Aprendizado/Desafios/LeetCode/`.

**Relação com o restante:** os exercícios reutilizam conceitos tratados na área `Conhecimento/`, mas não há uma aplicação central que os conecte.

### Manipulação e transformação de dados

**Objetivo:** praticar leitura, escrita e conversão de dados em formatos comuns.

**Como são construídos:** o repositório reúne exemplos de arquivos de texto, CSV, JSON e pickle, além de arquivos de dados usados pelos exercícios. A pasta `Aprendizado/Conhecimento/CSV e JSON/` contém scripts de leitura e escrita; há, por exemplo, arquivos chamados `lendoArquivo.py`, `escrevendoCSV.py`, `arquivoJSO.py` e `pickle.py`.

**Arquivos e diretórios:** `Aprendizado/Conhecimento/Arquivos/`, `Aprendizado/Conhecimento/CSV e JSON/`, `Aprendizado/arquivo.*` e os CSV da raiz.

**Relação com o restante:** os dados de exemplo podem ser consumidos por exercícios sobre arquivos, coleções e processamento tabular. A existência de um arquivo de dados não implica que todos os scripts o utilizem automaticamente.

### Consumo de APIs externas

**Objetivo:** demonstrar uma requisição HTTP e o tratamento inicial de uma resposta JSON.

**Como são construídos:** `Aprendizado/Conhecimento/CSV e JSON/apiJson.py` usa `requests.get` para consultar cotações e acessa valores específicos da resposta JSON. `Aprendizado/Basico_Exercicios/ExerciciosDiversos/APII/cep.py` recebe um CEP, monta a URL do serviço e verifica se o status HTTP é `200` antes de exibir campos da resposta.

**Arquivos envolvidos:** `apiJson.py` e `APII/cep.py`.

### API de filmes com persistência SQLite

**Objetivo:** exercitar a criação de uma API HTTP com validação de entrada e persistência local.

**Funcionamento:**

1. `Aprendizado/Desafios/dia2112/apifilmes.py` cria uma aplicação FastAPI.
2. O modelo Pydantic `Filme` declara `nome`, `autor`, `genero` e `ano`.
3. A rota `GET /verfilmes` chama `selecaoTotal()` e devolve os registros retornados.
4. A rota `POST /cadastra` recebe um objeto `Filme`, chama `insercao(...)` e retorna os dados recebidos.
5. `Aprendizado/Desafios/dia2112/banco.py` usa `sqlite3` para criar a tabela `filme`, consultar os registros e inserir filmes com parâmetros posicionais.

**Tecnologias e conceitos:** FastAPI, Pydantic, Uvicorn, funções Python e SQLite.

### Análise tabular e visualização

**Objetivo:** praticar operações tabulares e apresentação gráfica de dados.

**Como são construídos:** `PANDAS/Exercicios/GroupBy/media.py` cria um DataFrame de vendas e calcula a média de valor agrupada por produto. `PANDAS/Graficos/barras.py` cria um DataFrame de lucros por produto e apresenta esses valores em um gráfico de barras com Matplotlib. `PANDAS/Dataframes/leitura.py` ilustra a leitura de uma planilha Excel e a exibição das primeiras linhas.

**Tecnologias:** pandas, NumPy em um dos exemplos de agrupamento, Matplotlib e arquivos de planilha quando fornecidos.

O exemplo de leitura utiliza um arquivo chamado `NomeCidadeIdade.xlsx` como entrada.

### Exemplos de programação assíncrona

**Objetivo:** estudar corrotinas, espera não bloqueante e controle de tempo.

**Como são construídos:** scripts em `Aprendizado/Conhecimento/Funções/Assincronas/` usam `asyncio`, `async def`, `await`, `asyncio.sleep()` e `asyncio.wait_for()`. `dowload.py`, por exemplo, simula uma duração de download e captura `asyncio.TimeoutError` quando o limite é excedido.

### Testes automatizados didáticos

**Objetivo:** praticar testes de unidade e verificações de comportamento.

**Como são construídos:** `Aprendizado/Conhecimento/Testes/robo_testes.py` define uma classe `unittest.TestCase`, prepara um objeto `Robo` em `setUp()` e valida o carregamento de bateria e a representação do nome. Outros arquivos da pasta cobrem assertivas e doctest.

**Relação com o restante:** os testes são exemplos educacionais localizados.

## Conhecimentos Técnicos Aplicados

### Fundamentos de Python e programação procedural

- **Conceito:** variáveis, tipos, expressões, condicionais, laços e funções são os blocos básicos para descrever algoritmos.
- **Onde aparece:** `Variaveis/`, `Condição/`, `loops/`, `Funções/` e nos exercícios de `Basico_Exercicios/`.
- **Aplicação e benefício:** os scripts praticam entrada, processamento e saída em tarefas pequenas, permitindo estudar cada estrutura sem depender de uma aplicação maior.

### Coleções e transformação de dados

- **Conceito:** listas, tuplas, conjuntos e dicionários armazenam e organizam valores; compreensões e funções como `map`, `filter` e `zip` expressam transformações.
- **Onde aparece:** `Coleções/`, `Comprehensios/`, `Funções Integradas/` e os exercícios correspondentes.
- **Aplicação e benefício:** os exemplos permitem praticar filtragem, associação e transformação de dados em memória. Os nomes de diretórios e arquivos indicam os temas; cada script deve ser consultado para confirmar seu comportamento específico.

### Funções, módulos e decorators

- **Conceito:** funções encapsulam operações reutilizáveis; módulos agrupam código em arquivos; decorators envolvem funções para acrescentar comportamento.
- **Onde aparece:** `Funções/`, `Modulos/` e `Decoradores/decorators.py`.
- **Aplicação e benefício:** os exemplos mostram parâmetros, retornos, importações e wrappers. Decorators permitem estudar como executar comportamentos antes ou depois da função decorada, sem alterar diretamente sua implementação.

### Programação Orientada a Objetos

- **Conceito:** classes definem estado e comportamento; objetos são instâncias dessas classes. Encapsulamento e herança organizam responsabilidades e relações entre tipos.
- **Onde aparece:** `Conhecimento/POO/` e `Basico_Exercicios/ExerciciosDiversos/POO/`.
- **Aplicação e benefício:** `abstracaoEncapsulamento.py` implementa a classe `Conta`, com saldo e limite como atributos e operações de depósito e saque. Outros arquivos da área são dedicados a temas como herança e métodos.

### Arquivos e serialização

- **Conceito:** arquivos permitem persistir e recuperar dados; CSV representa dados tabulares, JSON representa estruturas de dados e pickle serializa objetos Python.
- **Onde aparece:** `Conhecimento/Arquivos/`, `Conhecimento/CSV e JSON/` e os arquivos `.txt`, `.csv` e `.json` do repositório.
- **Aplicação e benefício:** os exemplos praticam modos de abertura, leitura, escrita e conversão entre formatos, úteis para compreender persistência baseada em arquivos sem introduzir um banco de dados.

### Integração HTTP e APIs

- **Conceito:** clientes HTTP enviam requisições para serviços; APIs web expõem operações a consumidores por rotas.
- **Onde aparece:** `apiJson.py`, `APII/cep.py` e `Desafios/dia2112/apifilmes.py`.
- **Aplicação e benefício:** `requests` é utilizado nos exemplos de consumo; FastAPI define rotas para o exemplo de filmes, e Pydantic descreve o formato de entrada.

### Persistência relacional

- **Conceito:** bancos relacionais organizam dados em tabelas e permitem consultas e alterações por SQL.
- **Onde aparece:** `Desafios/dia2112/banco.py` usa SQLite e cria a tabela `filme`; `Conhecimento/mySql/inicio.py` demonstra o início de uma conexão MySQL.
- **Aplicação e benefício:** o exemplo SQLite associa operações de criação, consulta e inserção à API de filmes. O código MySQL tem campos de conexão vazios e chamada `execute()` sem consulta, portanto não comprova uma integração funcional com MySQL.

### Tratamento de erros e validação

- **Conceito:** exceções representam falhas durante a execução; tratá-las permite responder a erros previstos sem encerrar abruptamente o programa.
- **Onde aparece:** `TratandoErros/`, `ExerciciosDiversos/Erros/` e exemplos de APIs.
- **Aplicação e benefício:** há exemplos de blocos `try/except`, exceções específicas e `raise`; o exemplo de CEP também verifica o status HTTP antes de acessar o JSON.

### Tipagem e validação de dados

- **Conceito:** anotações de tipo documentam formas esperadas de dados; modelos de validação verificam entradas estruturadas.
- **Onde aparece:** `Conhecimento/Tipagem/` e a classe Pydantic `Filme` na API.
- **Aplicação e benefício:** as anotações facilitam a leitura das interfaces; no endpoint de filmes, o modelo descreve os campos esperados no corpo da requisição.
- **Distinção:** as anotações Python, isoladamente, não impõem validação em tempo de execução. A validação do modelo da API é responsabilidade do Pydantic.

### Testes

- **Conceito:** testes automatizados verificam resultados esperados para comportamentos definidos.
- **Onde aparece:** `Conhecimento/Testes/` e `Basico_Exercicios/ExerciciosDiversos/Testes/`.
- **Aplicação e benefício:** há exemplos com `unittest.TestCase`, `setUp`, métodos de teste, assertivas e doctest.

### Manipulação e análise tabular

- **Conceito:** bibliotecas de análise tabular representam dados em tabelas e permitem agregações e visualizações.
- **Onde aparece:** `Conhecimento/PANDAS/`.
- **Aplicação e benefício:** os exemplos com pandas criam DataFrames, calculam médias por grupo e leem planilhas; Matplotlib apresenta dados em gráfico.

### Versionamento e colaboração

O repositório está hospedado no GitHub e contém `.gitattributes` com normalização de texto.

## Arquitetura e funcionamento

O projeto é organizado como um **acervo de scripts independentes**, agrupados principalmente por assunto e tipo de exercício.

Na maioria dos casos, o fluxo é local ao arquivo: o script declara dados ou recebe entrada, executa uma operação e imprime ou apresenta o resultado. Há exemplos com integração entre componentes, como a API de filmes, na qual as rotas FastAPI chamam funções de persistência SQLite definidas em `banco.py`.

## Como Executar o Projeto

### Pré-requisitos

- Python instalado.
- Para exemplos que usam bibliotecas externas, instalação das dependências correspondentes.

Instale as bibliotecas necessárias de acordo com o exemplo que deseja executar.

### Executar um script independente

A partir da raiz do repositório, passe o caminho do exercício ao interpretador:

```bash
python "Aprendizado/Conhecimento/Introdução/loops/for001.py"
```

O exemplo de caminho está presente no repositório. Em sistemas nos quais o comando `python` não aponta para Python 3, use o comando configurado para a instalação Python 3 do ambiente, como `python3`.

### Executar os testes do exemplo `Robo`

O teste importa `Robo` de `robo.py`, localizado na mesma pasta. Execute o arquivo de teste:

```bash
cd Aprendizado/Conhecimento/Testes
python robo_testes.py
```

Esse comando executa o `unittest.main()` definido no arquivo.

### Executar a API de filmes

A API usa FastAPI, Pydantic, Uvicorn e SQLite. Como não há manifesto de dependências, instale os pacotes necessários ao exemplo no ambiente Python:

```bash
python -m pip install fastapi uvicorn
```

O Pydantic é utilizado pelo modelo da API e é dependência do ecossistema FastAPI. Em seguida, a partir da pasta que contém os módulos `apifilmes.py` e `banco.py`, crie a tabela e inicie o servidor:

```bash
cd Aprendizado/Desafios/dia2112
python -c "from banco import criacao; criacao()"
python apifilmes.py
```

O servidor é configurado no código para escutar em `127.0.0.1:8000`. As rotas definidas são `GET /verfilmes` e `POST /cadastra`.

A criação da base ocorre no diretório de execução, pois o código usa o caminho relativo `banco.db`.

### Dependências opcionais por exemplo

Instale somente o que for necessário para o script escolhido:

```bash
python -m pip install requests
python -m pip install pandas numpy matplotlib
python -m pip install mysql-connector-python
```

Esses pacotes correspondem a imports encontrados nos exemplos.

### Variáveis de ambiente e configuração

Os exemplos utilizam configurações locais nos próprios scripts, conforme a necessidade de cada exercício.

## Testes e validações

Os testes disponíveis são exemplos por tópico, e não uma suíte unificada. Para executar `robo_testes.py`, siga o comando descrito acima. Outros arquivos em pastas de testes podem ser executados individualmente com Python, observando suas importações e dependências.

Há exercícios que dependem de arquivos externos, serviços HTTP, bibliotecas opcionais, credenciais ou configurações locais. Execute cada exemplo considerando suas respectivas dependências e entradas.

## Considerações finais

`Conhecimento-Python` é um repositório de aprendizagem e consulta, não um produto de software único. Sua principal contribuição é reunir exemplos concretos de diferentes recursos da linguagem, exercícios de lógica e algumas integrações específicas, como a API de filmes com SQLite.

Para explorar o material, escolha um tópico em `Aprendizado/Conhecimento/` ou um conjunto de exercícios em `Aprendizado/Basico_Exercicios/` e execute os scripts individualmente. As dependências, entradas e condições de execução devem ser verificadas para cada exemplo.
