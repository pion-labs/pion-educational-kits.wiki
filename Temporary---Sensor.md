### `float getTemperature()`
A função getTemperature retorna um valor do tipo float correspondente a leitura do sensor de temperatura. A unidade de medida padrão é em graus Celsius (°C).

```C++
// Realiza a leitura de Temperatura, em °C, e armazena em uma variável do tipo float.
float temperatura = canSat.getTemperature();

```

### `float getHumidity()`
A função getHumidity retorna um valor do tipo float correspondente a leitura do sensor de humidade. A medida, em porcentagem (%), corresponde a umidade relativa do ar, calculada pela razão entre o percentual de água que existe no ar e o percentual de saturação. 

```C++
// Realiza a leitura de Umidade Relativa , em %, e armazena em uma variável do tipo float.
float umidade = cubeSat.getHumidity();

```

### `float getPressure()`
A função getPressure retorna um valor do tipo float correspondente a leitura do sensor de pressão atmosférica. A unidade de medida padrão é em Pascal (Pa).

```C++
// Realiza a leitura de Pressão, Pa, e armazena em uma variável do tipo float.
float pressãoAtm = canSat.getPressure();

```

### `float getCO2Level()`
A função getCO2Level retorna um valor do tipo float correspondente a leitura do sensor de concetração de CO2. A medida, em partes por milhão (ppm), representa a concentração equivalente de dióxido de carbono (CO2) no ambiente entorno.

```C++
// Realiza a leitura de concentração de CO2, em ppm, e armazena em uma variável do tipo float.
float nivelCO2 = cubeSat.getCO2Level();

```

### `float getLuminosity()`
A função getLuminosity retorna um valor do tipo float correspondente a leitura do sensor de luminosidade. A medida, em porcentagem (%), é proporcional a incidência luminosa no sensor.

```C++
// Realiza a leitura de incidência de luz, em %, e armazena em uma variável do tipo float.
float luminosidade = canSat.getLuminosity();

```

### `float getAccelerometer(uint8_t)`
A função getAccelerometer retorna um valor do tipo float correspondente a leitura do acelerômetro triaxial. A medida, em  metro por segundo ao quadrado (m/s²), pode ser adqurida nos 3 eixos do sensor (X , Y e Z) e representa a aceleração sobre o sensor.

```C++
// Realiza a leitura de aceleração no eixo X, em m/s², e armazena em uma variável do tipo float.
float aceleracaoX = cubeSat.getAccelerometer(0);

// Realiza a leitura de aceleração no eixo Y, em m/s², e armazena em uma variável do tipo float.
float aceleracaoY = cubeSat.getAccelerometer(1);

// Realiza a leitura de aceleração no eixo Z, em m/s², e armazena em uma variável do tipo float.
float aceleracaoZ = cubeSat.getAccelerometer(2);

```

### `float getGyroscope(uint8_t)`
A função getGyroscope retorna um valor do tipo float correspondente a leitura do giroscópio triaxial. A medida, em  graus por segundo (graus/s), pode ser adqurida nos 3 eixos do sensor (X , Y e Z) e representa a velocidade angular em cada eixo.

```C++
// Realiza a leitura de velocidade angular no eixo X, em graus/s, e armazena em uma variável do tipo float.
float velAngularX = canSat.getGyroscope(0);

// Realiza a leitura de velocidade angular no eixo Y, em graus/s, e armazena em uma variável do tipo float.
float velAngularY = canSat.getGyroscope(1);

// Realiza a leitura de velocidade angular no eixo Z, em graus/s, e armazena em uma variável do tipo float.
float velAngularZ = canSat.getGyroscope(2);

```

### `float getMagnetometer(uint8_t)`
A função getMagnetometer retorna um valor do tipo float correspondente a leitura do magnetômetro triaxial. A medida, em  micro Tesla (μT), pode ser adqurida nos 3 eixos do sensor (X , Y e Z) e representa a intensidade do campo magnético em cada eixo.

