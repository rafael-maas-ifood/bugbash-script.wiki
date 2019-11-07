### Configuração jira
A primeira coisa a se fazer para utilizar a rest API do jira, é gera um token.
Esse token é necessário pois é com ele que vamos gerar o basic authentication da nossa request.
https://confluence.atlassian.com/cloud/api-tokens-938839638.html

### Configuração google sheet
Para configurar uma planilha para usar um script eu sugiro a ler um pouco da documentação que pode ser encontrada aqui: https://developers.google.com/apps-script/overview.

### Configuração do script
Dentro do arquivo **ticketcreation.gs** existem algumas variáveis cujo os valores precisam ser trocados para que tudo funcione corretamente.

* **YOUR_JIRA_INSTANCE**: `var JIRA_INSTANCE = <YOUR_JIRA_INSTANCE_NAME>` aqui é necessário substituir pelo valor que vem antes do _.atlassian.net_. Ex.: Se a url do seu jira for https://jiradomaas.atlassian.net, o **JIRA_INSTANCE** vai ter o valor **jiradomaas**
* **PROJECT_KEY**: `var PROJECT_KEY = <YOUR_PROJECT_KEY>` o ideal para descobrir o seu project key, é acessar a url: https://<YOUR_JIRA_INSTANCE_NAME>.atlassian.net/rest/api/2/issue/createmeta e verificar qual a key correta do seu projeto. A resposta dessa url é algo parecido com: 
```
{
	"expand": "projects",
	"projects": [{
		"self": "http://SOME_URL.COM",
		"id": "SOME_ID",
		"key": "PROJECT_KEY",
		"name": " PROJECT_NAME"`}]}
```
* **URL**: `var URL = 'https://'+JIRA_INSTANCE+'.atlassian.net/rest/api/2/issue'` URL base que vai ser utilizada para fazer a request de criação do ticket.
* **REQUESTER_EMAIL**: `var REQUESTER_EMAIL = <EMAIL_THAT_WILL_BE_USED_TO_SEND_THE_TICKET_URL>` A cada criação de ticket, vai ser enviado um email com as informações do ticket para esse email.
* **SQUAD**: `var SQUAD = <YOUR_SQUAD_NAME>` Squad que vai ser referenciado na criação do ticket.

A última configuração necessária, é a criação do basic authentication (https://en.wikipedia.org/wiki/Basic_access_authentication) que vai ser enviado dentro do header da request
``` 
var headers = {
    "content-type": "application/json",
    "Accept": "application/json",
    "authorization":<BASIC_AUTH> // Base64 encoded 
  }
```

Para gerarmos essa autenticação, vamos precisar do token que foi criado no passo: **Configuração jira**.
A autenticação que o jira necessita é formada por username:token. Ex.: `seu_nome@seu.dominio.com.br:ASAS121asas12FFASDA12762` 
Além disso, precisamos gerar uma codificação base 64 dessa string. Existem diversas formas de gerar isso, um jeito simples é utilizar o site: https://codebeautify.org/base64-encode.

No caso do exemplo `seu_nome@seu.dominio.com.br:ASAS121asas12FFASDA12762` o base 64 seria: `c2V1X25vbWVAc2V1LmRvbWluaW8uY29tLmJyOkFTQVMxMjFhc2FzMTJGRkFTREExMjc2Mg==`. Então o nosso header ficaria:
``` 
var headers = {
    "content-type": "application/json",
    "Accept": "application/json",
    "authorization":"Base c2V1X25vbWVAc2V1LmRvbWluaW8uY29tLmJyOkFTQVMxMjFhc2FzMTJGRkFTREExMjc2Mg==" // Base64 encoded 
  }
```

Todas os campos que o script vai preencher no ticket estão definidos pela variavel **ticketData**
```
var ticketData = 
  {
    "fields": {
      "project":{ 
        "key": PROJECT_KEY
      },
      "priority": {
        "name": priority
      },
      "issuetype":{
        "name": type
      },
      "summary": summary,
      "description": bugDescription + "\n\nExpected: "+expected + "\n\nPrints: " +print,
      "components": [{ "name": platform}],
      "reporter": {"name": userName},
      "versions": [{"name": appVersion}],
      // The following custom fields are for the various strings and are simple text fields in JIRA
      // You can find all the custom fields by looking here: https://<YOUR_JIRA_INSTANCE>.atlassian.net/rest/api/latest/field/
      // Best way to find all fields supported in a ticket is looking for a real ticket: https://<YOUR_JIRA_INSTANCE>.atlassian.net/rest/api/3/issue/<ticket_id>
      "customfield_13503": {"value": SQUAD}
     }
  }
```
Voce pode descobrir a listagem dos nomes dos campos habilitados para o ticket acessando a url **https://<YOUR_JIRA_INSTANCE>.atlassian.net/rest/api/latest/field/**. Mas essa lista é bem extensa, então a minha sugestão é utilizar a url **https://<YOUR_JIRA_INSTANCE>.atlassian.net/rest/api/3/issue/<ticket_id>** para saber quais os campos que um ticket ja criado possui. Assim fica bem mais facil de entender quais os campos que voce quer preencher.

