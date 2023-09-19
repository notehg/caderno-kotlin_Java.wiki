## Tutorial: Solicitando um Número e Exibindo o Dia da Semana em Kotlin

### Passo 1: Configuração Inicial

Certifique-se de que você tenha o ambiente de desenvolvimento Kotlin configurado. Você pode usar o IntelliJ IDEA, o Android Studio ou até mesmo o compilador Kotlin na linha de comando.

### Passo 2: Escrevendo o Código

Crie um novo arquivo Kotlin ou adicione o código ao arquivo Kotlin existente.

```kotlin
fun main() {
    // Solicita ao usuário um número de 1 a 7
    println("Digite um número de 1 a 7:")
    val dia = readLine()?.toIntOrNull()

    // Grade de resultados usando uma expressão when
    val result = when (dia) {
        1 -> "Domingo"
        2 -> "Segunda-feira"
        3 -> "Terça-feira"
        4 -> "Quarta-feira"
        5 -> "Quinta-feira"
        6 -> "Sexta-feira"
        7 -> "Sábado"
        else -> "Número inválido. Digite um número de 1 a 7."
    }

    // Exibe o resultado
    println("O número $dia que você escolheu representa: $result")
}
```

### Passo 3: Entendendo o Código

- O programa começa com uma função `main()` que é o ponto de entrada do programa.

- O código solicita ao usuário um número de 1 a 7 usando `readLine()`. A função `toIntOrNull()` é usada para converter a entrada em um número inteiro ou `null` se a entrada não for um número.

- Em seguida, o código usa uma expressão `when` para mapear o número inserido pelo usuário a um dia da semana correspondente. Se o número não estiver na faixa de 1 a 7, ele exibe "Número inválido."

- Finalmente, o programa exibe o resultado, mostrando o número inserido e o dia da semana correspondente.

### Passo 4: Executando o Programa

Compile e execute o programa. Você verá uma mensagem solicitando um número de 1 a 7. Após inserir o número, o programa exibirá o dia da semana correspondente ou uma mensagem de erro, caso o número seja inválido.

Agora você criou um programa simples em Kotlin que solicita entrada do usuário e fornece uma resposta com base nessa entrada! Isso pode ser útil como uma introdução ao uso de estruturas de controle condicionais em Kotlin.

link:https://replit.com/@notehg/days-of-the-week#main.kt