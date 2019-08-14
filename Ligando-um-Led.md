   Como primeiro passo na jornada de um programador de microcontroladores temos que fazer um led acender.Seria a sensação como a do tão aclamado "HELLO WORLD".Antes de falar da montagem do sistema é bom apresentar o mapa da GPIO da placa do ESP já que na programação indicamos as conecções DX com base no numero da GPIO.Você verá essa mudança na hora da programação.

![](https://www.electronicwings.com/public/images/user_images/images/NodeMCU/NodeMCU%20Basics%20using%20Arduino%20IDE/NodeMCU%20GPIO/NodeMCU%20GPIOs.png)

## Montagem
![](https://cdn-images-1.medium.com/max/800/0*n0Jc0yrz2JSTlCrS)

   Obs:É recomendado o uso de um resistor para precaver uma possivel queima do led.

## Códigos
```python
from machine import Pin
led = Pin(0, Pin.OUT) #Definindo o pino 0 como saida 
led.on() # Coloco o pino do led como modo HIGH ou seja eu ligo ele
```
   Se eu quero que ele fique piscando então vamos adicionar a biblioteca time para determinar um tempo para que fique ligado e um tempo para que fique desligado.
```python
from machine import Pin # Da bliblioteca machine pegamos a classe dos Pin para setar o led
from time import sleep
led = Pin(0, Pin.OUT) # Definindo o pino 0 como saida 
led.value(0) # Aqui acendemos o led
while True:
  #Utilizo esse while para sempre ficar rodando o programa
  led.value(1) # Desligo o Pino
  time.sleep(1) # Fica por 1 segundo aceso
  led.value(0) # Desligo o led - modo 
  time.sleep(1) # Fica 1 segundo desligado
```
