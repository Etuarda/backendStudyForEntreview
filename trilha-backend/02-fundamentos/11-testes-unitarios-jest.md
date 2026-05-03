# Testes Unitarios e Jest

## Objetivo
Entender o que sao testes unitarios, por que eles importam em projetos backend e como iniciar uma suite simples de testes em Node.js usando Jest.

## Conceitos-chave
- Testes unitarios validam partes pequenas do sistema de forma isolada.
- O foco costuma estar em funcoes, metodos e classes com comportamento previsivel.
- O Jest e um framework de testes popular no ecossistema JavaScript e Node.js.
- Testes ajudam a detectar erro cedo, apoiar refatoracao e aumentar confianca na manutencao do codigo.

## O que sao testes unitarios
Teste unitario e o teste aplicado a uma unidade pequena do sistema, como uma funcao, metodo ou classe. A ideia central e verificar comportamento isolado, sem depender desnecessariamente de banco, fila, API externa ou outros componentes mais lentos.

Em backend, isso ajuda a validar regras de negocio com rapidez e repetibilidade.

## Caracteristicas principais
- Isolamento: cada parte e validada separadamente.
- Velocidade: o teste tende a rodar rapido por depender de poucos elementos.
- Repeticao: pode ser executado muitas vezes durante desenvolvimento e refatoracao.
- Feedback cedo: erros de logica aparecem antes de chegar em ambiente mais caro de testar.

## Vantagens
- Detecta problema cedo no ciclo de desenvolvimento.
- Incentiva codigo mais modular e mais facil de manter.
- Reduz medo de refatorar regras existentes.
- Melhora clareza sobre o comportamento esperado das funcoes.

## O que testes unitarios nao resolvem sozinhos
- Nao substituem testes de integracao.
- Nao garantem que banco, rede ou fila estejam corretos.
- Nao compensam arquitetura confusa ou logica mal modelada.

Eles sao parte da base de qualidade, nao a estrategia inteira.

## Ferramentas comuns
- Jest
- Mocha
- Jasmine

Neste modulo, o ponto de entrada mais simples e o Jest por ter boa documentacao, configuracao enxuta e adocao ampla.

## Sobre o Jest
Jest e um framework de testes para JavaScript muito usado em projetos Node.js. Ele e conhecido por:
- simplicidade de uso
- configuracao minima
- API amigavel para iniciantes
- suporte a varios tipos de teste

Em fundamentos, o uso principal aqui e para testes unitarios simples em funcoes e modulos pequenos.

## Por que Jest e uma boa porta de entrada
- Em muitos casos funciona com pouca configuracao inicial.
- Integra bem com scripts do `package.json`.
- Tem sintaxe simples com `describe`, `test` e `expect`.
- Facilita criar uma rotina basica de qualidade cedo no projeto.

## Estrutura minima com Jest
Exemplo de script no `package.json`:

```json
{
	"scripts": {
		"test": "jest"
	}
}
```

Instalacao tipica como dependencia de desenvolvimento:

```bash
npm install -D jest
```

## Exemplo pratico
Arquivo `calculadora.js`:

```js
function somar(a, b) {
	return a + b;
}

module.exports = { somar };
```

Arquivo `calculadora.test.js`:

```js
const { somar } = require('./calculadora');

describe('calculadora', () => {
	test('soma dois numeros corretamente', () => {
		expect(somar(2, 3)).toBe(5);
	});

	test('soma numeros negativos', () => {
		expect(somar(-1, -2)).toBe(-3);
	});
	});
```

Com isso, voce ja consegue rodar `npm test` e validar um comportamento simples de forma automatizada.

## O que testar primeiro
- Funcoes puras com entrada e saida clara.
- Regras de calculo, validacao e transformacao.
- Casos normais e casos de borda.

Evite comecar por partes muito acopladas a banco ou HTTP se o objetivo e aprender teste unitario.

## Boas praticas iniciais
- Nomear testes pelo comportamento esperado.
- Cobrir cenarios de sucesso e falha.
- Manter testes pequenos e legiveis.
- Evitar duplicacao desnecessaria de setup.
- Nao escrever teste que depende de ordem acidental de execucao.

## Erros comuns
- Chamar de teste unitario algo que depende de varios componentes externos.
- Testar implementacao interna em vez de comportamento observavel.
- Escrever testes dificeis de ler.
- Ignorar casos de borda.
- Deixar a suite quebrada por longos periodos e perder confianca nela.

## Quando esse tema importa em entrevista
- Quando voce precisa defender qualidade de codigo.
- Quando querem avaliar se voce sabe refatorar com seguranca.
- Quando a vaga exige manutencao de API existente com regressao controlada.

## Resposta curta para entrevista
Testes unitarios validam partes pequenas do sistema de forma isolada, normalmente funcoes e regras de negocio. Em Node.js, uma forma simples de comecar e usar Jest, que oferece configuracao enxuta, API amigavel e boa integracao com `npm test`.

## Mini exercicio
Crie uma funcao `ehPar(numero)` e escreva testes para:
1. numero par
2. numero impar
3. zero
4. valor invalido, se voce decidir tratar esse caso

## Checklist
- [ ] Sei explicar o que e teste unitario.
- [ ] Sei diferenciar teste unitario de teste de integracao.
- [ ] Sei configurar um script simples de Jest.
- [ ] Sei escrever um teste basico com `test` e `expect`.
- [ ] Sei escolher uma funcao simples para ser minha primeira cobertura automatizada.

## Perguntas de revisao
1. O que torna um teste realmente unitario?
2. Por que testes unitarios costumam ser rapidos?
3. Quando Jest e uma boa escolha em Node.js?
4. O que vale mais no inicio: quantidade de testes ou clareza do comportamento coberto?
5. Por que testes ajudam na refatoracao?