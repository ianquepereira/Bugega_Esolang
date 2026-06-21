# Bugega_Esolang
Paradigmas de Programação - Projeto 2

## Objetivo ##
O programa tem como objetivo funcionar como um dicionário interativo de expressões e palavras típicas do vocabulário popular cearense. O usuário pode consultar o significado de 20 verbetes regionais por meio de um menu numérico exibido na tela.
Além de apresentar os significados, o sistema permite que o usuário realize quantas consultas desejar durante a execução, encerrando o programa apenas quando escolher explicitamente a opção de saída.

## Funcionamento geral ##
Ao iniciar a execução, o programa declara uma variável inteira chamada opcao, responsável por armazenar a escolha do usuário.
Em seguida, é iniciado um laço de repetição utilizando a estrutura arrudeia, que mantém o programa em funcionamento enquanto o usuário não escolher a opção de saída.
Dentro desse laço, o sistema exibe um menu contendo os 20 verbetes disponíveis para consulta, além da opção 0 - Sair.
Após a exibição do menu, o usuário informa o número correspondente à palavra desejada por meio da função escuta, que realiza a leitura da entrada do teclado.
A escolha realizada é então analisada por meio da estrutura de seleção escolhe_ai, equivalente ao comando switch da linguagem C.

## Consulta dos Verbetes ##
Cada opção do menu possui um caso específico dentro da estrutura escolhe_ai.
Quando o usuário seleciona uma das opções entre 1 e 20, o programa exibe o significado correspondente utilizando a função berra, responsável pela saída de dados na tela.

Por exemplo:
•	Opção 1: Espinhela
•	Opção 2: Rumação
•	...
•	Opção 20: Vixe
Após exibir o significado escolhido, o programa retorna automaticamente ao menu principal, permitindo novas consultas.

##  Tratamento de opções inválidas ##
Caso o usuário digite um valor que não corresponda a nenhuma das opções disponíveis, o programa executa o bloco se_num_tiver, equivalente ao caso padrão (default) de um switch.
Nesse caso, é exibida uma mensagem informando que a opção é inválida e o sistema retorna ao menu principal sem encerrar a execução, mas retornado para o dicionário.
Essa funcionalidade evita que o programa seja finalizado por erros de digitação ou entradas incorretas.

## Encerramento do Programa ##
Foi adicionada a opção 0 - Sair ao menu.
Quando o usuário escolhe essa opção, o programa exibe uma mensagem e altera a condição do laço de repetição, fazendo com que a execução seja encerrada.
Dessa forma, o próprio usuário decide quando finalizar a utilização do dicionário.

## Estruturas da Linguagem Budega utilizadas

### Variáveis:
*inteirinho*: Utilizada para armazenar a opção escolhida pelo usuário.

### Entrada e saída
*berra*: Exibe mensagens e significados na tela.
*escuta*: Recebe a opção digitada pelo usuário.

### Estrutura de repetição
*arrudeia*: Mantém o programa executando continuamente até que o usuário escolha sair.

### Estrutura de seleção
*escolhe_ai*: Analisa a opção informada pelo usuário.
*causo*: Representa cada alternativa disponível.
*se_num_tiver*: Trata opções inválidas.

### Controle de Fluxo
*desmantela*: Interrompe a execução de cada caso dentro da estrutura de seleção.
*devolve*: Finaliza a função principal retornando o valor 0.

### Resultado 
Ao executar o programa, o usuário visualiza um menu contendo palavras típicas do cearensês, escolhe uma delas digitando o número correspondente e recebe seu significado imediatamente.
Após cada consulta, o sistema permanece ativo para novas pesquisas, tornando a aplicação mais interativa. O encerramento ocorre apenas quando o usuário seleciona a opção de saída.

# Como executar

O interpretador da Budega funciona como um tradutor: ele lê um arquivo-fonte escrito em Budega, analisa o código, gera um arquivo em C equivalente e, em seguida, esse arquivo C pode ser compilado normalmente com `gcc`.

## Requisitos

Para usar o interpretador, é necessário ter instalado:

- Python 3;
- Um compilador C, como `gcc`, para compilar e executar o código gerado;
- Um arquivo-fonte Budega, normalmente salvo com a extensão `.bdg`.

## Executando a tradução

Com o arquivo `interpreter.py` e o programa **Dicionário Cearencês** no mesmo diretório, execute:

```bash
python interpreter.py dicionario.bdg
```

O interpretador irá analisar o arquivo, traduzir o código para C e gerar um arquivo de saída com extensão `.c`.

## Escolhendo o arquivo de saída

Também é possível informar manualmente o nome do arquivo C que será gerado:

```bash
python interpreter.py dicionario.bdg saida.c
```

## Compilando o código gerado

Depois que o arquivo `.c` for criado, compile-o com `gcc`:

```bash
gcc dicionario.c -o programa
```

## Executando o programa

### Linux / macOS

```bash
./programa
```

### Windows

```bash
programa.exe
```

## Exemplo completo

```bash
python interpreter.py dicionario.bdg
gcc dicionario.c -o programa
./programa
```

Ao executar o programa, será exibido um menu contendo palavras típicas do cearensês. O usuário poderá selecionar um verbete para consultar seu significado, realizar novas consultas e encerrar a aplicação quando desejar.
