## Inicio
   Antes de tudo deve-se ter instalado o Python em seu computador,caso você não tenha ele,você pode baixar e instalar por [aqui](https://dicasdepython.com.br/como-instalar-o-python-no-windows-10/) caso seu Sistema Operacional for Windows(Seguir todas as dicas e instalar o path) e caso seu Sistema Operacional for Linux,você pode instalar por [aqui](https://www.tecmint.com/install-python-in-ubuntu/)(site em inglês).

## Code Academy : Aprenda a programar
   Com o python instaldo podemos iniciar nossa jornada na programação. Caso você não tenha familiaridade com o basico de linguagem de programação,recomendo fazer um curso online de Python pelo [Code Academy](https://www.codecademy.com/catalog/language/python) que oferece uma boa base para programação,é gratuito e a interface de ensino é excelente.

![](https://tecnoblog.net/wp-content/uploads/2014/05/codecademy-python.png)

## Micropython
   Agora ja podemos partir para o Micropython.O ESP puro não permite que seja programado nesse tipo de linguagem então o que é feito é a instalação de um software que faz essa interpretação para o ESP e assim conseguimos usar o Micropython no ESP. Como estamos tratando de programação para inciantes então utilizaremos uma interface grafica chamado uPyCraft para facilitar a rodagem dos nossos programas no ESP.

![](https://www.embarcados.com.br/wp-content/uploads/2019/03/entrada-analogica-microPython-696x418.jpg)

## Instalação
   OBs:Caso seu Ubuntu seja um 17.x ou superior ele não roda da mesma maneira mostrada aqui. Ai teriamos que fazer uma adaptação. (esse obs vai sumir quando encontrar a forma ideal para rodar nessas versões)

   Para instalar o [uPyCraft para Windows](https://raw.githubusercontent.com/DFRobot/uPyCraft/master/uPyCraft.exe) basta executar o arquivo baixado que abrirá na interface grafica.
![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2018/10/7-uPyCraft-IDE-Windows-PC.png?w=1002&ssl=1)

   Caso seu Sistema Operacional seja Linux(16.04 ou anterior) você pode ver como se baixa e instala por [aqui](https://randomnerdtutorials.com/install-upycraft-ide-linux-ubuntu-instructions/)(lembre-se de instalar o pip)

## Gravando o Firmware do MicroPython na nodeMCU
  Para rodar a linguagem no esp você necessita instalar esse interpretador na placa. Então siga esses passos do link para [fazer o flash do ESP](https://www.embarcados.com.br/micropython-no-esp8266/)

   Após tudo ser feito o ESP já esta pronto para rodar os nossos programas do URA 2.0.Tenha um bom proveito.
## Refererências :
* Primeiros passos com MicroPython no ESP8266,[https://www.embarcados.com.br/micropython-no-esp8266/](https://www.embarcados.com.br/micropython-no-esp8266/)
* MicroPython – Getting Started with MQTT on ESP32/ESP8266, [https://randomnerdtutorials.com/micropython-mqtt-esp32-esp8266/](https://randomnerdtutorials.com/micropython-mqtt-esp32-esp8266/)