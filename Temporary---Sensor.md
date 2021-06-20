### `float getTemperature()`
A função getTemperature retorna um valor do tipo float correspondente a leitura do sensor de temperatura. A unidade de medida padrão é em graus Celsius (°C).

```C++
// Realiza a leitura de Temperatura, em °C, e armazena em uma variável do tipo float.
float temperatura = canSat.getTemperature();
}
```

### `float getHumidity()`
A função getHumidity retorna um valor do tipo float correspondente a leitura do sensor de humidade. A medida, em porcentagem (%), corresponde a umidade relativa do ar, calculada pela razão entre o percentual de água que existe no ar e o percentual de saturação. 

```C++
// Realiza a leitura de Umidade Relativa , em %, e armazena em uma variável do tipo float.
float umidade = cubeSat.getHumidity();
}
```

### `float getPressure()`
A função getPressure retorna um valor do tipo float correspondente a leitura do sensor de pressão atmosférica. A unidade de medida padrão é em Pascal (Pa).

```C++
// Realiza a leitura de Pressão, Pa, e armazena em uma variável do tipo float.
float pressãoAtm = canSat.getPressure();
}
```

### `float getCO2Level()`
A função getCO2Level retorna um valor do tipo float correspondente a leitura do sensor de concetração de CO2. A medida, em partes por milhão (ppm), representa a concentração equivalente de dióxido de carbono (CO2) no ambiente entorno.

```C++
// Realiza a leitura de concentração de CO2, em ppm, e armazena em uma variável do tipo float.
float pressãoAtm = cubeSat.getCO2Level();
}
```