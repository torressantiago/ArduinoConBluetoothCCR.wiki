# Circuito
![Esquemático](https://i.imgur.com/J8ocvuQ.png)
## Materiales
- x5 LED de tres colores diferentes
- x5 resitencias de 1kOHM
- Arduino (Cualquier denominación sirve)
- Jumpers
- Módulo Bluetooth HC-05
## Información de conexión del circuito
Se dispone de tres LED en los pines digitales 2,3 y 4 de la tarjeta de desarrollo. Estos tres LED son de color diferente para saber diferenciarlos en la aplicación del sistema. Luego, en los pines digitales 5 y 6 se colocan dos LED más, estos permiten indicar un estado de error o un estado de acierto. Se sugiere el color rojo para el estado de error y el color verde para el estado de acierto.

Por otro lado, el módulo utilizado el HC-05. Este ha sido preconfigurado por el profesor a una frecuencia de envío a 115200 y ese procedimiento no será desarrollado en este wiki.

# Interfaz en el microcontrolador
## Funciones y subrutinas utilizadas
- **Serial.available()**: Esta función pregunta si el buffer del periférico de serial del microcontrolador está disponible para recibir una nueva palabra. Retorna 1 en caso que el buffer esté disponible, 0 en caso de que esté indisponible.
- **Serial.read()**: Esta función retorna la palabra disponible en el registro de lectura del periférico de serial.
- **Serial.begin(int Baud)**: Esta función inicializa el periférico de serial. El argumento indica la frecuencia en baudios a la que el periférico lee cada bit en la trama serial.
- **pinMode(int DPin,bool Estado)**: Esta función configura un pin digital como entrada o como salida. Los argumentos en orden son el número del pin y INPUT (0) o OUTPUT (1) respectivamente para el estado.
- **digitalWrite(int DPin,bool Valor)**: Esta función configura el estado de un pin digital como alto o bajo. Los argumentos son el número del pin y HIGH (1) o LOW(0) según se requiera.

## Código de ejemplo para un solo LED

    #define LEDVERDE 2

    #define LEDERROR 3

    #define LEDCHECK 4

    void setup() {

      Serial.begin(115200);

      pinMode(LEDVERDE, OUTPUT);

      pinMode(LEDERROR, OUTPUT);

      pinMode(LEDCHECK, OUTPUT);

    }

    void loop() {

      if (Serial.available() >= 1) {

        char entrada = Serial.read();

        if (entrada == '1') {

          digitalWrite (LEDVERDE, HIGH);

          digitalWrite (LEDCHECK, HIGH);

          digitalWrite (LEDERROR, LOW);

        }
        else {

          digitalWrite (LEDERROR, HIGH);

          digitalWrite (LEDVERDE, LOW);

          digitalWrite (LEDCHECK, LOW);

        }

      }

    }