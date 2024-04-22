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

> #### Exemplo Sequencial

```// Declaração de variáveis
const nome = "João";
const idade = 25;

// Imprimir mensagens no console
console.log("Olá, " + nome + "!"); // Saída: "Olá, João!"
console.log("Sua idade é " + idade + " anos."); // Saída: "Sua idade é 25 anos."
console.log("Bem-vindo ao nosso site!"); // Saída: "Bem-vindo ao nosso site!"
```