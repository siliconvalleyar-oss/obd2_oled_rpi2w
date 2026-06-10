# OBD2 Raspberry Pi 2W + SSD1306 SPI

## Conexión OLED SSD1306 SPI → Raspberry Pi 2W

```
SSD1306  │  RPi Pin  │  GPIO BCM  │  Función
─────────┼───────────┼────────────┼──────────
VCC      │  Pin 1    │  3.3V      │  Alimentación
GND      │  Pin 6    │  GND       │  Tierra
DIN      │  Pin 19   │  GPIO10    │  SPI0 MOSI
CLK      │  Pin 23   │  GPIO11    │  SPI0 SCLK
CS       │  Pin 24   │  GPIO8     │  SPI0 CE0
DC       │  Pin 22   │  GPIO25    │  Data/Command
RES      │  Pin 11   │  GPIO17    │  Reset
```

## Compilación

```bash
# 1. Instalar dependencias (solo primera vez)
./install_deps.sh

# 2. Compilar
mkdir -p build && cd build
cmake .. && make -j$(nproc)
cd ..

# 3. Ejecutar
./bin/obd2_rpi [MAC_ELM327] [SPI_DEV] [PIN_DC] [PIN_RST]
# Ejemplo:
./bin/obd2_rpi 00:1D:A5:07:23:6E /dev/spidev0.0 25 17
```

## Páginas OLED (rotación automática cada 6 segundos)

| Pág | Contenido |
|-----|-----------|
| 1 MOTOR | RPM grande con barra, velocidad, temperatura, carga |
| 2 ADMISIÓN | MAP, acelerador, timing, MAF, temp admisión, baro |
| 3 FUEL TRIM | STFT B1/B2, LTFT B1/B2, nivel combustible |
| 4 SENSOR O2 | Voltaje O2 B1S1/B2S1, barra visual, estado mezcla |
| 5 DATOS GM | Odómetro, batería, torque, presión combustible |
| 6 CÓDIGOS DTC | Lista de DTCs activos, estado MIL |
| 7 DEBUG BT | Última línea TX/RX Bluetooth en tiempo real |

## Controles por teclado (stdin)

| Tecla | Acción |
|-------|--------|
| n/p | Siguiente/anterior página OLED |
| a | Toggle auto-rotación |
| l | Iniciar/detener log CSV |
| g | Forzar lectura de datos GM ahora |
| d | Leer DTCs |
| c | Borrar DTCs |
| q | Salir |

## Inicio automático con systemd

```bash
./install_service.sh
```

## PIDs y fórmulas utilizadas

### OBD-II Estándar (Modo 01)
| Sensor | PID | Fórmula |
|--------|-----|---------|
| RPM | 010C | (A×256+B)/4 |
| Velocidad | 010D | A km/h |
| Temp. refrigerante | 0105 | A−40 °C |
| Carga motor | 0104 | A×100/255 % |
| STFT B1 | 0106 | ((A−128)×100)/128 % |
| STFT B2 | 0108 | ((A−128)×100)/128 % |
| LTFT B1 | 0107 | ((A−128)×100)/128 % |
| LTFT B2 | 0109 | ((A−128)×100)/128 % |
| O2 B1S1 Voltaje | 0114 | A×0.005 V |

### GM Modo 22 (UDS ISO 14229)
| Sensor | PID | Fórmula |
|--------|-----|---------|
| Odómetro | B100 | raw_32bit/10 km |
| Temp. catalizador | 01B4 | (raw_16bit×0.1)−40 °C |
| Presión combustible | 1180 | raw_16bit×4 kPa |
| Torque motor | 01A9 | (raw_16bit×0.5)−848 Nm |
| Voltaje ECU | 01A1 | raw_16bit×0.001 V |
