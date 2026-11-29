# Sensor de Polvo DUST_SENSOR_SDS198 con ESP32

Este proyecto implementa un sensor de partículas de polvo SDS198 en un microcontrolador ESP32 para medir la concentración de partículas PM100 (TSP - Partículas Totales en Suspensión).

## Descripción

El código lee los datos del sensor SDS198 a través de una comunicación serie por software y los procesa para obtener la concentración de PM100 en μg/m³. Los valores medidos se imprimen en el monitor serie.

### Hardware

*   **Microcontrolador:** ESP32
*   **Sensor:** DUST SENSOR SDS198

### Conexiones

*   El pin **RX (GPIO 39)** del ESP32 se conecta al pin **TX** del sensor SDS198.
*   El pin **TX (GPIO 0)** del ESP32 no se utiliza en este caso, ya que solo se recibe información del sensor.

## Código

El archivo `DUST_SENSOR_SDS198.ino` contiene el código fuente para el ESP32.

### Características del Código

*   **SoftwareSerial:** Se utiliza la librería `SoftwareSerial` para establecer una comunicación serie en pines que no son los pines hardware UART por defecto. Esto proporciona flexibilidad a la hora de elegir los pines de conexión.
*   **Lectura de Trama:** El código implementa la función `readFrame()` que se encarga de leer y validar la trama de datos enviada por el sensor. La validación incluye la comprobación de la cabecera, el byte de comando, la cola y el checksum.
*   **Medición de PM100:** El sensor SDS198 en este modo de operación (`CMD = 0xCF`) proporciona únicamente la medición de PM100. El valor se extrae de la trama de datos y se imprime en el monitor serie.

## Uso

1.  Conecte el sensor SDS198 al ESP32 como se indica en la sección de "Conexiones".
2.  Cargue el código `DUST_SENSOR_SDS198.ino` en su ESP32 utilizando el Arduino IDE o su entorno de desarrollo preferido.
3.  Abra el monitor serie a una velocidad de **115200 baudios** para ver las lecturas de PM100.


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

El archivo [`LICENSE`](LICENSE) existente (MIT) no se modifica y sigue
vigente mientras la revisión no concluya.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
