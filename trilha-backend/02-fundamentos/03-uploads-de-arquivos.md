# Uploads de Arquivos

## Objetivo
Entender como APIs Node.js recebem arquivos enviados pelo cliente, quais middlewares ajudam nesse processo e quais cuidados basicos evitam falhas e riscos de seguranca.

## Conceitos-chave
- Upload e o envio de arquivo do cliente para o servidor.
- Em APIs Express, uploads costumam ser tratados por middlewares como `multer` ou `express-fileupload`.
- O formato mais comum para envio de arquivo via formulario e `multipart/form-data`.
- Upload exige validacao de tamanho, tipo de arquivo, nome e destino de armazenamento.

## O que e upload
Upload acontece quando o cliente envia um ou mais arquivos para o servidor. Em backend, isso aparece em casos como:
- foto de perfil
- anexo de documento
- planilha importada
- imagem de produto

Ao contrario de um JSON comum, o arquivo trafega em uma estrutura apropriada para binarios e campos mistos, normalmente com `multipart/form-data`.

## Como funciona no backend
O fluxo pratico costuma ser:
1. Cliente envia formulario ou requisicao HTTP com arquivo.
2. Middleware de upload interpreta o corpo da requisicao.
3. API valida nome, tipo, tamanho e regra de negocio.
4. Arquivo e salvo em disco, memoria ou storage externo.
5. Servidor responde com sucesso ou erro padronizado.

Sem middleware adequado, Express nao trata upload de arquivo sozinho de forma conveniente.

## Bibliotecas comuns
- `multer`: muito usada em APIs Express para tratar upload multipart.
- `express-fileupload`: alternativa simples para cenarios introdutorios.
- `formidable`: opcao conhecida para parsing de formularios e arquivos.

Na pratica, `multer` e uma escolha comum porque integra bem com rotas Express e oferece controle claro de armazenamento e filtros.

## Exemplo com multer
```js
const express = require('express');
const multer = require('multer');

const app = express();

const storage = multer.diskStorage({
	destination: 'uploads/',
	filename: (req, file, callback) => {
		callback(null, `${Date.now()}-${file.originalname}`);
	}
});

const upload = multer({ storage });

app.post('/upload', upload.single('arquivo'), (req, res) => {
	res.json({
		message: 'Upload realizado com sucesso',
		file: req.file.filename
	});
});
```

Nesse exemplo, a rota recebe um arquivo no campo `arquivo`, salva em disco e devolve informacao basica sobre o upload.

## Tipos de armazenamento
- Disco local: simples para estudo e ambientes pequenos.
- Memoria: util para fluxos temporarios, mas exige cuidado com consumo de RAM.
- Storage externo: S3 e similares quando a aplicacao precisa escalar ou separar arquivos do servidor.

## Validacoes essenciais
- Limite de tamanho do arquivo.
- Tipos MIME ou extensoes permitidas.
- Nome de arquivo tratado para evitar conflito ou abuso.
- Quantidade maxima de arquivos por requisicao.
- Regra de autorizacao para quem pode enviar e acessar.

## Tratamento de erro
Upload falha com frequencia por:
- arquivo grande demais
- tipo invalido
- campo ausente
- permissao de pasta
- erro interno ao salvar

Por isso, middleware de erro e resposta padronizada sao importantes tambem nesse fluxo.

## Cuidados de seguranca
- Nao confiar apenas na extensao do arquivo.
- Evitar salvar em pasta publica sem criterio.
- Validar tipo e tamanho antes de persistir.
- Nao sobrescrever arquivos por nome original sem tratamento.
- Considerar antivirus, varredura ou quarentena em cenarios sensiveis.

## Quando esse tema importa em entrevista
- Quando a vaga envolve API de cadastro com anexos.
- Quando o sistema lida com imagem, PDF ou importacao de planilha.
- Quando o entrevistador quer avaliar se voce pensa em validacao e seguranca alem do "funciona na minha maquina".

## Resposta curta para entrevista
Uploads em Express normalmente sao tratados com middleware como `multer`, que processa requisicoes `multipart/form-data`, extrai o arquivo e permite validar tamanho, tipo e destino antes de salvar. O ponto importante nao e so receber o arquivo, mas controlar seguranca, erros e armazenamento.

## Mini exercicio
Desenhe uma rota `POST /upload-avatar` e responda:
1. Qual campo do formulario receberia o arquivo?
2. Onde voce salvaria esse arquivo em ambiente local?
3. Quais validacoes voce aplicaria antes de aceitar o upload?

## Checklist
- [ ] Sei explicar o que muda entre JSON comum e `multipart/form-data`.
- [ ] Sei citar um middleware de upload em Express.
- [ ] Sei descrever validacoes minimas de upload.
- [ ] Sei explicar por que upload envolve risco de seguranca.
- [ ] Sei diferenciar armazenamento local e storage externo.

## Perguntas de revisao
1. Por que Express sozinho nao e suficiente para tratar upload com conforto?
2. Quando `multer` faz sentido em uma API?
3. Quais validacoes voce aplicaria em upload de imagem?
4. Qual o risco de confiar apenas no nome original do arquivo?
5. Quando vale enviar arquivo para storage externo em vez de disco local?