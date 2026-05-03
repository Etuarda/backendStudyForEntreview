# Programacao Assincrona

## Conceitos-chave
- Programacao assincrona permite lidar melhor com operacoes que demoram, como rede, disco e banco.
- Promises representam o resultado futuro de uma operacao que ainda esta em andamento.
- `async/await` melhora legibilidade sobre promises sem eliminar a natureza assincrona do fluxo.
- `Promise.all` permite coordenar varias operacoes em paralelo com um ponto unico de sincronizacao.

## O que e programacao assincrona
Em backend, muitas operacoes nao terminam imediatamente: uma consulta no banco, uma chamada HTTP externa ou leitura de arquivo depende de tempo de resposta. Programacao assincrona existe para evitar que o fluxo da aplicacao fique bloqueado enquanto essas operacoes ainda estao em andamento.

Na pratica, isso significa iniciar uma tarefa, liberar o processo para outras atividades e retomar o fluxo quando a resposta estiver pronta.

## Sincrono vs assincrono
- Sincrono: cada etapa espera a anterior terminar antes de continuar.
- Assincrono: o codigo pode iniciar uma operacao demorada e seguir com outras tarefas ate o resultado voltar.

Regra pratica:
- Se uma funcao depende do retorno de outra operacao lenta, o fluxo assincrono tende a ser a melhor escolha.
- Se tudo e simples, imediato e sem dependencia externa, um fluxo sincrono pode ser suficiente.

## Vantagens
- Melhora o uso do tempo em operacoes com delay.
- Reduz o risco de travar o fluxo por espera de I/O.
- Ajuda a coordenar etapas dependentes de resposta externa.
- Evita erros de ordem de execucao quando bem estruturada.

## Cuidados e trade-offs
- Curva de aprendizado maior do que fluxo puramente sincrono.
- Codigo mal estruturado pode ficar dificil de depurar.
- Concorrencia sem controle pode piorar latencia, consumo de memoria ou limites externos.
- Nem toda tarefa precisa virar fluxo assincrono complexo.

## Promises
Promise representa um valor que pode ser resolvido no futuro ou falhar. Ela costuma aparecer em tres estados conceituais:
- pendente
- resolvida
- rejeitada

Com promises, voce pode encadear comportamento para sucesso, erro e finalizacao.

## then, catch e finally
- `then`: processa o resultado quando a operacao funciona.
- `catch`: centraliza o tratamento de erro.
- `finally`: roda no fim independentemente de sucesso ou falha.

Esse trio ajuda a organizar fluxo assicrono com retorno explicito e tratamento de excecao previsivel.

## async/await
`async/await` e uma forma mais legivel de trabalhar com promises.

- Uma funcao `async` sempre retorna uma promise.
- `await` espera a resolucao de uma promise dentro de funcao `async`.
- `try/catch` costuma ser a forma mais clara de tratar erro nesse estilo.

## Quando async/await melhora o codigo
- Quando ha varias etapas dependentes uma da outra.
- Quando o encadeamento com `then` e `catch` esta ficando dificil de ler.
- Quando o tratamento de erro precisa ficar centralizado e explicito.

## Promise.all
`Promise.all` executa varias promises em paralelo e devolve uma unica promise:
- resolve quando todas resolvem
- rejeita assim que uma falha

Isso e util quando varias operacoes podem acontecer ao mesmo tempo e o proximo passo depende de todas elas.

## Quando usar Promise.all
- Buscar dados de varias fontes independentes.
- Executar varias consultas sem dependencia entre si.
- Carregar configuracoes ou recursos paralelos no bootstrap da aplicacao.

## Cuidados com Promise.all
- Uma falha cancela o resultado agregado do conjunto.
- Nem sempre paralelizar tudo e seguro para API externa ou banco.
- Use com criterio quando houver limite de taxa, concorrencia ou custo operacional.

## Exemplo pratico
```js
async function carregarDashboard(userId) {
	try {
		const [user, orders, notifications] = await Promise.all([
			buscarUsuario(userId),
			buscarPedidos(userId),
			buscarNotificacoes(userId)
		]);

		return { user, orders, notifications };
	} catch (error) {
		throw new Error('Falha ao montar dashboard');
	}
}
```

Nesse caso, as tres operacoes sao independentes e podem rodar em paralelo. Se qualquer uma falhar, o erro sobe de forma unica.

## Erros comuns
- Misturar callback, `then` e `await` sem criterio no mesmo fluxo.
- Esquecer `await` e trabalhar com a promise crua sem perceber.
- Usar `Promise.all` quando as operacoes dependem uma da outra.
- Disparar muitas promises em paralelo sem pensar em limite de recurso.
- Tratar assincronia como solucao para problema CPU-bound.

## Mini exercicio
Responda para cada caso se voce usaria `await` sequencial ou `Promise.all`:
1. Buscar perfil, pedidos e notificacoes do usuario em fontes independentes.
2. Criar pedido e depois registrar pagamento usando o ID gerado.
3. Consultar tres APIs externas com limite de requisicao agressivo.

## Checklist
- [ ] Sei diferenciar fluxo sincrono de assincrono.
- [ ] Sei explicar o que e uma Promise.
- [ ] Sei quando `async/await` melhora legibilidade.
- [ ] Sei quando usar `Promise.all` e qual seu principal risco.
- [ ] Sei evitar paralelismo sem controle em operacoes externas.

## Perguntas de revisao
1. Qual problema a programacao assincrona resolve em APIs backend?
2. Qual a diferenca entre `then/catch` e `async/await`?
3. Quando `Promise.all` e melhor do que esperar promises uma a uma?
4. O que acontece se uma promise falha dentro de `Promise.all`?
5. Por que assincronia nao resolve gargalo CPU-bound sozinha?