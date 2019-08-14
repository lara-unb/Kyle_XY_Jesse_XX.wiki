No repositório [rover](https://github.com/lara-unb/Kyle_XY_Jesse_XX/tree/master/src/rover) vários códigos que são passos na construção da odometria dos robôs.

## Bibliotecas 
Para enviar comandos para a controladora de servos, foi construida a biblioteca SSC-32 que apenas construiu comandos específicos para a placa através da biblioteca [serialcom](https://github.com/Gastd/serialcom).
Há também uma biblioteca para a sensoray526 de autoria de G. A. Borges. e F. B. Cavalcanti. 

## Controle 
O controle usado foi um PID e os parâmetros Kp, Kd e Ki foram obtidos através do _PID tuner_ no _MATLAB.



Para mais informações consulte o texto construído a partir destas experiências no robô:
[Artigo sobre odometria](https://github.com/lara-unb/Kyle_XY_Jesse_XX/blob/master/ref/ArtigoOdometriaK%26J.pdf)