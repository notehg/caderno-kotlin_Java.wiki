# O que é kotlin?


O Kotlin foi desenvolvido pela [JetBrains](https://www.jetbrains.com/pt-br/). Essa linguagem de programação surgiu com a proposta de ser simples, concisa, intuitiva e rápida para fazer, principalmente, aplicativos para o sistema operacional Android.

Devido à sua performance, o Kotlin foi rapidamente aceito pela comunidade de programadores e recebeu notoriedade das empresas. Pode-se dizer que a popularização do Kotlin cresceu nos últimos cinco anos, já que em 2017 o Google a apresentou como uma linguagem oficial para fazer o desenvolvimento de aplicações Android.

Apesar de ser utilizada especialmente no desenvolvimento de aplicativos, a linguagem também pode ser usada de outras maneiras.

“Kotlin é uma linguagem de programação multiuso. A gente consegue utilizá-la na programação back-end (recursos e estruturas que garantem a realização de ações em um site, por exemplo), front-end (parte visual de um site) mas é no desenvolvimento mobile, especialmente Android, que ela se destaca. Várias empresas que estão no mercado utilizam Kotlin e ser multiuso é uma grande vantagem dele”, explica Tomaz.


# Hello Word 

Para criar e exibir o comando "Hello word " em kotlin é necessário um processo dividido em alguma etapas:


* primeiramente a criação do arquivo main.kt,na IDE escolhida para o desenvolvimento.

* Após a criação do arquivo é necessário abrir a tag _fun main_ ,onde constara o código a ser executado : 


`fun main(){}`


* Para exibir a mensagem desejada a duas possibilidades _println_ e o _print_ ,cuja única diferença é que o _print_ não insere uma nova linha no final da saída enquanto _println_  sim. as seguir mostraremos a sintaxes dos dois código:

### Println

`fun main() {`




  `println("Hello World! ")} `


### Print

`fun main() {`




  `println("Hello World! ")} `


# Var 

* Agora para criar variáveis é necessário criar uma variável _Var_, como mostrado a seguir:

`fun main(){`




`  var  oi = "oi, amigo"}`

* Para exibir a valor salvo na variável basta usar um _println_ e o _print_, da seguinte forma:

### Println

`fun main() {`



 
`  var  oi = "oi, amigo"}`



  `println(oi)} `


### Print

`fun main() {`



 
`  var  oi = "oi, amigo"}`



  `println(oi)} `



## comentário em kotlin

* Para fazer um comentário em kotli basta colocar três barras antes do texto, como visto a seguir:

 fun main(){


 
`  var  oi = "oi, amigo"}`



 `println(oi)`


   
 ` ///mensgen de oi`


 
`  println(oi);`


 
`  ///println escreve em linhas diferentes`



  `println("Vamos programar em kotlin");`


 


código completo disponível em: https://github.com/notehg/caderno-kotlin_Java/blob/main/Helloword.kt