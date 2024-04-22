# Conceitos na prática 
## Livro 2 📖
> ### Algoritmos

Algoritmos em JavaScript são sequências de instruções bem definidas para resolver um problema ou realizar uma tarefa específica. Para exemplificar, considere um algoritmo simples que encontra o maior número em uma lista de valores.

```function findMax(numbers) {
  let max = numbers[0]; // Inicializa a variável 'max' com o primeiro valor da lista
  for (let i = 1; i < numbers.length; i++) { // Itera sobre a lista começando do segundo elemento
    if (numbers[i] > max) { // Se o elemento atual for maior que 'max', atualiza 'max'
      max = numbers[i];
    }
  }
  return max; // Retorna o maior valor encontrado
}

const numbers = [3, 10, 7, 2, 9]; // Uma lista de números
console.log("O maior número é:", findMax(numbers)); // Usa a função para encontrar o maior número
```
------------

> ### Fluxo de Controle

O fluxo de controle em JavaScript refere-se à ordem em que as instruções e operações são executadas em um programa. Isso envolve estruturas sequências, loops e condições. Para entender o fluxo de controle, vamos considerar um exemplo sequencial onde imprimimos uma sequência de mensagens no console, um exemplo com "if-else" para decisões e "for" para loops (repetição).

> #### Exemplo 1: Sequencial

```// Declaração de variáveis
const nome = "João";
const idade = 25;

// Imprimir mensagens no console
console.log("Olá, " + nome + "!"); // Saída: "Olá, João!"
console.log("Sua idade é " + idade + " anos."); // Saída: "Sua idade é 25 anos."
console.log("Bem-vindo ao nosso site!"); // Saída: "Bem-vindo ao nosso site!"
```

Neste exemplo, o fluxo de controle é bem direto:

- Duas variáveis são declaradas: **nome** e **idade**.
- Três mensagens são impressas no console, cada uma em sequência:
1. Uma mensagem de saudação usando o nome.
2. Uma mensagem informando a idade.
3. Uma mensagem de boas-vindas.

As instruções são executadas em ordem, sem desvios ou loops. Este é um exemplo básico de como o fluxo de controle por sequência funciona em JavaScript.

--------

> #### Exemplo 2: If-Else

```function checkAge(age) {
  if (age >= 18) { // Se a idade for 18 ou maior, a condição é verdadeira
    console.log("Você é maior de idade."); // Instruções a serem executadas se a condição for verdadeira
  } else { // Se a condição for falsa
    console.log("Você é menor de idade."); // Instruções para o caso em que a condição é falsa
  }
}

checkAge(20); // Saída: "Você é maior de idade."
```
O código demonstra como as condições "if-else" podem ser usadas para controlar o fluxo de um programa em JavaScript, permitindo diferentes caminhos de execução com base no valor de uma variável.

----------

> #### Exemplo 3: For

```const numbers = [1, 2, 3, 4, 5]; // Uma lista de números
let sum = 0;

for (let i = 0; i < numbers.length; i++) { // Loop através da lista
  sum += numbers[i]; // Adiciona o valor do elemento atual à variável 'sum'
}

console.log("A soma é:", sum); // Saída: "A soma é: 15"
```
Vamos detalhar o que está acontecendo em cada parte do código:

- **Definição de Lista:** A primeira linha cria uma lista chamada *__numbers__*, que contém cinco números (1, 2, 3, 4, 5).

- **Inicialização da Variável:** A variável *__sum__* é definida com o valor 0 para armazenar o resultado da soma.

- **Estrutura do Loop "for":** O loop "for" tem três partes principais:

  - **Inicialização:** A variável *__i__* é inicializada com 0, representando o índice do elemento da lista.

  - **Condição:** O loop continua enquanto *__i__* for menor que o comprimento da lista *__(numbers.length)__*.

  - **Incremento:** A cada iteração, *__i__* é incrementada em *__1 (i++)__*, permitindo que o loop avance para o próximo elemento da lista.

- **Operações dentro do Loop:** Dentro do loop, a variável *__sum__* é atualizada para incluir o valor do elemento atual da lista. A operação *__sum += numbers[i]__* é equivalente a *__sum = sum + numbers[i]__*.

- **Exibição do Resultado:** Após o loop terminar (quando *__i__* não é mais menor que o comprimento da lista), a soma de todos os elementos é exibida no console.

Em resumo, este código usa um loop **"for"** para iterar sobre uma lista de números, somando cada um à variável *__sum__*. Ao final, ele imprime a soma total no console.