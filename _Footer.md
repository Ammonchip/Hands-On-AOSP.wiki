
**-  Encontrar o Enum que define cada uma dessas variaçõe.**

Acessamos o Android Code Search (cs.android.com) e pesquisamos pelo caminho: 
file:packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java. 
Dentro do arquivo encontramos o enum Stage, que define os estados da tela.

![alt](url)

**- Encontrar a função que faz a troca de cada variação.**

A função update Stage(Stage stage) foi identificada como o ponto central que altera a interface de acordo com cada variação do enum.

![alt](url)

A máquina de estados foi representada através de um diagrama de estados, ilustrando as transições entre as etapas definidas pelo enum Stage.![alt](url)

![alt](url)

1 - Josinel Da Silva Galucio e Roger Mateus França da Silva - identificação do Enum que define cada uma das variações

2 - Josinel Da Silva Galucio e Roger Mateus França da Silva - identificação da função que faz a troca de cada variação

3 - Roger Mateus França da Silva - diagrama de estados 

4 - Roger Mateus França da Silva e Josinel Da Silva Galucio - elaboração do relatório da task 3.0


