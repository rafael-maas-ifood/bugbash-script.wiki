### Intro:
O intuito desse projeto é facilitar a vida para quem quer automatizar a criação de tickets do Jira utilizando informações que estão cadastradas previamente em uma planilha do google sheet.

Para fazer essa automatização, vamos utilizar o **Google Apps Scripts** que é uma ferramenta para adicionar macros  aos produtos do google docs. Quem quiser saber mais: https://developers.google.com/apps-script.

Nesse script em especifico, vamos utilizar a classe **SpreadsheetApp** cuja a documentação pode ser achada aqui: https://developers.google.com/apps-script/reference/spreadsheet/spreadsheet-app

O funcionamento do script é bem simples, ele vai olhar todas as linhas da planilha e criar o ticket para cada linha que não tiver o valor **created** na coluna **Ticket Status**. Se o script conseguir criar com sucesso o ticket, a coluna **Task url** vai ser atualizada com a url do ticket e a coluna *Ticket status* vai ser atualizada com o valor **created** para evitar a criação de tasks duplicadas caso o script for executado novamente.