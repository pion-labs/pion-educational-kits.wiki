### `float getTemperature()`
A função getTemperature retorna um valor do tipo float correspondente a leitura do sensor de temperatura. A unidade de medida padrão é em °C.

```C++
// Realiza a leitura de Temperatura, em °C, e armazena em uma variável do tipo float.
float temperatura = canSat.getTemperature();
}
```

### `float getHumidity()`
A função getHumidity retorna um valor do tipo float correspondente a leitura do sensor de humidade. A medida, em porcentagem (%), corresponde a umidade relativa do ar, calculada pela razão entre o percentual de água que existe no ar e o percentual de saturação. 

```C++
// Realiza a leitura de Temperatura, em °C, e armazena em uma variável do tipo float.
float umidade = cubeSat.getHumidity();
}
```