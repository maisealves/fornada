## User stories e critérios de aceite (MVP: aviso de fornada)

### US01: Avisar que o pão saiu
**Como** padeiro, **quero** avisar que o pão saiu com um toque, **para** não parar o serviço.

| Situação | Dado que | Quando | Então |
|---|---|---|---|
| Tudo certo | há clientes inscritos | o padeiro toca em "Saiu do forno" | o aviso é enviado e ele vê "Aviso enviado para X clientes" |
| Exceção | não há nenhum cliente inscrito | o padeiro toca em "Saiu do forno" | ele vê "Ainda não há clientes inscritos" |
| Erro | o padeiro está sem internet | ele toca no botão | o app mostra que o aviso não foi enviado e oferece tentar de novo |

### US02: Receber o aviso
**Como** cliente que compra pão no fim da tarde, **quero** receber um aviso quando o pão sair do forno, **para** não perder a viagem e levar pão quente.

| Situação | Dado que | Quando | Então |
|---|---|---|---|
| Tudo certo | a cliente está inscrita | o padeiro toca em "Saiu do forno" | ela recebe o aviso em até 1 minuto, com o nome da padaria e o tipo de pão |
| Exceção | a cliente saiu da lista | uma fornada sai | ela não recebe nada |
| Erro | o SMS não pôde ser entregue, porque o número da cliente não existe mais | o padeiro toca em "Saiu do forno" |ela não recebe nada, os demais clientes recebem o aviso normalmente e o padeiro vê "Aviso enviado para X clientes; 1 não foi entregue|

### US03: Inscrever-se de um jeito simples
**Como** cliente que não usa muito o celular, **quero** me inscrever de um jeito simples, **para** receber o aviso do pão sem precisar pedir ajuda.

| Situação | Dado que | Quando | Então |
|---|---|---|---|
| Tudo certo | a cliente abre a página da Fornada pela primeira vez | ela se inscreve | a inscrição é concluída em no máximo 2 toques, sem pedir senha, e ela vê uma mensagem confirmando que está inscrita |
| Exceção | a cliente já está inscrita | ela tenta se inscrever de novo | ela vê "Você já está inscrita" e não é criada uma segunda inscrição |
| Erro | a cliente digita o telefone com um número faltando | ela toca em inscrever | ela vê "Faltou um número no telefone. Confira e tente de novo", sem perder o que já digitou |

### US04: Sair da lista (LGPD)
**Como** cliente, **quero** sair da lista de avisos sozinha, a qualquer momento, **para** não ser mais incomodada com avisos que não quero receber.

| Situação | Dado que | Quando | Então |
|---|---|---|---|
| Tudo certo | a cliente está inscrita | ela toca em "Quero sair da lista" | ela vê "Você saiu da lista", não recebe mais avisos e o telefone dela é apagado |
| Exceção | a cliente toca em sair por engano | aparece a pergunta "Tem certeza?" | ela pode cancelar e continua inscrita |
| Erro | a cliente está sem internet | ela toca em "Quero sair da lista" | ela vê "Não deu para sair agora. Tente de novo" e continua na lista até conseguir |
