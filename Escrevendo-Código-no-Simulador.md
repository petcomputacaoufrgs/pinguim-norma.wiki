# Sintaxe da Linguagem
A linguagem para programar no simulador da máquina norma é bem simples. Ela tem apenas dois tipos de instrução e permite a declaração de dois tipos diferentes de funções.

## Instruções

Uma instrução pode ser do tipo que efetua uma operação ou do tipo que realiza um teste que modificará o fluxo de execução do programa com base no resultado obtido. A estrutura base de uma instrução é:

```
[rótulo]: [ação e seus argumentos][endereço da(s) próxima(s) instrução(ões)]
```

* Os rótulos são como se fossem os endereços das instruções. Rótulos válidos podem ter caracteres alfanuméricos e "_", mas deve sempre iniciar com uma letra.
* As ações são operações ou testes que vão manipular os valores dos registradores passados por parâmetro.
* Os endereços das próximas instruções são formados pela palavra-chave `goto` mais o rótulo da instrução para a qual se quer ir.

Para efetuar uma operação, seja ela _built-in_ da norma (_inc_ ou _dec_) ou uma macro, utiliza-se a palavra reservada `do`, conforme os exemplos abaixo.

```
1: do inc X goto 0
```

```
1: do soma_destrutiva(X,A) goto 0
```

E para efetuar um teste, também seja ele built-in (_zero_) ou macro, utiliza-se a estrutura reservada `if [] then [] else []`. 

```
1: if zero X then goto 2 else goto 3
```

```
1: if divisibilidade_por_2(X,A) then goto 2 else goto 3
```

## Funções

### Main

A função responsável por executar o código principal é a função `main`. Um código sem essa função resultará em erro, assim como um código com mais de uma `main` também.

```
main {
  1: if zero X then goto 0 else goto 2
  2: do dec X goto 3
  3: do inc Y goto 4
  4: do inc Y goto 1
}
```

### Macros

O outro tipo de função que pode ser declarada se chama macro e serve como um atalho para um trecho de código. Elas são muito úteis, pois, como a linguagem é muito simples, dependendo da complexidade dos problemas que se quer resolver, o código pode acabar bem grande. As macros podem ser de dois tipos: _operation_ ou _test_.

###### O simulador não suporta sobrecarga (overload) de macros, ou seja, macros que tenham mesmo nome, mas que diferem no número de parâmetros.

#### Operation

O objetivo das macros do tipo _operation_ é manipular os valores recebidos de forma a obter um resultado que será armazenado em algum dos registradores passados. Se os valores dos registradores passados por parâmetro vão ser preservados ou não após a execução da macro fica a critério de quem está escrevendo o código.
Abaixo dois exemplos de duas macros de operação que efetuam a soma dos valores de dois registradores passados por parâmetro e armazenam o resultado no primeiro. Observe que na macro `soma_destrutiva` o valor do registrador B é perdido ao longo da execução, enquanto na macro `soma_nao_destrutiva` é utilizado um registrador auxiliar C para o valor de B não ser destruído.

```
// A:=A+B
operation soma_destrutiva(A,B){
  1: if zero B then goto 0 else goto 2
  2: do dec B goto 3
  3: do inc A goto 1
}
```

```
// A:=A+B
operation soma_nao_destrutiva(A,B,C){
  1: if zero B then goto 5 else goto 2
  2: do dec B goto 3
  3: do inc A goto 4
  4: do inc C goto 1
  5: if zero C then goto 0 else goto 6
  6: do dec C goto 7
  7: do inc B goto 5
}
```

#### Test

Já o objetivo das macros do tipo _test_ é manipular os registradores passados como argumentos a fim de testar seus valores e, assim, ramificar a execução do código sob certas condições. Diferentemente das macros _operation_ em que é opcional preservar ou destruir alguns dos valores passados por parâmetro, nas macros de teste é uma boa prática de programação muito importante preservar todos os valores dos registradores.

O exemplo abaixo mostra uma macro que teste se o valor do registrador recebido não é zero. Nesse caso não precisamos nos preocupar em perder o valor de A por que não o incrementamos nem decrementamos.

```
test not_zero(A) {
1: if zero A then goto false else goto true
}
```

Aqui um exemplo maior que mostra as ações necessárias para que os valores dos registradores envolvidos nos testes sejam preservados. Primeiro A é atribuído a C e depois são feitas decrementações em C intercaladas com testes _zero_ para o caso de ele ser ímpar. Observe que A é incrementado sempre que C é decrementado, de modo a obter de volta o valor inicial de A no final da execução.

```
// A:=0 (limpa variável)
operation zerar(A){
 1: if zero A then goto 0 else goto 2
 2: do dec A goto 1
}

// A:=A+B
operation soma_destrutiva(A,B){
  1: if zero B then goto 0 else goto 2
  2: do dec B goto 3
  3: do inc A goto 1
}

// A:=B
operation atribuicao_destrutiva(A,B){
  1: do zerar(A) goto 2
  2: do soma_destrutiva(A,B) goto 0
}

// A divisivel_por_2 usando C
test divisibilidade_por_2(A,C){
  1: do atribuicao_destrutiva(C,A) goto 2
  2: if zero C then goto true else goto 3
  3: do dec C goto 4
  4: do inc A goto 5
  5: if zero C then goto false else goto 6
  6: do inc A goto 7
  7: do dec C goto 2
}

```

Observe que o final do teste e o fluxo que ele deve seguir são indicados pelos rótulos reservados `true` e `false`. Aqui essas palavras são tratadas como "endereços" das próximas instruções para as quais o código pode seguir quando terminar de executar a macro. Por exemplo, vamos dizer que a macro `divisibilidade_por_2` foi chamada pela seguinte instrução `cool_label: if divisibilidade_por_2(X,A) then goto foo else goto bar`, então, se a execução de `divisibilidade_por_2` terminar no trecho de código `goto true`, a execução do programa segue para o rótulo `foo`; se terminar no trecho de código `goto false` o programa segue para o rótulo `bar`.

## Palavras Reservadas
A linguagem interpretada pelo simulador tem um total de 10 palavras reservadas. São elas: `do`, `if`, `then`, `else`, `goto`, `true`, `false`, `operation`, `teste` e `main`.
