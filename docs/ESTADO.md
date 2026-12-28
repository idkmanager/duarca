# Estado · 27 de diciembre de 2026

Medido en laboratorio con máquinas virtuales: 100 discos repartidos entre tres equipos, camino C, con las correcciones propias.

## Una avería (apagar, congelar, cortar la red o el cable en uso)

- 72 de 72 pruebas sin errores, lecturas viejas ni copias atrasadas.
- 68 de 72 por debajo de 2 segundos. La más larga: 2,14 s.

## Dos averías seguidas

- Pausa de 3 a 8 segundos.
- **Abierto:** en 1 de 20 pruebas una escritura ya guardada en las dos copias quedó retenida más de 30 s. Hay corrección, en prueba.
- **Abierto:** una vez, un disco devolvió lecturas distintas de lo confirmado. Sin explicar.

## Corregido

- Una copia podía darse por buena con un bloque sin copiar (avisado a LINBIT, issue 180).
- Una escritura en espera podía volver con error al reanudar (issue 181).
- Las dos copias podían marcarse atrasadas a la vez. Hay corrección; falta más prueba.

## Antes de producción

1. Cerrar los dos puntos abiertos.
2. Repetirlo en equipos reales, no solo en máquinas virtuales.
3. Una semana con máquinas propias en observación.
4. Procedimiento manual de rescate ensayado por otra persona.
