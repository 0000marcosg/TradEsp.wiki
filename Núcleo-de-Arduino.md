## Referencia del núcleo de Arduino  
Lista de funciones, tipos de dato y constantes soportadas por TradEsp que sustituyen/traducen funciones pertenecientes al núcleo de Arduino.

***

### Funciones

#### `escribirDigital()`  
void - digitalWrite() - Escribe un valor digital en un pin.  
`escribirDigital(pin, valor)`  

#### `escribirAnalogico()`  
void - analogWrite()` - Escribe un valor analógico en un pin.  
`escribirAnalogico(pin, valor)`

#### `leerDigital()`  
int - digitalRead() - Lee el valor digital que devuelve un pin.  
`leerDigital(pin)`

#### `leerAnalogico()`  
int - analogRead() - Lee el valor analógico que devuelve un pin.  
`leerAnalogico(pin)`

#### `espera()`  
void - delay() - Espera un tiempo determinado antes de ejecutar el siguiente comando.  
`espera(tiempo)`

#### `modoPin()`  
void - pinMode() - Declara en que modo deben configurarse los pines. Los modos pueden ser: ENTRADA y SALIDA  
`modoPin(pin, modo)`

#### `iniciarSerial()`  
void - Serial.begin() - Configura la comunicación serial.  
`iniciarSerial(velocidad)`

#### `imprimirSerial()`  
void - Serial.println() - Imprime en la consola con un salto de linea.  
`imprimirSerial("etiqueta", valor)`

