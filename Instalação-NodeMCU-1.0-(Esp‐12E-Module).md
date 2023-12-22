# Importando ESP8266 && ESP12

### 1. Em seu Arduino IDE 2.0, vá para Arquivo > Preferências

![esp1](https://github.com/SalesMikael/Projetos-IOT-arduino/assets/109618804/d913b4a1-768f-43f5-b116-c708198acedc)

### 2. Copie e cole a seguinte linha no campo URLs adicionais do gerenciador de placas.(COLE EXATAMNTE DESSA MANEIRA)

http://arduino.esp8266.com/stable/package_esp8266com_index.json, https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

![ESP2](https://github.com/SalesMikael/Projetos-IOT-arduino/assets/109618804/2b2c750a-33df-456d-a258-b23c88880f0a)

### 3. Abra o Gerenciador de Quadros. Você pode ir em Ferramentas > Placas > Gerenciador de Placas… ou simplesmente clicar no ícone Gerenciador de Placas no canto esquerdo.

![esp3](https://github.com/SalesMikael/Projetos-IOT-arduino/assets/109618804/63abc7c9-89c5-4f80-9007-54b5072b4b65)

### 4. Pesquise ESP8266 e pressione o botão de instalação de esp8266 da Comunidade ESP8266

![esp4](https://github.com/SalesMikael/Projetos-IOT-arduino/assets/109618804/1b49d3b2-7d66-4c19-b7b4-b3fa6f969ac0)

# Testando a instalação
Para testar a instalação do complemento ESP8266, faremos upload de um código simples que pisca o LED integrado (GPIO 2).

Copie o seguinte código para o seu Arduino IDE:

#include <Arduino.h>

#define LED 2

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  pinMode(LED, OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  digitalWrite(LED, HIGH);
  Serial.println("LED is on");
  delay(1000);
  digitalWrite(LED, LOW);
  Serial.println("LED is off");
  delay(1000);
}


