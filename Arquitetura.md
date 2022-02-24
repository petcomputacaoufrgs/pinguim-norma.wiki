# Visão Geral

O simulador é um site estático formado por dois componentes principais: a interface e o um módulo WASM (Web Assembly).

<img src="https://user-images.githubusercontent.com/47648726/155599589-c57b9d69-2133-4f9e-a785-7d0a8a0699e9.png" width="581" height="391">

# Interface

A interface é onde fica a implementação das páginas do simulador, `index.html` e `execution.html`, que foram feitas, principalmente, com HTML e CSS. Na página `index.html`, que é onde fica o editor de texto para o código, utilizamos também as ferramentas de uma outra biblioteca do projeto, a _pinguim-editor_, que é feita em JavaScript e implementa um editor de texto básico (clique aqui para saber mais). Observe que na interface não há implementada nenhuma lógica de compilação ou de execução da linguagem.  

Em resumo, a interface é responsável por:

- renderizar qualquer elemento da página;
- ajudar o usuário a editar o código;
- enviar comandos do usuário para o módulo WASM;
- mostrar para o usuário os resultados do WASM.

# Módulo WASM

É a parte responsável por compilar o código em norma e executá-lo. Dentro desse módulo tem duas *crates* do Rust: norma-wasm e norma.

A crate principal é a norma-wasm que implementa efetivamente, com Web Assembly, a aplicação. Pode-se pensar nela como a parte responsável pela comunicação da interface com o compilador e com o interpretador da norma.

A crate norma é onde ficam as implementações do compilador e do interpretador para a linguagem da norma. Do modo como o projeto foi pensado, essa crate pode ser usada como uma biblioteca tanto para WASM (que é o caso que visto aqui), quanto para uma uma aplicação de linha de comando (CLI) ou para uma aplicação nativa com GUI.

A crate norma tem como dependência uma outra biblioteca do projeto chamada “pinguim-language” que fornece algumas ferramentas comuns aos compiladores e interpretadores dos simuladores do projeto Pinguim.

Em resumo, o módulo WASM é responsável por:
- fazer a checagem de erros durante as etapas da compilação;
- compilar o código fonte;
- executar o programa, seja passo a passo, sejam todos passos possíveis.

## Compilador

A implementação do compilador foi decomposta em três partes: o lexer, o parser e o expansor.

O lexer é responsável por decompor a string do código fonte em partes atômicas chamadas tokens, bem como identificar o tipo de cada uma delas. Além disso, o lexer identifica se o conteúdo dos tokens está bem escrito, com apenas caracteres válidos da linguagem.

O parser recebe essa sequência de tokens e faz uma análise sintática sobre ela com a finalidade de convertê-la em uma estrutura mais adequada. A estrutura de dados utilizada geralmente é  chamada de árvore sintática abstrata (em, inglês AST) e seu objetivo é representar a sintaxe do código, sem se preocupar com a semântica.

O expansor é responsável por converter a AST para uma estrutura mais adequada para a etapa de interpretação. Como o próprio nome sugere, o expansor da norma expande todas as chamadas de macros que estejam dentro do programa principal ou dentro de outras macros, com o objetivo de gerar uma representação intermediária completa do código para a próxima etapa.

Todas as etapas do compilador adicionam erros a um diagnóstico toda vez que encontram inconsistências no código. As mensagens de erro são exibidas para o usuário após o fim da compilação. 

## Interpretador

É a parte responsável por efetivamente executar o código. O interpretador recebe a estrutura gerada pelo compilador e executa o programa inteiro de uma vez ou passo a passo.


<img src="https://user-images.githubusercontent.com/47648726/155599606-1b7fa140-f89a-4692-870e-113d4ec4413e.png" width="421" height="481">


