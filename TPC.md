## <a name="tpc-01">TPC 01</a> ##

* Instalar o [node.js](https://nodejs.org)
* Instalar o workshop [Javascripting do nodeschool.io/](https://github.com/sethvincent/javascripting)
* Resolver o maior número de exercícios do workshop Javascripting 

## <a name="tpc-02">TPC 02</a> ##

* Resolver o workshop [Functional Javascript](https://github.com/timoxley/functional-javascript-workshop)

## <a name="tpc-03">TPC 03</a> ##

* Resolver o workshop [Planet Proto](https://github.com/sporto/planetproto)

## <a name="tpc-04">TPC 04</a> ##

* Resolver o workshop [Learn you node](https://github.com/workshopper/learnyounode)

## <a name="tpc-05">TPC 05</a> ##

Alterar o programa `app06-tcp-server` para aceitar da linha de comando vários nomes de ficheiros.
A aplicação escuta alterações sobre todos os ficheiros e notifica todos os clientes.

## <a name="tpc-06">TPC 06</a> ##

1. Verificar que **falha** o cliente `app07-tcp-client.js` com a  execução do servidor `node app07-tcp-server-json.js file1.txt file3.txt file2.txt`
2. Verificar a correcção do ponto 1. com o cliente `app08-tcp-client-parser.js`
3. Implementar o serviço de teste `test-json-service.js` da secção _Implementing a Test Service_ do Capítulo 3 do livro verificando que falha o cliente `app07-tcp-client.js` e funciona o cliente `app08-tcp-client-parser.js`

## <a name="tpc-07">TPC 07</a> ##

* concluir os testes unitários [`stream-json-parser-test.js`](https://github.com/isel-leic-pi/PI-1819i-LI52D/blob/master/aula13-unit-tests/test/stream-json-parser-test.js) referentes aos casos 2 e 3.
* Substituir a utilização do `assert` pelo idioma `expect` da [biblioteca Chai](https://www.chaijs.com/api/bdd/).

**Referência**: Capítulo 5 - Behavior-Driven Development with Mocha and Chai

## <a name="tpc-08">TPC 08</a> ##

[Enunciado do Laboratório 3](https://github.com/isel-leic-pi/PI-1819i-LI52D/wiki/Laborat%C3%B3rio-3)

## <a name="tpc-09">TPC 09</a> ##

1. Implementar o módulo `parallel.js` que exporta a função utilitária `parallel(tasks, callback)` -- _Run the `tasks` array of functions in parallel. If any of the functions pass an error to its callback, the main `callback` is immediately called with the value of the error. Once the `tasks` have completed, the results are passed to the final `callback` as an array._

2. Implementar um teste unitário para o módulo anterior baseado no seguinte exemplo:

```js
const tasks = [
    cb => setTimeout(() => cb(null, 'one'), 200),
    cb => setTimeout(() => cb(null, 'two'), 100)
]
parallel(tasks,(err, results) => {
    // the results array will equal ['one','two'] even though
    // the second function had a shorter timeout.
})
```

3. Alterar a implementação do método [addBook()](https://github.com/isel-leic-pi/PI-1819i-LI52D/blob/master/aula19-b4-addBook-to-Bundle/lib/bundles.js#L42) para que os dois pedidos GET de `books` e `bundles` sejam executados em paralelo através da utilização da função `parallel` do ponto 1.

## <a name="tpc-10">TPC 10</a> ##

Implementar a função `addBook` de `bundles` baseada em `Promise` e corrigir o respectivo teste unitário.

## <a name="tpc-11">TPC 11</a> ##

Reformulação de `bundle-web-api` para utilização da nova API de `bundles` baseada em `Promise`.

Validar que a colecção `bundles-i52d.postman_collection.json` continua a passar correctamente os testes unitários.

## <a name="tpc-12">TPC 12</a> ##

Ligar o documento `b4index.html` com a css `bootstrap.css` e adicionar os atributos `class` aos elementos da barra de navegação para adoptarem o respectivo estilo do _bootstrap_.

## <a name="tpc-13">TPC 13</a> ##

Em `bookSearch.js`, a partir do resultado da pesquisa de livros (i.e. array `books`) devem construir dinamicamente uma tabela HTML com base num template `Handlebars`.
