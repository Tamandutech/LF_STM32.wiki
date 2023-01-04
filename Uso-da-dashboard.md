# Introdução

A dashboard foi desenvolvida com o intuito de permitir que o usuário alterasse e visualizasse parâmetros do robô de maneira simples e rápida, 
através de um site hospedado no firebase sendo utilizado em sua programação principalmente Javascript e o framework VUE.js, também usamos o Quasar framework, typescript e HTML.
A comunicação com o robô é feita pelo navegador usando a Web Bluetooth API do google que se baseia no protocolo BLE GATT (perfil de atributo genérico), permitindo que o robô envie e receba dados ou comandos da dashboard.

# Recursos da Dashboard
* Ler e alterar parâmetros do robô
* Editar ou criar o mapeamento da pista 
* Informar a tensão da bateria

No futuro pretendemos adicionar mais recursos como controlar algumas funções do robô ou gerar gráficos com os dados obtidos pelos sensores do robô.
# Como usar a dashboard
Ela pode ser acessada nesse link:

## Página Inicial
A página inicial é essa mostrada na figura abaixo:

![dash_initialpage](https://user-images.githubusercontent.com/47544738/210460717-e4995cd6-330f-4106-ba97-3f3fe0b9198a.jpg)

Nela aparecem no canto superior três ícones sendo o mais a esquerda o botão para se conectar à algum dispositivo bluetooth, no caso o robô, o do meio para verificar a tensão da bateria e o último serve para fazer login na dashboard, pois apenas usuários que logarem com uma conta do github que faça parte da organização Tamandutech poderão acessar as funcionalidades do site. Dessa forma, após o login o usuário poderá interagir com as outras páginas do site que podem ser acessadas pelo menu lateral, que é exibido ou ocultado quando os três traços no canto superior esquerdo do site é clicado, nesse menu existem dois itens principais o início que leva para a página inicial e robô ao clicar em robô aparecerá dois subitens que são parâmetros e mapeamento.
## Parâmetros
O robô possue vários parâmetros que podem ser facilmente criados no código principal de acordo com a necessidade e através deles que os ajustes para tornar o robô o mais competitivo possível durante a competição são feitos, existem vários tipos de parâmetros que são separados em classes baseadas nas classes do código principal sendo atualmente 4 classes de parâmetros que são: slatmarks (parâmetros de mapeamento), PIDVEL (parâmetros do PID da velocidade linear), PIDRot (parâmetros do PID da velocidade rotacional) e speed (parâmetros de velocidade do robô).
A função de cada um dos parâmetros será descrita abaixo separando-os por classe:
### SlatMarks

**ThresholdtoCurve** - Valor em mm de diferença de comprimento entre as duas rodas ao passar em um trecho da pista para que ele seja considerado uma curva,logo se essa diferença for maior que o valor desse parâmetro então o trecho é uma curva, caso o contrário ele é uma reta já que idealmente em uma reta as duas rodas percorreriam a mesma distância.

**MarkstoStop** - Marcações direita que o robô precisa ler para parar o normal é que sejam duas mas como o robô pode ler marcações incorretamente pode ser interessante colocar mais.

**PulsesBeforeCurve** - O quanto antes de uma curva o robô começará a desacelarar a unidade de medida desse parâmetro são os pulsos do encoder que a conversão para mm depende do tamanho da roda e de algumas carcterísticas dos encoders e motores. (isso só vale se o robô estiver numa reta antes de entrar na curva)

**PulsesAfterCurve** - O quanto depois de terminar uma curva o robô começará a desacelarar a unidade de medida desse parâmetro são os pulsos do encoder que a conversão para mm depende do tamanho da roda e de algumas carcterísticas dos encoders e motores. (isso só vale se o robô entrar numa reta depois de terminar a curva)

**thresholdLongLine** - Caso o trecho da pista seja uma reta qual tamanho ela deve ter para ser considerada uma reta longa. (unidade de medida pulsos do encoder)

**thresholdMediumLine** - Caso o trecho da pista seja uma reta qual tamanho ela deve ter para ser considerada uma reta média, caso o tamanho do trecho seja menor que esse valor então ele será considerado uma reta curta. (unidade de medida pulsos do encoder) 

**thresholdLongCurve** - Caso o trecho da pista seja uma curva qual o comprimento ela deve ter para ser considerada uma curva longa. (unidade de medida pulsos do encoder) 

**thresholdMediumCurve** - Caso o trecho da pista seja uma curva qual tamanho ela deve ter para ser considerada uma curva média, caso o comprimento do trecho seja menor que esse valor então ele será considerado uma curva curta. (unidade de medida pulsos do encoder)

### PIDVel

**Kp,KI,KD** - São as constantes do controlador PID e devem ser ajustadas de modo que o robô percorra a pista o mais rápido possível, no caso do PIDVel esses parâmetros estão relacionados com a velocidade linear do robô.

### PIDRot

**Kp,KI,KD** - São as constantes do controlador PID e devem ser ajustadas de modo que o robô percorra a pista o mais rápido possível, no caso do PIDRot esses parâmetros estão relacionados com a velocidade rotacional do robô.

**Krot** - Esse parâmetro serve para dizer ao controlador PID qual velocidade rotacional o robô deve de ter com base no quão fora da linha o robô está, sendo assim dependendo desse valor o robô vai girar mais rápidamente ou lentamente para corrigir um erro.

### Speed

**MPR** - Quantidade de "pulsos" que o encoder precisa enviar ao microcontrolador para ele considerar que a roda deu uma volta.

**Max** - Duty cycle máximo que o microcontrolador será permitido de colocar no PWM dos motores em porcentagem.

**Min** - Duty cycle mínimo que o microcontrolador será permitido de colocar no PWM dos motores em porcentagem (aceita valores negativos).

**Base** - Duty cycle base para ser adicionado ao valor calculado no pid com o intuito de aumentar a velocidade linear, entretanto atualmente isso não é muito necessário, pois a velocidade linear é controlada pelo PID linear.

**Long_line** - Velocidade que o robô utilizará nos trechos da pista identificados como reta longa, a unidade de medida desse parâmetro é rpm, sendo a soma das velocidades de cada roda em rpm.

**Medium_line** - Velocidade que o robô utilizará nos trechos da pista identificados como reta média, a unidade de medida desse parâmetro é rpm, sendo a soma das velocidades de cada roda em rpm.

**Short_line** - Velocidade que o robô utilizará nos trechos da pista identificados como reta curta, a unidade de medida desse parâmetro é rpm, sendo a soma das velocidades de cada roda em rpm.

**Long_Curve** - Velocidade que o robô utilizará nos trechos da pista identificados como curva longa, a unidade de medida desse parâmetro é rpm, sendo a soma das velocidades de cada roda em rpm.

**Medium_Curve** - Velocidade que o robô utilizará nos trechos da pista identificados como curva média, a unidade de medida desse parâmetro é rpm, sendo a soma das velocidades de cada roda em rpm.

**Short_Curve** - Velocidade que o robô utilizará nos trechos da pista identificados como curva curta, a unidade de medida desse parâmetro é rpm, sendo a soma das velocidades de cada roda em rpm.