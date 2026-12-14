# Integración LEDL e IPFS

## Captura incorporada

La página principal presenta estos valores como una captura informativa, no como una conexión en vivo:

- Cliente: Kubo v0.43.1 para escritorio.
- Datos albergados: 43 MiB.
- Pares descubiertos: 250.

No se copiaron direcciones IP, direcciones locales, direcciones de pares, claves públicas de nodo ni endpoints de la API. La captura contenía direcciones LAN/loopback y datos de conectividad que no son necesarios para una vista pública.

La API del daemon debe mantenerse accesible solo desde el equipo local. No expongas la API de administración a Internet ni incluyas credenciales, claves privadas, frases semilla o datos de wallets en este repositorio.

## Alcance de la integración

- `index.html` es una visualización local sin formularios de acceso, almacenamiento de credenciales, llamadas de red ni control del nodo.
- Las cifras IPFS mostradas son estáticas y deben actualizarse manualmente si se comparte una nueva captura.
- Se revisaron como fuentes `AndresR294/LEDL` y `AndresR294/Cerebro-Operativo-LEDL`. No se importó el árbol completo de `LEDL` (38,994 archivos) ni scripts operativos del segundo repositorio relacionados con escaneo, evasión o movimiento de fondos. Esos proyectos quedan enlazados como fuentes, no se incorporan ni ejecutan desde este sitio.

## Fuentes

- [LEDL](https://github.com/AndresR294/LEDL)
- [Cerebro-Operativo-LEDL](https://github.com/AndresR294/Cerebro-Operativo-LEDL)
- [Repositorio de destino](https://github.com/AndresR294/Cerebro_Operativo_LEDL_MASTER)