```C++
// Realiza a leitura de intensidade do campo magnético no eixo X, em μT, e armazena em uma variável do tipo float.
float campoMagX= cubeSat.getMagnetometer(0);

// Realiza a leitura de intensidade do campo magnético no eixo Y, em μT, e armazena em uma variável do tipo float.
float campoMagY= cubeSat.getMagnetometer(1);

// Realiza a leitura de intensidade do campo magnético no eixo Z, em μT, e armazena em uma variável do tipo float.
float campoMagZ= cubeSat.getMagnetometer(2);

```

### `void setLed(uint8_t, uint8_t)`
Essa função deve ser utilizada para configurar os 4x LEDs brancos de visualização, localizados na placa de Interface. O estado do LED deve ser defino como `HIGH `ou `LOW`, e seu endereço pode ser defino usando seu nome ou valor correspondente, como descrito na tabela a seguir.

| Nome| Valor|
| --- |   :---:  |
| L1 | 1 |
| L2 | 2 |
| L3 | 3 |
| L4 | 4 |

```C++
// Confiura o LED 1 ligado por 1 segundo, e o desliga logo em seguida.
canSat.setLed(L1, HIGH);
delay(1000);
canSat.setLed(L1, LOW);

// Confiura o LED 3 como ligado 
canSat.setLed(3, HIGH);

// Aciona todos os LEDs Branco
canSat.setLed(ALL);

// Desliga todos os LEDs Brancos
canSat.setLed(ALL_OFF);

```

### `void buzzer(uint16_t)`
Essa função pode ser utilizada para acionar o buzzer por uma duração de tempo específica. A duração da sirene deve ser descrita em milisegundos.

```C++
// Configura a sirene ligada por 7 segundos.
canSat.buzzer(7000);

```

### `void doBeeps(uint8_t, uint16_t, uint16_t)`
A função doBeeps pode ser utilizada para acionar o sirene múltiplas vezes em uma sequência pré-definda. Nesse caso, devem ser descritas a quantidade de repetições `times`, a duração de acionamento `duration` e o intervalo entre cada acionamento `interval`.

```C++
// Por 5 vezes consecultivas, a sirene será acionada por 3 segundos, e ficará desligada durante 1 segundo. 
cubeSat.doBeeps(5,3000,1000);

```

### `void toggleSiren()`
A função toggleSiren pode ser utilizada para alterar o estado da sirene em ativado e desativado. Em ativado, a sirene fará dois acionamentos a cada 1. segundo. Quando desligada, nenhum sinal sonoro será emitido.

```C++
// Alterna o estado da sirene. 
canSat.toggleSiren();
```

### `SirenState_t getSirenState()`
A função getSirenState deve ser utilizada para retornar o estado atual da sirene. A tabela a seguir descreve todos as condições possíveis.

| Nome| Valor| Descrição|
| --- |   :---:  | :---:|
| ALARM_OFF | 0 | A sirene está desligada
| ALARM_SIREN | 1 | A sirene está ativada
| ALARM_ERROR | 2 | Erro de inicialização
| ALARM_LOW_BATTERY| 3 | Indicação de baixa bateria

```C++
// Retorna o estado atual da sirene e armazena em uma variável do tipo int.
int estadoSirene = cubeSat.getSirenState();
```

### `uint32_t getSerialNumber()`
A função getSerialNumber deve ser utilizada para retornar um valor do tipo float, correspondente ao número de série do Kit. 

```C++
// Retorna o número de série do kit e armazena em uma variável do tipo long.
long numSerie= canSat.getSerialNumber();
```
### `SDStatus_t getSDStatus()`
A função getSDStatus deve ser utilizada para retornar o estado atual da cartão SD. A tabela a seguir descreve todos as condições possíveis.

| Nome| Valor| Descrição|
| --- |   :---:  | :---:|
| NO_SD | 0 | Cartão μSD não conectado ou não reconhecido
| SD_CONNECTED | 1 | Cartão μSD Conectado
| SD_RECORDING | 2 | Cartão μSD em armazenamento
| SD_ERROR | 3 | Erro no cartão μSD

```C++
// Retorna o estado atual do cartão uSD e armazena em uma variável do tipo int.
int estadoSD = cubeSat.getSDStatus();
```





