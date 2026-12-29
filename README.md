# IDK Duarca

**Dos arcas para cada dato.** Almacenamiento distribuido de alta disponibilidad para Proxmox VE, de IDKMANAGER.

Duarca guarda cada disco virtual en dos servidores a la vez. Si uno falla, las máquinas siguen trabajando con el otro, sin intervención y
sin perder lo que ya estaba escrito. El nombre une *duo* y *arca*.

> **Estado: en desarrollo.** El paso automático a la segunda copia funciona en laboratorio y todavía **no** está aprobado para producción. Última medida, 29 de diciembre de 2026: [47 averías sin errores ni datos perdidos](docs/ESTADO.md).

## Qué ofrece

- **Dos copias siempre al día.** Una escritura se confirma cuando está en los dos servidores.
- **Conmutación automática.** Objetivo: pausa de 2 segundos o menos ante una avería. Hoy, en laboratorio, la cumplen 37 de 47 y la más larga es de 2,63 s.
- **Sin capacidad escondida.** Los discos usan espacio según se llenan (aprovisionamiento fino).
- **Integrado en Proxmox VE.** Crear, ampliar, mover y hacer instantáneas desde la interfaz de siempre.
- **Red dedicada de alta velocidad**, con dos caminos por servidor.

## Cómo está hecho

| Capa | Qué usa |
|---|---|
| Replicación | DRBD 9 |
| Gestión de volúmenes | LINSTOR, LVM fino |
| Acceso desde los hipervisores | NVMe-oF (RDMA o TCP), por dos cables a cada servidor |
| Decisión ante fallos | Mayoría de votos (quórum) con testigos |
| Detección rápida | Latido propio entre servidores |
| Un servidor congelado no puede escribir | Módulo propio del núcleo Linux, con un permiso que caduca solo |

El detalle, y por qué elegimos este diseño, está en [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md).

## Componentes

Este repositorio recoge la visión, la arquitectura y el estado. El código todavía no es público.

| Repositorio | Qué contiene |
|---|---|
| `duarca` | Este |
| `linstor-nvmf` | Complemento de Proxmox, agente de los servidores, motor de conmutación y módulo del núcleo |
| `almacen-directo` | Banco de pruebas de averías y vigilante de las copias |
| `drbd-parches` | Correcciones que proponemos a DRBD. Duarca usa el DRBD oficial |

## Estado

Los resultados medidos, lo que falta y los límites conocidos están en [docs/ESTADO.md](docs/ESTADO.md).

## Contacto

Más información en [idkmanager.com/duarca](https://idkmanager.com/duarca/). Si quieres probarlo o comentar algo, abre un *issue* o escríbenos desde la página.

## Créditos

Creado por [Alfonso Kuen Arroyo](https://github.com/alfonsokuen) e [IDKMANAGER](https://idkmanager.com), Quito, Ecuador.

## Licencias y marcas

Las modificaciones de DRBD y del núcleo Linux siguen la licencia GPL-2.0 de esos proyectos. DRBD y LINSTOR son de LINBIT; Proxmox es de
Proxmox Server Solutions GmbH. Duarca no está afiliado a ellos ni avalado por ellos.
