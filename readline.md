Claro, aqui está um tutorial passo a passo para o uso do `readLine` e suas variações em Kotlin:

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