# Transmisión de Datos

Proyecto realizado en Proteus y Arduino para transmisión de datos en:

- Modo Paralelo
- Modo Serie (UART)

## Funcionamiento

Se utilizan 4 botones como entradas digitales.

### Modo Paralelo
Cada botón controla directamente un LED virtual.

### Modo Serie
Los 4 bits se agrupan en un byte y se envían mediante UART usando:
```cpp
Serial.write(valor);
