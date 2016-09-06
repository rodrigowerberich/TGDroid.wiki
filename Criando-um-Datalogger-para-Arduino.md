O Datalogger será utilizado para armazenar as leituras dos sensores em um cartão de memória, no formato de arquivo .txt. O módulo utilizado para a leitura do cartão SD pode ser visualizado na imagem abaixo. ![Módulo cartão SD]
(https://github.com/rodrigowerberich/TGDroid/blob/master/Circuitos/ModuloSD/ModuloSD.jpg)

Esse módulo pode ser alimentado com o pino 3.3V ou o pino 5V do arduíno e ele aceita cartões formatados em FAT16 ou FAT32. A comunicação é feita via interface SPI por meio dos pinos MOSI, SCK, MISO e CS, como exibido na imagem.

O Arduino nomeia os pinos de entrada e saída sendo MOSI (Master Out Slave In) e MISO (Master In Slave Out) respectivamente. O Duemilanove e outros Arduinos baseados no chip Atmega168/328 usam o SPI nos pinos: 10 (SS), 11 (MOSI), 12 (MISO) e 13 (SCK). Atenção especial ao Arduino Mega: nele os pinos são em outras portas, isso pode salvar um bom tempo seu: 50 (MISO), 51 (MOSI), 52 (SCK) e 53 (SS). Lembrando sempre que o pino SS precisa ser configurado no setup() como OUTPUT, do contrário a interface SPI irá por o microprocessador em escravo (slave), ficando então inoperável. 

Para os pinos de sinal, será necessário um divisor de tensão, já que o módulo trabalha com níveis de sinal de 3.3V. Assim, não podemos ligá-lo diretamente ao Arduino, que trabalha com 5V de sinal. Por isso, utilizou-se um divisor de tensão apenas nos pinos SCK, MOSI e CS. O pino MISO pode ser ligado diretamente. Para tanto, foi construída uma placa conforme o esquemático abaixo. ![Esquemático]
(https://github.com/rodrigowerberich/TGDroid/blob/master/Circuitos/ModuloSD/PlacaSD_Esquem%C3%A1tico.jpg)

Para programar o módulo, pode-se utilizar a biblioteca SD.h, que é a padrão do Arduino. Nela encontra-se disponível um código exemplo de Datalogger.

