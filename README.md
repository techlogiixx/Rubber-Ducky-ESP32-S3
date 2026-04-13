# Rubber-Ducky-ESP32-S3
En este repositorio encontraras la guia para poder instalar tu Rubber Ducky por tu cuenta

Enlace al repositorio original: https://github.com/wirebits/BLEDuck

# 📥 Instalación y Configuración de CircuitPython

---

## 1️⃣ Descargar CircuitPython

Debemos descargar el firmware correspondiente a nuestra placa.

🔗 Ir a:  
https://circuitpython.org/downloads

Al final de la página descargar el archivo **combined.bin**


---

## 2️⃣ Flashear con Web Flasher

⚠️ **Importante:**  
No usar Firefox ni Safari.  
Usar un navegador compatible (Chrome o Edge).

### ⚙️ Configuración

- **Baudrate:** `460800`

### 🔧 Procedimiento

Enlace webflasher: https://adafruit.github.io/Adafruit_WebSerial_ESPTool/

1. Mantener pulsado el botón **BOOT**
2. Pulsar **RST**
3. Soltar **BOOT**
4. Conectar la placa al PC por el puerto **COM**
5. Seleccionar el puerto COM  
   - Si no sabes cuál es, desconecta y conecta la placa y observa cuál desaparece y reaparece.
6. Pulsar **Erase**
7. Seleccionar el archivo `combined.bin` descargado anteriormente
8. Pulsar **Program**
9. Cuando termine:
   - Pulsar **BOOT** o **RST**
   - Desconectar la placa
10. Volver a conectar por USB

Ahora el sistema la detectará como una **unidad extraíble**.

---

# 💾 Instalar CircuitPython (archivo UF2)

1. Buscar nuevamente nuestra placa en:  
   https://circuitpython.org/downloads
2. Descargar el archivo `.UF2`
3. Anotar la versión descargada (por ejemplo: `10.2.0`)
4. Copiar el archivo `.UF2` a la raíz de la unidad correspondiente al **S3**

El dispositivo:

- Se desconectará automáticamente  
- Se volverá a montar como unidad llamada **CIRCUITPY**

---

# 💾 Descarga del Bundle:https://circuitpython.org/libraries

---

## 📂 Configuración inicial

En este punto:

- Podrías ver por Bluetooth un dispositivo anunciado con nombre **BLEDUCKy**
- Crear la carpeta **PAYLOADS**

Dentro de la unidad.

Aquí almacenaremos todos los payloads con el formato **payload-numero.txt**



⚠️ La nomenclatura es esencial para la ejecución remota de payloads.

Ahora la placa estaría completamente preparada.

---

# 🛠 Pequeño truco para el archivo `boot.py`

Si queremos que el sistema sea más **stealthy**, debemos modificar el pin que utilizaremos para hacer un puente físico y habilitar el modo edición de archivos.

Errores comunes:

- Problemas con la nomenclatura de pines
- Confusión por los pull-ups / pull-downs por defecto

---

# 🔎 Obtener la nomenclatura correcta de los pines

Primero instalar `mpremote`:

```bash
pip install mpremote
```

Acceder a la REPL

```bash
python -m mpremote connect auto repl
Ctrl + C
```

Ahora tenemos una sesión interactiva.

Para ver la nomenclatura de los pines:

```bash
import board
dir(board)
```

⚙️ Ajustar el pin en boot.py

Modificar el puerto correspondiente en el archivo boot.py usando la nomenclatura correcta obtenida.

# ⚠️ Importante sobre los puentes (bridges):

Estas placas pueden traer distintas configuraciones de resistencias pull-up o pull-down.

Si el puente:

GPIO → GND

no funciona, probar con:

GPIO → 3.3V

---

# Tabla de Nemonicos para construir los payloads:

https://github.com/wirebits/BLEDuck?tab=readme-ov-file#supported-mnemonics

---

# 🧾 Diagnóstico

Existe un archivo de log donde se reportan errores.

Si algo no funciona, revisar el log para diagnosticar el problema.

# 📱 Ejecutar los payloads

Descargar la aplicación Serial Bluetooth Terminal (Android):

🔗 https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal
