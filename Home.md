Bem Vindo ao Quais-filmes-assistir wiki!

Na documentação do projeto vai ser explicado algumas partes de código, porque eles foram usados e qual a finalidade deles.


`localStorage`
`A estrutura de storage de dados é bem simples, composta pelo par chave e valor. Um exemplo:`
`{`
`     chave: valor;`
`}`
`os dados que serão gravados ali precisam ser convertidos para strings antes de serem gravados. Para fazer isso, basta usar o método JSON.stringify() antes de passar o valor para o setItem().`

`localStorage.setItem() para criar um novo par de chave: valor;`
`localStorage.getItem() para recuperar o valor do par chave: valor;`
`localStorage.removeItem() para remover um par específico;`
`localStorage.clear() apaga TODOS os pares gravados pro aquele domínio;`

`//Trazer os dados do localStorage para pagina`
`//usa o getItem`