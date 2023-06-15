# Introdução
Este manual tem como intuito facilitar o entendimento do código, através de uma explicação breve da aplicação. 
A seguir, serão apresentados os principais arquivos do sistema.

# Montando ambiente
- Explicar a utilização do docker e como tá disposto. 

# Arquivos utilizados

### toPdf.py:

Função: Converte um arquivo Excel em PDF.

Dependências: Requer a biblioteca pywin32 para interagir com o Microsoft Excel.

Funcionamento: Abre o arquivo Excel fornecido, salva-o como PDF usando o Excel e fecha o aplicativo.

### toCsv.py:

Função: Extrai informações de um arquivo de texto e as armazena em um arquivo CSV.

Dependências: Requer a biblioteca pandas para manipulação de dados e re para expressões regulares.

Funcionamento: Lê um arquivo de texto chamado "Qualis.txt" e processa cada linha. Extrai o ISSN, a classificação de Qualis e o nome do periódico usando expressões regulares. Os dados extraídos são então armazenados em uma lista. Em seguida, os dados são convertidos em um DataFrame do Pandas e salvos como um arquivo CSV chamado "qualis.csv".

### transcriber.py:

Função: Realiza a transcrição e manipulação de dados para gerar um arquivo CSV contendo informações sobre os periódicos e suas classificações qualis.

Dependências: Requer a biblioteca re para realizar expressões regulares e a biblioteca pandas para a manipulação e escrita dos dados em formato CSV.

Funcionamento: O arquivo contém a função qualisInfos, que recebe uma linha de texto contendo informações sobre um periódico e extrai o ISSN, nome e classificação qualis do periódico. Em seguida, a função toCsv cria um DataFrame do pandas com as informações extraídas e o escreve em um arquivo CSV chamado "qualis.csv". O arquivo lê um arquivo de texto chamado "Qualis.txt" e percorre cada linha chamando a função qualisInfos para obter as informações relevantes. O resultado é armazenado em uma lista de listas chamada cel, que é então passada para a função toCsv para a criação do arquivo CSV.

### app.py:

Função: Implementa um servidor web Flask que fornece uma API para criar relatórios com base nos dados fornecidos.

Dependências: Requer a biblioteca Flask para criar o servidor web e a biblioteca openpyxl para manipular arquivos Excel.

Funcionamento: O arquivo define um servidor Flask com duas rotas principais. A rota raiz "/" renderiza um modelo HTML para a criação de um relatório. A rota "/createReport" é um endpoint POST que recebe um JSON contendo os anos iniciais e finais e chama a função main do arquivo main.py para criar o relatório. O resultado é retornado como um arquivo para download.

### handler.py:

Função: Contém funções auxiliares para processar dados e realizar cálculos relacionados aos autores e suas correlações.

Dependências: Não possui dependências externas além das bibliotecas padrão do Python.

Funcionamento: Este arquivo contém funções que são usadas para manipular e processar os dados dos autores, calcular suas correlações e gerar os resultados necessários para a criação dos relatórios.

### scriptsdb.py:

Função: Contém scripts para a criação e configuração das tabelas de banco de dados necessárias para o funcionamento do sistema.

Dependências: Requer a biblioteca sqlite3 para interagir com o banco de dados SQLite.

Funcionamento: Este arquivo contém scripts SQL que criam as tabelas necessárias para armazenar os dados do sistema, como informações sobre conferências, periódicos, autores, etc. Os scripts são executados para criar as tabelas no banco de dados e configurar o ambiente de trabalho.

### main.py:

Função: Realiza o processamento principal dos dados para gerar os relatórios.

Dependências: Requer as bibliotecas pandas para manipulação de dados, openpyxl para manipulação de planilhas do Excel e outros arquivos do projeto, como handler.py e transcriber.py.

Funcionamento: Este arquivo contém a função main que realiza o processamento principal dos dados. Ele recebe os anos iniciais e finais como parâmetros e executa uma série de operações, incluindo a leitura de dados de fontes externas, o processamento dos dados usando as funções do handler.py, a geração dos resultados e a chamada para a função insertData em transcriber.py para criar os arquivos Excel finais.

### create_tables.py:

Função: Cria as tabelas do banco de dados.

Dependências: Requer a biblioteca sqlite3 para interagir com o banco de dados SQLite.

Funcionamento: O arquivo contém a função create_tables que cria as tabelas necessárias no banco de dados. Essas tabelas incluem tabelas para armazenar informações sobre periódicos, conferências, autores, qualificações, entre outras informações relevantes para o sistema.

### core/main.py:

Função: Contém a lógica principal do sistema para processar os dados e gerar relatórios.

Dependências: Requer os arquivos transcriber.py, handler.py e database.py para executar as operações necessárias.

Funcionamento: O arquivo contém a função main que recebe o ano inicial e o ano final como argumentos. Ele utiliza funções dos arquivos transcriber.py e handler.py para processar os dados e obter os resultados desejados. Os resultados são retornados e podem ser usados para gerar relatórios ou fornecer informações ao usuário.

### core/scriptsdb.py:
Função: Contém scripts para criar as tabelas do banco de dados e inserir dados iniciais.

Dependências: Requer a biblioteca sqlite3 para interagir com o banco de dados SQLite.

Funcionamento: O arquivo contém funções que executam scripts SQL para criar as tabelas necessárias no banco de dados e inserir dados iniciais, como qualificações e outras informações estáticas.


Quando todos esses arquivos são usados em conjunto, eles formam um sistema completo para processar, armazenar e relatar dados relacionados a periódicos, conferências e autores. O arquivo app.py atua como a interface do usuário, permitindo que os usuários interajam com o sistema por meio de uma interface web. Os dados são transcritos e processados pelos arquivos transcriber.py e main.py, e os resultados são armazenados em um banco de dados SQLite criado pelo arquivo create_tables.py. Os relatórios finais são gerados e disponibilizados para download por meio da interface web fornecida pelo arquivo app.py. Os scripts no arquivo scriptsdb.py são usados para criar as tabelas do banco de dados e inserir dados iniciais quando necessário.