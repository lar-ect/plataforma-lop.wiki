Para rodar o projeto no seu computador, tenha certeza que você tem o **Node** e o **npm** instalado. Para tanto, digite o seguinte comando no terminal:

```
$ node --version
v7.6.0

$ npm --version
v5.0.0
```

> Nota: A sua versão do **Node** deve ser maior ou igual a **`7.6.0`** pois o projeto utiliza algumas funcionalidades que só estão implementadas nas versões mais novas do Node. Se você tem uma versão mais antiga instalada, siga as instruções no [site do Node](https://nodejs.org) para instalar uma versão mais atualizada.

Com o *Node* e o *npm* instalados, clone o repositório e execute o comando `npm install` para instalação das dependências.

```
$ git clone https://github.com/lar-ect/plataforma-lop.git
$ cd plataforma-lop
$ npm install
```

Em seguida, você já estará apto a rodar o projeto e fazer modificações no mesmo utilizando o comando `npm run dev`:

```
$ npm run dev
[📦] Webpack is watching the files…
[💻] Servidor rodando na porta: 8080

...
```

Diversas outras mensagens serão exibidas no terminal, mas já podemos abrir a url <a target="_blank" href="http://localhost:8080">http://localhost:8080</a> no navegador que o projeto já estará rodando.

Estamos utilizando o [express](http://expressjs.com/) como web framework para rodar o servidor e o [webpack](https://webpack.js.org/) como bundler para nossos arquivos estáticos. Para saber mais sobre as tecnologias utilizadas, visite a página da wiki sobre **[tecnologias do projeto](https://github.com/lar-ect/plataforma-lop/wiki/Tecnologias-utilizadas)**



