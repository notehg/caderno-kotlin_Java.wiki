## Funções sem passar parâmetros:

Em funções em que não há necessidade  da utilização de parâmetros seu processo de criação e simples. Em primeiro lugar é necessário que seja criada uma função da seguinte forma `fun nomeFunção()`, após esse processo é necessário definir um valor ou mensagem a ser exibido quando a função for chamada como por exemplo ` println("Olá mundo");` . Depois do processo de estabelecer a função é preciso criar um campo que exiba o valor ou executar a função em questão como visto no exemplo a seguir: `fun main(){
olaMundo();}`
  



> Exemplo de código completo:

//Criação da minha função olaMundo()





`fun olaMundo(){`





` println("Olá mundo");`
  




`} `




`fun main(){`




`olaMundo();`




`}`
***

## Função passando parâmetros e concatenando valores:


Em funções em que  há necessidade  da utilização de parâmetros seu processo de criação é um pouco mais complexa. Em primeiro lugar é necessário que seja criada uma função da seguinte forma `fun nomeFunção()`, após esse processo é necessário definir um valor ou mensagem a ser exibido quando a função for chamada, ,assim como uma variável que recebera seu valor durante a execução do código, como por exemplo `fun bemV(nome: String) {
  println("Bem vindo " + nome )
}` . Depois do processo de estabelecer a função é preciso criar um campo que exiba o valor ou executar a função em questão, que contenha o valor da variável estabelecida anteriormente, como visto no exemplo a seguir: `fun main(){
bemV("Felipe")}`


> Exemplo código completo ,com uma variável  concatenada:

`fun bemV(nome: String) {`




`  println("Bem vindo " + nome )`




`}`



`fun main(){`





`bemV("Felipe")`



`}`




> Exemplo código completo ,com duas ou mais variáveis  concatenadas:

`fun idade(nome:String,idade:Int){`




`println(nome + "tem " + idade +" anos")`




`}`



`fun main(){`





`idade("felipe", 18)`



`}`





