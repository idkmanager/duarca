# Estado · 29 de diciembre de 2026

**En desarrollo. No está aprobado para producción.**

Todo lo de esta página se midió en un laboratorio de máquinas virtuales: dos servidores de almacenamiento, tres testigos de voto y tres equipos
con carga de escritura continua sobre 84 discos, por NVMe-oF con RDMA. Las cifras suman las tres últimas versiones del motor, probadas el 28 y el 29 de diciembre.

## Una avería

Apagar o congelar el servidor que sirve los discos, cortar su red o quitar un cable.

- 47 averías: ningún error, ninguna lectura vieja y ninguna copia distinta.
- 37 de las 47 pausas duraron menos de 2 segundos. La más larga, 2,63 s.
- Al perder un solo cable, la pausa habitual está entre 0,6 y 1,3 s.

## Dos averías seguidas

- 18 casos: ningún error y ningún dato perdido.
- La pausa va de 3 segundos a cerca de 1 minuto. En los casos largos no queda ningún servidor que pueda atender con seguridad, y las máquinas esperan.

## Otras pruebas

- **Copia que parece al día y no lo está.** Se provoca un fallo conocido de DRBD y después cae el servidor bueno. El motor no usa la copia atrasada: espera a que vuelva la buena.
- **Servidor congelado que despierta tarde.** Un módulo propio del núcleo le impide atender peticiones hasta comprobar que sigue siendo su turno.
- **Actualizar con las máquinas en marcha.** Pausa de 0,07 s al pasar a la versión nueva y de 0,02 s al volver.
- **Modelo formal.** Las reglas del motor están escritas en TLA+ y se comprueban con hasta dos fallos seguidos. Los casos que encontró se corrigieron o están abajo, como límites.

## Abierto

1. **Un disco congelado puede frenar a otros.** Con RDMA comparten un hilo de trabajo. Medido: un disco parado 10 s frenó otros 10 a discos de otros equipos. En preparación, un hilo propio para cada disco.
2. **Soltar un disco congelado afecta un instante a los demás**, porque hoy obliga a cerrar los puertos del servidor. En preparación, soltarlo solo a él.
3. **Puntos de la última revisión.** Cinco revisiones independientes, hechas con modelos de IA, dieron 19 correcciones. Están en curso.

## Antes de producción

1. Cerrar los tres puntos abiertos y repetir la serie completa.
2. Un piloto con pocas máquinas propias en servidores físicos.
3. Una semana de observación.
4. Procedimiento de rescate ensayado por otra persona.

## Límites conocidos

- Con dos averías seguidas, un disco puede quedar en espera hasta que vuelva el servidor que tiene la copia buena.
- La réplica copia también los borrados y los cifrados: los respaldos externos siguen siendo necesarios.
- Los dos servidores no protegen de un fallo de la sala entera.

## Avisos a DRBD

Durante las pruebas encontramos fallos en DRBD y los comunicamos a LINBIT:
[175](https://github.com/LINBIT/drbd/issues/175), [177](https://github.com/LINBIT/drbd/issues/177), [180](https://github.com/LINBIT/drbd/issues/180),
[181](https://github.com/LINBIT/drbd/issues/181), [183](https://github.com/LINBIT/drbd/issues/183), [184](https://github.com/LINBIT/drbd/issues/184) y
[186](https://github.com/LINBIT/drbd/issues/186). Para el último enviamos también
[una corrección](https://lore.kernel.org/drbd-dev/179850825946.59768.8722890914397784973@idkmanager.com/). Siguen abiertos.
