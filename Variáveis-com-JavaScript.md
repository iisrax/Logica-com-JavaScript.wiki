Em JS, variáveis são nomes dados a espaços de memória que armazenam valores ou referências para valores. Elas são usadas para guardar e manipular dados durante a execução de um programa. Pense em variáveis como contêineres que podem conter diferentes tipos de dados, como números, strings, objetos, arrays, funções, entre outros.

Embora a essência das variáveis seja a mesma para todas as linguagens de programação, as implementações de variáveis e seus comportamentos podem variar entre as linguagens, devido a diferenças em paradigmas, gerenciamento de memória, tipagem, e escopos.

----------

Em JavaScript, variáveis podem armazenar diversos tipos de dados, cada um com suas próprias características. Aqui estão os principais tipos de variáveis (ou tipos de dados) em JavaScript:

> ## 1. Primitivos

Os tipos de dados primitivos são básicos e imutáveis, significando que seu valor não pode ser alterado após a criação. As variáveis podem ser reatribuídas, mas o valor em si não muda.

- **Number:** Para números, incluindo inteiros e decimais.
  - Exemplo: `let idade = 25;
let altura = 1.75;
`

- **String:** Cadeias de caracteres. As strings podem ser escritas entre aspas simples, duplas ou crase para strings interpoladas (template literals).
  - Exemplo: ``let nome = "Maria";
let saudacao = `Olá, ${nome}`;
``

- **Boolean:** Representa valores verdadeiros ou falsos (true ou false).
  - Exemplo:  `let estaChovendo = true;
let estaEnsolarado = false;
`

> ## 2. Objetos
Os objetos em JavaScript são estruturas de dados complexas que podem conter propriedades e métodos. Objetos são mutáveis, o que significa que seu conteúdo pode ser alterado.

- **Array:** Um tipo de objeto usado para armazenar listas de valores. Arrays podem conter elementos de diferentes tipos.

  - Exemplo: `let frutas = ["maçã", "banana", "laranja"];
`
- **Object:** Uma coleção de pares chave-valor. Objetos podem ser usados para criar estruturas mais complexas.

  - Exemplo: `let pessoa = {
  nome: "João",
  idade: 30,
  profissao: "Engenheiro"
};
`
- **Function:** Funções em JavaScript também são objetos. Elas podem ser atribuídas a variáveis e usadas como valores.
  - Exemplo: `let saudacao = function() {
  console.log("Olá, mundo!");
};
`

------------

> #### Arquivos práticos sobre o conteúdo podem ser acessados rapidamente aqui:

- ###### [Primitivos](https://github.com/iisrax/Logica-com-JavaScript/tree/main/Primitivos)

- ###### [Objetos](https://github.com/iisrax/Logica-com-JavaScript/tree/main/Objetos)