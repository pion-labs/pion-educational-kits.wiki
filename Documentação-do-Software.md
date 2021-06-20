# Introdução

Toda a bibliteca `PION_System.h` que deve ser utilizada para acesso as funções é programada em C++ e está incluída na instalação do suporte PION para o Ambiente de Desenvolvimento(IDE) do Arduino. O sistema utiliza de todo o poder de processamento do ESP32 e do seu nucleo para Arduino construído com FreeRTOS, para fornecer aos usuários uma melhor experiência ao utilizar os `Kits Educacionais PION`. 

Todo o processamento de leitura dos sensores e controle de eventos como atuação de LED's e do BUZZER são comandados em segundo plano em tarefas em paralelo ao `void loop()` do Arduino, sendo necessário ao usuário apenas acessar a algumas funções listadas a seguir:

- [void init()](https://github.com/pion-labs/pion-educational-kits/wiki/Documenta%C3%A7%C3%A3o-do-Software#void-init)
- [void initNoNetwork()]()
- [uint8_t battery]()
- [float getTemperature()]()
- [float getHumidity()]()
- [float getPressure()]()
- [float getCO2Level()]()
- [float getLuminosity()]()
- [float getAccelerometer(uint8_t)]()
- [float getGyroscope(uint8_t)]()
- [float getMagnetometer(uint8_t)]()
- [void setRGB(uint8_t)]()
- [void setLed(uint8_t)]()
- [void setLed(uint8_t,uint8_t)]()
- [void buzzer(uint16_t)]()
- [void doBeeps(uint8_t, uint16_t, uint16_t)]()
- [void toggleSiren()]()
- [SirenState_t getSirenState()]()
- [uint32_t getSerialNumber()]()
- [SDStatus_t getSDStatus()]()
- [void createSDLogTask()]()
- [void toggleSD()]()
- [void createLogOnSD()]()
- [void logOnSDFile()]()

## Funções

### `void init()`
A função init deve sempre ser adicionada ao `void Setup()` de sua aplicação para inicializar seu CanSat ou CubeSat. Essa função inicializará todos os subsistemas necessários para a utilização do seu CanSat ou CubeSat.

```C++
#include "PION_System.h"

System canSat;

void setup(){
  // Inicializa seu CanSat, e a serial    
  canSat.init();
}
```