#TICKET MACHINE
##PROF. CALEBE DE PAULA BIANCHINI
---
###1	Engenharia de Requisitos

As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

####1.1	Catálogo dos Atores

|Ator| Descrição|
|--------------- | ----------------------|
|Cliente | Usuário da máquina de vender bilhetes.|


####1.2	Diagrama dos Casos de Uso

<img src="https://s21.postimg.io/tdrehbix3/casos_Deuso.png" height="250" width="250">


####1.3	Especificação dos Casos de Uso

#####1.3.1	CSU01 – Inserir dinheiro

| Identificador 	| CSU01 	|
|--------------------	|-----------------------------------	|
| Nome 	| Inserir dinheiro 	|
| Atores 	| Cliente 	|
| Sumario 	| Uma quantia de dinheiro é,inserida na máquina. É importante ressaltar que essa,quantia sempre é representada por uma única nota de papel-moeda 	|
| Complexidade 	| Medio 	|
| Regras de Negocio 	| N/D 	|
| Pre-condicoes 	| N/D 	|
| Pos-condicoes 	| O valor inserido é adicionado ao saldo total disponível. 	|
| Pontos de Inclusao 	| N/D 	|
| Pontos de Extensao 	| N/D 	|

Fluxo Principal:

| Ações do Ator | Ações do Sistema |
|:--------------------------------------------:|:----------------------------------------:|
| 1. O Cliente insere uma nota de papel-moeda. |  |
|  | 2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes. |
|  | 3. O Sistema valida a nota de papel-moeda inserida. |
|  | 4. O Sistema adiciona o valor ao saldo disponivel. |
|  | 5. O Sistema informa que a nota de papel-moeda for aceita. |
|  | 6. O Sistema informa o saldo atual. Caso de Uso é encerrado. |

Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.

| Ações do Ator | Ações do Sistema |
|:------------------------------------------:|:--------------------------------------------------------------:|
|  | 1. O Sistema devolve a nota de papel-moeda. |
|  | 2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é invalida. |
| 3. O Cliente retira a nota de papel-moeda. |  |
|  | 4. Volta ao passo 6 do fluxo principal. |


#####1.3.2	CSU02 – Solicitar bilhete

| Identificador 	| CSU02 	|
|--------------------	|------------------------------------------------------------------	|
| Nome 	| Solicitar bilhete 	|
| Atores 	| Cliente 	|
| Sumario 	| Um unico bilhete de transporte é impresso. 	|
| Complexidade 	| Facil 	|
| Regras de Negocio 	| N/D 	|
| Pre-condicoes 	| N/D 	|
| Pos-condicoes 	| Um bilhete é impresso e seu valor é debitado do saldo disponivel. 	|
| Pontos de Inclusao 	| N/D 	|
| Pontos de Extensao 	| N/D 	|

Fluxo Principal:

| Ações do Ator | Ações do Sistema |
|:---------------------------------------------------------:|:--------------------------------------------------:|
| 1. O Cliente solicita impressão do bilhete de transporte. |  |
|  | 2. O Sistema verifica o saldo e emite o bilhete. |
|  | 3. O Sistema informa o saldo atual. Caso de Uso é encerrado. |

Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.

| Ações do Ator | Ações do Sistema |
|:-------------:|:------------------------------------------------:|
|  | 1. O Sistema informa que o saldo é insuficiente. |
|  | 2. Volta ao passo 3 do Fluxo Principal. |


#####1.3.2	CSU03 – Solicitar troco

| Identificador 	| CSU03 	|
|--------------------	|----------------------------------------------------------------------------------	|
| Nome 	| Solicitar troco 	|
| Atores 	| Cliente 	|
| Sumario 	| O troco é devolvido. Vale ressaltar que o troco tambem é em nota de papel-moeda. 	|
| Complexidade 	| Facil 	|
| Regras de Negocio 	| N/D 	|
| Pre-condicoes 	| N/D 	|
| Pos-condicoes 	| O valor em nota de papel-moeda é devolvido e o saldo disponivel é zerado. 	|
| Pontos de Inclusao 	| N/D 	|
| Pontos de Extensao 	| N/D 	|

Fluxo Principal

| Ações do Ator | Ações do Sistema |
|:---------------------------------------------------------------:|:-----------------------------------------------:|
| 1. O Cliente solicita a devolução do saldo restante como troco. |  |
|  | 2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda. |
|  | 3. O  Sistema zera o valor do saldo. |
|  | 4. O  Sistema informa o saldo atual. Caso de Uso é encerrado. |

###1.4	Protótipos

#####1.4.1	Tela principal

<img src="https://s9.postimg.org/6zmtvxibv/Tela_principal.png" height="250" width="300">


###2	Projeto Orientado a Objetos

####2.1	Diagrama de Classes Principal

<img src="https://s9.postimg.org/6t94su96z/Diagrama_Classe_P.png" height="300" width="500">


####2.2	Diagrama de Classes de interação

<img src="https://s9.postimg.org/8z3fnccnf/Diagrama_Intera_o.png" height="300" width="500">

 
####2.3	Diagrama de Seqüência – Inserir dinheiro

<img src="https://s9.postimg.org/cjzb6kh6z/Sequencia_Inserir_Dinheiro.png" height="300" width="500">


####2.4	Diagrama de Seqüência – Solicitar bilhete

<img src="https://s9.postimg.org/42zsvnci3/Sequencia_Solicitar_Bilhete.png" height="300" width="500">
 

####2.5	Diagrama de Seqüência – Solicitar troco

<img src="https://s9.postimg.org/449qp2ebv/Sequencia_Solicitar_Troco.png" height="300" width="500">


É importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.


###4	Referências

Pötter, H.; Schots, M. , 2011. InspectorX: Um Jogo para o Aprendizado em Inspeção de Software. Anais do FEES11 - Fórum de Educação em Engenharia de Software, São Paulo-SP, Brasil.
Jones, C., 2009. Software Engineering Best Practices, McGraw-Hill Inc., New York, USA.
Shull, F., 1998. Developing Techniques for Using Software Documents: A Series of Empirical Studies, Ph.D. Thesis, University of Maryland, College Park.




