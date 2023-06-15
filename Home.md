# Introdução

O projeto PONDOC tem por objetivo a entrega das pontuações qualis dos docentes e dicentes do EIC CEFET-RJ. Trata-se de um sistema web-scraping que utiliza de Python e algumas libs da linguagem que podem ser vistas [aqui](https://github.com/MLRG-CEFET-RJ/pondoc#readme).

Atualmente, espera-se que a atuação do projeto ocorra da seguinte forma: 
- Ao abrir a página HTML proposta e clicar parar gerar relatório, o sistema valida se possui ou não dados no banco para que sejam gerados o relatório para excel. 
- Caso possua dados no banco, o sistema gerará o relatório quase de imediato, caso contrário, o sistema deverá rodar a ferramenta web-scrapper para realizar a coleta dos dados que deverão compor o relatório final. 
- Quando rodada a ferramenta web-scraper pela primeira vez, leva-se um tempo considerável para obtenção dos dados, uma vez que a ferramenta realizará a busca página a página lattes para que se obtenha todos os dados disponíveis no portal. 
- O relatório final gerado, será por período de tempo, conforme definida na solicitação da tela HTML do sistema. A expectative é que com os dados obtidos possa se ter a planilha a seguir:

   * ![Resultado lattes](https://uploaddeimagens.com.br/images/004/508/031/full/imagem_pondoc.png?1686839046)