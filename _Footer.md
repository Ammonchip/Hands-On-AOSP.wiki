
**-  Encontrar o Enum que define cada uma dessas variaçõe.**

Acessamos o Android Code Search (cs.android.com) e pesquisamos pelo caminho: 
file:pack

ages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java. 
Dentro do arquivo encontramos o enum Stage, que define os estados da tela.

![IMG-20251105-WA0034](https://github.com/user-attachments/assets/8a98d3f4-081f-4418-b221-03730c47baa5)


**- Encontrar a função que faz a troca de cada variação.**

A função update Stage(Stage stage) foi identificada como o ponto central que altera a interface de acordo com cada variação do enum.

![IMG-20251105-WA0049](https://github.com/user-attachments/assets/4a1fbfa7-e5bd-4475-a83f-34f67f906ce0)

A máquina de estados foi representada através de um diagrama de estados, ilustrando as transições entre as etapas definidas pelo enum Stage.![alt](url)

![IMG-20251105-WA0050](https://github.com/user-attachments/assets/6415334d-879e-4c5b-9878-5d2a818541ef)

1 - Josinel Da Silva Galucio e Roger Mateus França da Silva - identificação do Enum que define cada uma das variações

2 - Josinel Da Silva Galucio e Roger Mateus França da Silva - identificação da função que faz a troca de cada variação

3 - Roger Mateus França da Silva - diagrama de estados 

4 - Roger Mateus França da Silva e Josinel Da Silva Galucio - elaboração do relatório da task 3.0


