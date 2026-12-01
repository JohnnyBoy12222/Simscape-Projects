# Sistema electrohidráulico de posición

Modelado y simulación en Simulink y Simscape de un actuador electrohidráulico de posición con control PID.
Proyecto de la asignatura Sistemas Dinámicos, Universidad Aeronáutica en Querétaro.

## El sistema

Un motor de CD de 48 V mueve una bomba de desplazamiento fijo. Una válvula direccional proporcional dirige el fluido a un cilindro de doble efecto con carga masa-resorte-amortiguador. Una válvula de alivio abre a 5 MPa y un controlador PID regula la posición del pistón.

## Archivos

| Archivo | Contenido |
|---|---|
| `Proyecto_Parcial2_Escalon.slx` | Modelo con referencia escalón (respuesta transitoria) |
| `Proyecto_Parcial2_PID_CHIRP.slx` | Modelo con referencia chirp (respuesta en frecuencia) |
| `Reporte_Sistema_Electrohidraulico_Posicion.pdf` | Modelo matemático, resultados y validación |

## Requisitos

- MATLAB R2026a
- Simulink
- Simscape
- Simscape Fluids
- Simscape Electrical

## Cómo usarlo

1. Descarga o clona el repositorio.
2. Abre en MATLAB el modelo que quieras probar.
3. Presiona **Run**.

- **Escalón:** la referencia cambia de 50 a 100 mm en t = 1 s.
- **Chirp:** barrido de 0.1 a 20 Hz en 100 s, con 2 mm de amplitud alrededor de 50 mm. La referencia y la posición se envían al espacio de trabajo; la respuesta en frecuencia se estima con la FFT como Y(f)/U(f).

## Resultados principales

| Magnitud | Valor en Simscape |
|---|---|
| Presión de suministro en equilibrio | 5.46 MPa |
| Corriente en equilibrio | 7.55 A |
| Velocidad del motor en equilibrio | 368.5 rad/s |
| Velocidad máxima del pistón | 70.2 mm/s |
| Sobrepaso (escalón de 50 mm) | 9.11 % |
| Tiempo de establecimiento (±2 %) | 2.64 s |
| Error en estado estable | 0.0003 mm |
| Ancho de banda en lazo cerrado | 1.4 Hz |
