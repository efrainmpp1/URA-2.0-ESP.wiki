## Desafio 
Nesta atividade você irá conectar um sensor de luz digital e um led no ESP. Entretando na parte da programação se vai definir que o led só vai acender quando o sendor identificar 0 (preto).

## Materiais 
* 1 Sensor Digital de Luz
* 1 Led
* Cabos para fazer as conexões 

# Resolução

## Montagem
* A decidir ainda a imagem

## Código
```python
from machine import Pin
led= Pin(0,Pin.OUT) #Criamos nosso led e configuramos para a porta 0
sensor = Pin(13,Pin.IN) # Sensor de luz configurado na porta 13 como entrada

while True :
  if(sensor.value() == 1): 
    # se sensor identificar branco,desliga o led
    led.off()
  else:
    # Caso contrario,ligamos o led
    led.on()
```
  