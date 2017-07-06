Este projeto utiliza **Node** para programar em Javascript no servidor. Com isso temos acesso ao *npm*, que é o gerenciador de pacotes do node, e assim podemos utilizar uma infinidade de bibliotecas open-source que compõem o ecossistema ao redor do Javascript atualmente.

O link para a documentação oficial de todas essas bibliotecas está no menu lateral da wiki. A seguir mostrarei algumas das principais bibliotecas utilizadas na aplicação:

## Express
Web framework para Node.js, é o responsável por gerenciar as rotas, definir os métodos da nossa API e servir o servidor da nossa aplicação utilizando Node.

Uma simples aplicação Express pode ser escrita da seguinte forma:
```javascript
const express = require('express');
const app = express();

app.get('/', function (req, res) {
  res.send('Olá mundo!');
});

app.listen(3000, function () {
  console.log('Aplicação de exemplo rodando na porta 3000!');
});
```

O código acima:

1. Define uma rota '/' em que será mostrado o texto: *Olá mundo!*
2. Roda um servidor de aplicação na porta 3000 que vai servir nossas rotas definidas

Ao acessar a página localhost:3000, o usuário verá a mensagem, e qualquer outra página retornará um código 404 de página não encontrada.

Podem ser definidos quaisquer métodos http válidos como rotas no express:

```javascript
app.get('/', function (req, res) {
  res.send('Olá mundo!');
});

app.post('/', function (req, res) {
  res.send('Recebeu um request do tipo POST');
});

app.put('/user', function (req, res) {
  res.send('Recebeu um request do tipo PUT em /user');
});
```

## Pug <img src="https://cdn.rawgit.com/pugjs/pug-logo/eec436cee8fd9d1726d7839cbe99d1f694692c0c/SVG/pug-final-logo-_-colour-128.svg" height="30" align="center">

Pug (anteriormente chamado Jade) é a *template engine* que o projeto utiliza em conjunto com o express para gerar as páginas html. Código escrito em pug se torna HTML. Utiliza-se uma linguagem de templates pois queremos carregar informações do banco de dados em nossas páginas HTML, para isso o express envia as informações da rota para o arquivo pug, que renderiza as informações como HTML para nós.

Para utilizar em nosso projeto, devemos primeiro dizer ao express que queremos o pug como *template engine*:
```javascript
// configuração de template engine
app.set('views', path.join(__dirname, 'views')); // Essa é a pasta onde deixamos nossos arquivos .pug
app.set('view engine', 'pug'); // Aqui dizemos ao express que queremos o pug como view engine
```

Podemos então definir uma rota no express que passará informações para um arquivo pug da seguinte forma:
```javascript
app.get('/', function (req, res) {
  res.render('index', {
    titulo: 'Início',
    usuarioAtual: 'tibuurcio'
  });
});
```

Ao visitar o caminho `'/'`, o express irá procurar um arquivo chamado `index.pug`, que pode ser escrito assim:
```jade
doctype html
html
  head
    title= titulo
  body
    h2 Bem vindo #{usuarioAtual}!
```

No arquivo .pug, podemos utilizamos as variáveis `titulo` e `usuarioAtual` passadas pela função de rota do express, e teremos o seguinte código HTML como resultado:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Início</title>
  </head>
  <body>
    <h2>Bem vindo tibuurcio!</h1>
  </body>
</html>
```

Como o arquivo .pug ainda não é html, podemos executar javascript ao colocar um `-` antes do código:

```jade
- for (var x = 0; x < 3; x++)
  li item
```

Resulta em
```html
<li>item</li>
<li>item</li>
<li>item</li>
```

Estruturas condicionais:
```jade
- var media = 7.1
div
  if media > 7.0
    p Você foi aprovado 👍!
  else
    p Você foi reprovado 🙅‍♂️!
```

Resultado:

```html
<div>
  <p>Você foi aprovado 👍!</p>
</div>
```


