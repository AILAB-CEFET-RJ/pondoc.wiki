# Introdução
Este manual tem como intuito facilitar o entendimento do código, através de uma explicação breve da aplicação. 
A seguir, serão apresentados os principais arquivos do sistema.

# Montando ambiente
- Tendo o Docker devidamente instalado no computador. Para rodar o ambiente do projeto, após acessar o código, basta rodar na raíz do projeto a linha de comando:
 ``docker-compose up --build`` e acessar o endereço [http://127.0.0.1:3000/](http://127.0.0.1:3000/).
# Arquivos utilizados

### toPdf.py:

- Função: Converte um arquivo Excel em PDF.
- Funcionamento: Abre o arquivo Excel fornecido, salva-o como PDF usando o Excel e fecha o aplicativo.

### toCsv.py:

- Função: Extrai informações de um arquivo de texto e as armazena em um arquivo CSV.
- Funcionamento: Lê um arquivo de texto chamado "Qualis.txt" e processa cada linha. Extrai o ISSN, a classificação de Qualis e o nome do periódico usando expressões regulares. Os dados extraídos são então armazenados em uma lista. Em seguida, os dados são convertidos em um DataFrame do Pandas e salvos como um arquivo CSV chamado "qualis.csv".

### transcriber.py:

- Função: Realiza a transcrição e manipulação de dados para gerar um arquivo CSV contendo informações sobre os periódicos e suas classificações qualis.
- Funcionamento: O arquivo contém a função qualisInfos, que recebe uma linha de texto contendo informações sobre um periódico e extrai o ISSN, nome e classificação qualis do periódico. Em seguida, a função toCsv cria um DataFrame do pandas com as informações extraídas e o escreve em um arquivo CSV chamado "qualis.csv". O arquivo lê um arquivo de texto chamado "Qualis.txt" e percorre cada linha chamando a função qualisInfos para obter as informações relevantes. O resultado é armazenado em uma lista de listas chamada cel, que é então passada para a função toCsv para a criação do arquivo CSV.

### app.py:

- Função: Implementa um servidor web Flask que fornece uma API para criar relatórios com base nos dados fornecidos.
- Funcionamento: O arquivo define um servidor Flask com duas rotas principais. A rota raiz "/" renderiza um modelo HTML para a criação de um relatório. A rota "/createReport" é um endpoint POST que recebe um JSON contendo os anos iniciais e finais e chama a função main do arquivo main.py para criar o relatório. O resultado é retornado como um arquivo para download.

### handler.py:

- Função: Contém funções auxiliares para processar dados e realizar cálculos relacionados aos autores e suas correlações.
- Funcionamento: Este arquivo contém funções que são usadas para manipular e processar os dados dos autores, calcular suas correlações e gerar os resultados necessários para a criação dos relatórios.


### core/scriptsdb.py:

- Função: Contém scripts para a criação e configuração das tabelas de banco de dados necessárias para o funcionamento do sistema.
- Funcionamento: Este arquivo contém scripts SQL que criam as tabelas necessárias para armazenar os dados do sistema, como informações sobre conferências, periódicos, autores, etc. Os scripts são executados para criar as tabelas no banco de dados e configurar o ambiente de trabalho.

### core/main.py:

- Função: Realiza o processamento principal dos dados para gerar os relatórios.
- Funcionamento: Este arquivo contém a função main que realiza o processamento principal dos dados. Ele recebe os anos iniciais e finais como parâmetros e executa uma série de operações, incluindo a leitura de dados de fontes externas, o processamento dos dados usando as funções do handler.py, a geração dos resultados e a chamada para a função insertData em transcriber.py para criar os arquivos Excel finais.

### core/database.py:

- Função: Cria as tabelas do banco de dados.
- Funcionamento: O arquivo contém a função create_tables que cria as tabelas necessárias no banco de dados. Essas tabelas incluem tabelas para armazenar informações sobre periódicos, conferências, autores, qualificações, entre outras informações relevantes para o sistema.

### core/main.py:

- Função: Contém a lógica principal do sistema para processar os dados e gerar relatórios.
- Funcionamento: O arquivo contém a função main que recebe o ano inicial e o ano final como argumentos. Ele utiliza funções dos arquivos transcriber.py e handler.py para processar os dados e obter os resultados desejados. Os resultados são retornados e podem ser usados para gerar relatórios ou fornecer informações ao usuário.

### core/scriptsdb.py:

- Função: Contém scripts para criar as tabelas do banco de dados e inserir dados iniciais.
- Funcionamento: O arquivo contém funções que executam scripts SQL para criar as tabelas necessárias no banco de dados e inserir dados iniciais, como qualificações e outras informações estáticas.

### core/reader.py:
- Função: Extrair informações de publicações acadêmicas do website. Ele faz o download do conteúdo HTML das páginas web e utiliza técnicas de análise para identificar e extrair informações relevantes das publicações.
- Funcionamento: A função htmlInfos(url) é responsável por analisar o conteúdo HTML de uma página e extrair informações específicas das publicações encontradas nessa página. Essas informações podem incluir títulos de artigos, autores, citações e outros detalhes relevantes. 
A função read_publications(beginYear, endYear) coordena o processo de download e extração de informações de publicações para um intervalo de anos especificado. Ela utiliza a função htmlInfos para processar diferentes URLs correspondentes a diferentes tipos de informações (por exemplo, informações gerais, informações sobre autores, informações sobre citações) e armazena essas informações em estruturas de dados para uso posterior.

# Aplicação dos arquivos utilizados
- Quando todos esses arquivos são usados em conjunto, eles formam um sistema completo para processar, armazenar e relatar dados relacionados a periódicos, conferências e autores. O arquivo app.py atua como a interface do usuário, permitindo que os usuários interajam com o sistema por meio de uma interface web. Os dados são transcritos e processados pelos arquivos transcriber.py e main.py, e os resultados são armazenados em um banco de dados SQLite criado pelo arquivo create_tables.py. Os relatórios finais são gerados e disponibilizados para download por meio da interface web fornecida pelo arquivo app.py. Os scripts no arquivo scriptsdb.py são usados para criar as tabelas do banco de dados e inserir dados iniciais quando necessário.


# Banco de dados

O Banco de dados utilizado pelo projeto consiste em três tabelas para armazenamento dos dados.

### 1. Tabela "Researchers":

- Colunas: id, nome e referencia.
- Essa tabela armazena as informações dos professores.

### 2. Tabela "Students":

- Colunas: id, nome e referencia.
- Essa tabela armazena as informações dos alunos

### 3. Tabela "Qualis":

- Colunas: id, issn,nome e qualis.
- Essa tabela armazena as informações das contribuições.

    * ![](https://uploaddeimagens.com.br/images/004/508/168/full/5aa341cf-7da6-477f-b95d-ce11c6067d8e.jpeg?1686844876)