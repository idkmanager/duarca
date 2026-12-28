# Arquitectura

Dos servidores de almacenamiento guardan una copia completa cada uno. Los hipervisores no guardan datos: leen y escriben por la red.

## Los dos caminos

| | A · Motor propio | C · DRBD en el hipervisor |
|---|---|---|
| Quién sirve el disco | Un servidor a la vez, por NVMe-oF | Los dos: el hipervisor habla con ambas copias |
| Si cae un servidor | El motor aparta al caído y activa la otra copia | El hipervisor sigue con la que queda |
| Pausa con una avería | 11 s medidos con 86 discos; 3-4 s calculados con el vigilante | Unos 2 s medidos con 100 discos |
| Qué exige | Tres testigos de voto | Instalar DRBD en cada hipervisor |
| Riesgo principal | Un disco parado puede frenar a otros | Fallos de DRBD con dos averías seguidas |

El camino C es el que cumple el objetivo de 2 segundos. El A queda como alternativa.

## Reglas que no se negocian

1. Nunca se da por buena una copia a la que le falte una escritura confirmada.
2. Nunca sirven los dos servidores versiones distintas del mismo disco.
3. Ante la duda, el disco espera. Una pausa se recupera; un dato perdido, no.
4. Ninguna protección cuenta hasta haberla visto actuar con una avería provocada.

## Lo que no sustituye

La réplica copia también los borrados y los cifrados. Los respaldos externos siguen siendo necesarios.
