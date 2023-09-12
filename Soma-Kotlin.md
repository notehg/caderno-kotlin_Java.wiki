Claro, vou guiá-lo passo a passo na criação do código Kotlin que solicita dois números ao usuário, os soma e exibe o resultado. Aqui está o passo a passo:

1. Importe a classe `Scanner` para permitir a leitura de entrada do usuário.
2. Crie uma função `main` como ponto de entrada do programa.
3. Crie um objeto `Scanner` para ler a entrada do usuário a partir do console.
4. Use `println` para exibir uma mensagem pedindo ao usuário que digite o primeiro valor.
5. Use `scanner.nextDouble()` para ler o primeiro valor como um número de ponto flutuante.
6. Repita os passos 4 e 5 para o segundo valor.
7. Calcule a soma dos dois valores e armazene o resultado em uma variável chamada `resultado`.
8. Use `println` para exibir o resultado.

Aqui está o código completo:

```kotlin
import java.util.Scanner

fun main(args: Array<String>) {
    val scanner = Scanner(System.`in`)
    
    println("Digite um valor: ")
    val input1 = scanner.nextDouble()

    println("Digite outro valor: ")
    val input2 = scanner.nextDouble()

    val resultado = input1 + input2
    
    println("O resultado é: $resultado")
    
    scanner.close()
}
```

link:https://replit.com/@notehg/soma-e-input#main.kt