# PYTHON 
## 24/04/23
## Este é o código em python para exibir uma mensagem na tela:

`print("Olá Mundo")`

Nenhum sistema operacional Windows ou interpretador Python deve ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

## `python --version `

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

## `cmd`

Para entrar no prompt do python digite python:

## `python`

Para sair do prompt do python digite:

## `exit()`

Identação no python(TAB) significa um bloco de código, em outras linguagens de programação usa-se {} em python usa-se a identação(TAB)

## somador.py

criamos um somador que basicamente soma os N° que colocamos no vscode e também no cmd com este códigigo:

1. `num1=input("digite um numero:")`
1. `num2=input("digite outro numero:")`
1. `x=float(num1)`
1. `y=float(num2)`
1. `resultado=x+y`
1. `print(resultado)`

## 25/04/23
## multiplicamultiplicadordor.py

criamos um multiplicador que praticamente multiplica os N° que colocamos no vscode e também no cmd com este códigigo:

1. `print("Bem vindo ao multiplicador")`
1. `num1=int(input("digite um numero inteiro: "))`
1. `num2=int(input("digite outro numero inteiro: "))`
1. `result=num1*num2`
1. `print("O resultado da multiplicação é:",result)`

## olauser.py

criamos um codigo no qual pergunta a nossa idade e depois de darmos nossa idade ele diz se somos maior ou menor de idade:

1. `print("qual e a sua idade?")`
1. `idade=input()`
1. `x=int(idade)`
1. `if x>=18:`
1.        `print("voce e maior de idade")`
1. `if x<18:`
1.     `print("voce e menor de idade")`

## RANPY

criamos um jogo de conversa no qual fizemos todos os códigos pelo vscode
 ## 27/04/23
3 - Jogo RENPY Questões:

3.1 - O que é RENPY?

R:Um software parta jogar e programar jogos da novela visual

3.2 - Como feito para instalar e criar um novo jogo no RENPY?

R: : Acessamos o site oficial do renpy, realizamos o download, em seguida, descompactamos a pasta zip do jogo, e instalamos, , descompactada e mandamos a pasta game para uma pasta vazia em seguida, entramos na pasta renpy.exe e pelas configurações iniciais, clicamos em criar novo projeto e seguimos os passos que é pedido um dos passos é selecionar uma pasta (no caso a que criamos e jogamos a pasta game dentro), abrimos a pasta criada no vs code estúdio, lá é possível fazer as mudanças e os acréscimos no game.

3.3 - Qual o comando para criar um novo personagem?

R: usamos o comando "show" e o nome que esta intitulada sua imagem png salva. E para atribuir o nome usamos o comando "define" para definir uma nova caixa de fala e atribuimos uma letra "e" para identificar o personagem e depois atribuimos "Character("Nome")" para atribuir um nome ao personagem

3.4 - Como exibir a fala do personagem?

R: usamos a caracteristicas unica que atribuimos ao comando "define" no caso o "e" abrimos aspas e escrevemos a fala em seguida fechamos aspas

## 28/04/2023

4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:
R:
Para criar um menu de decisão no ranpy, é preciso inserirmos o seguinte código após uma pergunta de um dos personagens:
1. `menu:`

1.     `"Não, sou casada!":`
1.         `jump choco1`

1.     `"sim, sasuke":`
1.         `jump choco2`

1. `label choco1:`

1.     `s "Tudo bem eu entendo... bom ja que nao quer eu não posso fazer nada, mais você não sabe oque perdeu"`

1.     `jump ssk`

1. `label choco2:`

1.     `s "Pode entrar então sinta-se em casa, pode fazer oq quiser!"`

1.     `s "Comigo também!..."`

1.     `jump ssk`

1. `label ssk:`

1.     `"fim ;)"`

## 5 - Exercícios Python

5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].

R:   https://github.com/profedney/cadpython/blob/main/5bemvindo.py

`nome=input("Qual seu nome?")`

`print("Seja bem vindo",nome)`

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius. 

R:   https://github.com/profedney/cadpython/blob/main/6f2c.py

C = 5 * ((F-32) / 9).

`f=input("Qual a temperatura em graus Fahrenheit? ")`

`x=float(f)`

`print(x)`

`c = 5 * ((x-32) / 9)`

`print(c)`



5.3 - Faça um programa que peça para o usuario digitar uma letra e verifique se a letra é vogal ou consoante

R:  https://github.com/profedney/cadpython/blob/main/7seravogal.py

## 6 - Listas em Python

Para criar uma lista em python declare vários itens usando colchetes como no exemplo:

`vogais=["a","e","i","o","u"]`