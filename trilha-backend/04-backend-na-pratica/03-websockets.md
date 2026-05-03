# WebSockets

## Objetivo
Entender o que sao WebSockets, quando fazem sentido em backend Node.js e quais cuidados praticos existem ao implementar comunicacao em tempo real.

## Conceitos-chave
- WebSocket e um protocolo de comunicacao bidirecional em tempo real.
- Diferente do HTTP tradicional, a conexao permanece aberta.
- Cliente e servidor podem enviar mensagens a qualquer momento.
- E util para chat, notificacao, rastreamento e atualizacao de status em tempo real.

## O que sao WebSockets
WebSockets permitem trocar dados continuamente entre cliente e servidor por uma conexao aberta. Isso reduz a necessidade de fazer varias requisicoes curtas para descobrir se algo mudou.

Em backend, o valor aparece quando a informacao precisa chegar rapido ao cliente, como:
- chat
- notificacoes instantaneas
- status de pedido
- painel em tempo real

## Como funcionam
Fluxo basico:
1. o cliente abre conexao com o servidor
2. o servidor aceita e mantem a conexao aberta
3. ambos podem enviar mensagem a qualquer momento
4. a conexao so fecha quando cliente, servidor ou rede encerram o canal

## Vantagens
- Menor latencia para eventos em tempo real.
- Menos overhead do que polling frequente por HTTP.
- Melhor experiencia para fluxos que dependem de atualizacao continua.

## Desvantagens e trade-offs
- Gestao de conexao e reconexao e mais complexa.
- Servidor pode consumir mais recursos ao manter varias conexoes abertas.
- Escalabilidade exige cuidado extra com estado, balanceamento e broadcast.
- Nem todo problema precisa de tempo real; em muitos casos webhook ou polling resolvem com menos custo.

## Socket.IO como porta de entrada
Uma biblioteca comum no ecossistema Node.js e o `socket.io`, que simplifica conexao, desconexao e emissao de eventos.

Exemplo conceitual:

```js
const { Server } = require('socket.io');

const io = new Server(httpServer, {
	cors: { origin: '*' }
});

io.on('connection', (socket) => {
	console.log('cliente conectado', socket.id);

	socket.on('message', (payload) => {
		io.emit('message', payload);
	});

	socket.on('disconnect', () => {
		console.log('cliente desconectado', socket.id);
	});
});
```

Esse exemplo mostra tres pontos centrais:
- abertura de conexao
- tratamento de evento recebido
- tratamento de desconexao

## Caso pratico comum
Um caso didatico forte e atualizar status de pedido em tempo real. Em vez de o cliente consultar a API a cada poucos segundos, o servidor avisa quando o pedido muda de estado.

## Cuidados praticos
- Definir quais eventos realmente precisam de tempo real.
- Planejar reconexao e perda temporaria de rede.
- Autenticar conexoes quando o canal transporta dado sensivel.
- Monitorar conexoes abertas e volume de mensagens.
- Evitar mandar evento demais sem filtro ou segmentacao.

## Quando esse tema importa em entrevista
- Quando a vaga cita chat, notificacao, tracking ou painel ao vivo.
- Quando querem avaliar se voce diferencia HTTP request-response de canal persistente.
- Quando precisam saber se voce entende o custo operacional de tempo real.

## Resposta curta para entrevista
WebSocket e um protocolo de comunicacao bidirecional em tempo real que mantem conexao aberta entre cliente e servidor. Em Node.js, ele costuma ser usado em chat, notificacao e status em tempo real, mas exige cuidado maior com reconexao, autenticacao e escalabilidade.

## Mini exercicio
Considere uma aplicacao de restaurante.
1. Em que momento um evento em tempo real melhora a experiencia do usuario?
2. Quando polling simples poderia ser suficiente?
3. Que dado voce mandaria em evento de atualizacao de pedido?

## Checklist
- [ ] Sei explicar a diferenca entre HTTP e WebSocket.
- [ ] Sei citar ao menos dois cenarios de uso de tempo real.
- [ ] Sei explicar um trade-off de usar WebSockets.
- [ ] Sei descrever o papel de eventos de conexao, mensagem e desconexao.
- [ ] Sei justificar quando tempo real nao vale o custo.

## Perguntas de revisao
1. Por que WebSocket reduz latencia em certos fluxos?
2. Qual o principal custo operacional de manter conexoes abertas?
3. Quando Socket.IO ajuda mais do que implementar tudo manualmente?
4. Como voce decidiria entre polling e WebSocket?