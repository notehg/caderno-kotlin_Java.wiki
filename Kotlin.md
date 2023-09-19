# O que é kotlin?


O Kotlin foi desenvolvido pela JetBrains. Essa linguagem de programação surgiu com a proposta de ser simples, concisa, intuitiva e rápida para fazer, principalmente, aplicativos para o sistema operacional Android.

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


## Tutorial: Usando `readLine` e Suas Variações em Kotlin

### Passo 1: Configuração Inicial

Certifique-se de que você tenha o ambiente de desenvolvimento Kotlin configurado. Você pode usar o IntelliJ IDEA, o Android Studio ou até mesmo o compilador Kotlin na linha de comando.

### Passo 2: Importando Pacotes

Não é necessário importar pacotes específicos para usar o `readLine`, pois ele faz parte da biblioteca padrão do Kotlin.

### Passo 3: Uso Básico do `readLine`

Vamos começar com o uso mais simples do `readLine`, que envolve a leitura de uma única linha de entrada do usuário e sua impressão no console:

```kotlin
fun main() {
    print("Digite alguma coisa: ")
    val input = readLine()
    println("Você digitou: $input")
}
```

Execute o programa e veja como ele permite que você digite algo e, em seguida, exibe o que você digitou.

### Passo 4: Conversão de Tipos

Frequentemente, você precisará converter a entrada do usuário em tipos diferentes, como números inteiros ou decimais. Vamos ver como fazer isso:

```kotlin
fun main() {
    print("Digite um número inteiro: ")
    val userInput = readLine()
    val number = userInput?.toIntOrNull()
    if (number != null) {
        println("Você digitou o número: $number")
    } else {
        println("Isso não é um número inteiro válido.")
    }
}
```

Este programa solicita um número inteiro ao usuário, tenta convertê-lo e, em seguida, fornece feedback com base na entrada.

### Passo 5: Tratando Exceções

É uma boa prática envolver o uso do `readLine` em um bloco `try-catch` para lidar com possíveis exceções de `IOException`:

```kotlin
fun main() {
    try {
        print("Digite algo: ")
        val input = readLine()
        println("Você digitou: $input")
    } catch (e: IOException) {
        println("Erro ao ler a entrada.")
    }
}
```

Desta forma, você está preparado para lidar com erros de entrada/saída que possam ocorrer durante a leitura.

### Passo 6: Lendo Múltiplas Linhas

Você também pode usar o `readLine` em um loop para ler várias linhas até que uma condição de saída seja atendida:

```kotlin
fun main() {
    val lines = mutableListOf<String>()
    while (true) {
        print("Digite uma linha (ou digite 'sair' para sair): ")
        val line = readLine() ?: break // Encerra o loop quando a entrada é nula (EOF)
        lines.add(line)
    }
    println("Linhas lidas:")
    for (line in lines) {
        println(line)
    }
}
```

Isso permite que o usuário insira várias linhas até que decida sair digitando "sair".

### Passo 7: Usando um Prompt

Para tornar a interação com o usuário mais clara, você pode fornecer um prompt ao usuário antes de chamar o `readLine`:

```kotlin
fun main() {
    print("Por favor, digite seu nome: ")
    val name = readLine()
    println("Olá, $name!")
}
```

Agora você tem um programa que solicita ao usuário que insira seu nome antes de cumprimentá-lo.

### Conclusão

Este tutorial cobriu o uso básico do `readLine` e algumas de suas variações em Kotlin. Com esses conceitos em mente, você pode criar aplicativos interativos que coletam entrada do usuário e realizam operações com base nessa entrada. Lembre-se sempre de tratar exceções e validar a entrada do usuário para tornar seu programa mais robusto.