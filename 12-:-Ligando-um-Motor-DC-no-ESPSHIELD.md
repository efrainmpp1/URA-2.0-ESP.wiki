## Introdução
  Até agora programamos LEDs,sensores de iluminação,sensores de som.Essas funções são essenciais para criar bons projetos.Agora vamos animar mais as coisas,vamos fazer finalmente nosso robô se mover.Para isso utilizaremos motores do tipo DC(Motor de corrente continua).

![](https://ae01.alicdn.com/kf/HTB1frgUKVXXXXXeaXXXq6xXFXXXd/ESP8266-Wi-fi-carro-de-controle-remoto-sem-fio-inteligente-de-c-digo-fonte-livre-NodeMCU.jpg)

## Problemas de alimentação (Ponte H e ESPSHIELD)
Para fazer os motores DC funcionarem eles precisam de uma alimentação maior que 3.3 V que é a quantidade que o ESP normalmente oferece,então teremos que usar uma ponte H na qual ja tivemos que usar uma vez para rodar nosso [Sensor Ultrassom](https://github.com/efrainmpp1/URA-2.0-ESP/wiki/11-:-Sensor-Ultrassom-para-medir-distancias-com-ESP).Para facilitar a montagem do nosso sistema, utilizaremos um componente muito útil chamado ESPSHIELD que contem um suporte para se acoplar ao ESP e amplia a quantidade de conectores juntamente com um ponte H exclusiva para motores DC.

![](https://cdn.awsli.com.br/400x400/468/468162/produto/39954031/9539b8cd71.jpg) 

Conectaremos os fios de cada motor na parte do A+ e A- para um motor e o B+ e B- para o outro motor.E uma alimentação na parte do VH com o GND de polo negativo. No foto da montagem ficará melhor de observar esse processo.

## Montagem
![](https://uploads.filipeflop.com/2018/04/circuito-completo.png)

## Códigos
Para rodarmos os motores teremos que criar umas bibliotecas bases para conseguir rodar nosso programa padrão.É um processo parecido com o que fizemos com o Sensor Ultrassom,só com mais bibliotecas para instalar no ESP.(Lembrando que as bibliotecas tem que ser baixadas na ordem que forem apresentadas).Para baixar as bibliotecas basta baixar uma pasta geral [aqui](https://github.com/Natalnet/lib_ura_esp) e rodar os programas em ordem.motor.py, motorx.py,motorShield.py,mov.py

Depois de fazer esse processo basta rodar um programa simples como este

```python
from motorShield import MotorShield
frente()
```
 


