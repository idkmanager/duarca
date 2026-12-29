# Arquitectura

Dos servidores de almacenamiento guardan una copia completa cada uno. Los hipervisores no guardan datos: leen y escriben por la red.

## Las piezas

| Pieza | Qué hace |
|---|---|
| DRBD 9 (oficial) | Escribe cada dato en los dos servidores antes de confirmarlo |
| LINSTOR y LVM fino | Crean, amplían y borran los volúmenes |
| NVMe-oF, por RDMA o TCP | Lleva cada disco a los hipervisores, por dos cables a cada servidor |
| Tres testigos | Votan junto a los dos servidores. Sin mayoría, un servidor deja de escribir |
| Latido | Cada servidor avisa al otro varias veces por segundo. Si calla, empieza la conmutación |
| Permiso del núcleo | Módulo propio: si el servidor no renueva su permiso a tiempo, ninguna petición baja al disco, aunque el resto del sistema esté congelado |
| Motor | Decide qué copia sirve cada disco y lo cambia de servidor |
| Complemento de Proxmox VE | Integra los discos en la interfaz de siempre |

## Qué pasa cuando cae un servidor

1. El otro deja de recibir su latido y corta lo que quede de conexión con él.
2. Espera a que haya vencido el permiso del caído. Desde ese momento es seguro que ya no escribe.
3. Con la mayoría de los votos, activa su copia de cada disco.
4. Los hipervisores ya estaban conectados a los dos servidores y siguen por el que queda.

En el laboratorio, con 84 discos, los cuatro pasos tardan unos 2 segundos.

## Por qué este diseño

Estudiamos dos caminos. En el otro, cada hipervisor habla con las dos copias a la vez por DRBD. Conmutaba en un tiempo parecido, pero exigía instalar DRBD en todos los
hipervisores y, con dos averías seguidas, dependía de corregir fallos de DRBD. Elegimos el motor propio sobre el DRBD oficial.

## Reglas que no se negocian

1. Nunca se da por buena una copia a la que le falte una escritura confirmada.
2. Nunca atienden los dos servidores el mismo disco a la vez.
3. Ante la duda, el disco espera. Una pausa se recupera; un dato perdido, no.
4. Ninguna protección cuenta hasta haberla visto actuar con una avería provocada.

## Lo que no sustituye

La réplica copia también los borrados y los cifrados. Los respaldos externos siguen siendo necesarios.
