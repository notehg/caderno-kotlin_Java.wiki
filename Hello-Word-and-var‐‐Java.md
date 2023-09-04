# O que é java?

Java é uma linguagem de programação e plataforma de computação liberada pela primeira vez pela Sun Microsystems em 1995. De um início humilde, ela evoluiu para uma grande participação no mundo digital dos dias atuais, oferecendo a plataforma confiável na qual muitos serviços e aplicativos são desenvolvidos. Produtos e serviços novos e inovadores projetados para o futuro continuam a confiar no Java também.

Embora a maioria dos aplicativos Java modernos combine o runtime e o aplicativo Java, ainda há muitos aplicativos e até mesmo alguns sites que só funcionarão se você tiver um Java instalado no desktop. O java.com, este site, foi projetado para consumidores que ainda precisam do Java em seus aplicativos de desktop – especificamente aplicativos com foco no Java 8.

## Como utilizar java?
 
Para conseguir utilizar o java é necessário saber se o java já esta instalado no seu computador, caso não esteja instalado é necessário fazer a sua instalação. Além disso é necessário uma  engine  de programação ,sendo a mais recomendada o Dr.java.

## Hello Word 

Para criar e exibir o comando "Hello word " em Java é necessário um processo dividido em alguma etapas:


* primeiramente a criação do arquivo main.java ,na IDE escolhida para o desenvolvimento.

* Após a criação do arquivo é necessário abrir a tag _public class Main_ ,onde constara o código a ser executado e deve ter o mesmo nome do arquivo a ser executado : 


`public class Main {`




` public static void main(String[] args) {`




`  }`
`}`

* Para exibir a mensagem é necessário utilizar   _println_:

### Println


`public class Main {`




` public static void main(String[] args) {`





` System.out.println("Hello word");`


`  }`
`}`



# Var 

* Agora para criar variáveis é necessário criar uma variável que tenha um tipo especifico para armazenar o valor. Seus principais exemplos são:


> **String**- armazena texto, como "Olá". Os valores da string estão entre aspas duplas;
> **int**- armazena inteiros (números inteiros), sem decimais, como 123 ou -123;
> **float**- armazena números de ponto flutuante, com decimais, como 19,99 ou -19,99;
> **char**- armazena caracteres únicos, como 'a' ou 'B'. Os valores de caracteres estão entre aspas simples;
> **boolean**- armazena valores com dois estados: verdadeiro ou falso ;

para o nosso projeto usaremos uma variável do tipo string ,como mostrado a seguir:

`public class Main {`




` public static void main(String[] args) {`





` String ola= "Hello word";`



`  }`
`}`

* Para exibir a valor salvo na variável basta usar um _println_, da seguinte forma:



`public class Main {`




` public static void main(String[] args) {`





` String ola= "Hello word";`



`System.out.println(ola);`




`  }`
`}`



## comentário em java

* Para fazer um comentário em java basta colocar três barras antes do texto, como visto a seguir:

 `public class Main {`




` public static void main(String[] args) {`





` String ola= "Hello word";`


 ` ///mensgen de oi`



`System.out.println(ola);`




`  }`
`}`


código completo disponível em: https://github.com/notehg/caderno-kotlin_Java/blob/main/Helloword.kt