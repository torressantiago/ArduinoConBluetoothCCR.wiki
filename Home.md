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

Por otro lado, el módulo utilizado el HC-05. Este ha sido preconfigurado por el profesor a una frecuencia de envío a 115200 baudios y ese procedimiento no será desarrollado en este wiki.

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
        if (entrada == '1') {

          digitalWrite (LEDVERDE, LOW);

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

# Interfaz en Android
## Ejemplo de interfaz para un solo LED
![Interfaz](https://i.imgur.com/1GEUGR8.png)
![Código](https://i.imgur.com/MJrkbxP.png)
Para crear la interfaz, se abre un nuevo proyecto en: [http://ai2.appinventor.mit.edu](http://ai2.appinventor.mit.edu). Una vez creado el nuevo proyecto, se arma primero la interfaz, los pasos están a continuación.
1. Se selecciona la pestaña *User Interface* en el menu *Palette*
2. Del menú desplegado, se arrastra la opción *List Picker* a la interfaz del teléfono.
3. Se realiza el mismo procedimiento anterior con la opción *Switch*.
4. Ahora, en el menú *Components* se selecciona el switch creado, el *Switch1*.
5. Vovliendo al menú *Palette*, se ubica *Connectivity* y se arrastra *BluetoothClient* a la interfaz.
6. En el menú *properties* se busca el cuadro *Text* y en la casilla continua se escribe lo que se quiere que diga el botón.
6. En la esquina superior derecha, se selecciona la opción *blocks*. Una vez llegue a esta sección, pida a ayuda a su instructor para continuar.

# Resultado Final
El resultado final debe controlar 3 LED mediante la interfaz en Android y a su vez debe encender un LED verde indicando que todo está funcionando bien y encender uno rojo cuando haya un error en la recepción del dato. La interfaz en Android debe utilizar los recursos del celular para conectarse al módulo Bluetooth mediante el protocolo Bluetooth 2.0.
![Resultado](https://i.imgur.com/QiIm9Jg.jpg)