# Catalogo de Laucraft

Este repositorio guarda el catalogo firmado que leen los launchers instalados.

- `catalog.json`: lista de proyectos, versiones, enlaces de descarga y hashes SHA-256.
- `catalog.json.sig`: firma Ed25519 de los bytes exactos de `catalog.json`.
- `icons/`: iconos cuadrados de 256 px usados por el launcher (`icon` de cada item).

No edites estos archivos a mano. Para publicar una version, usa la herramienta del
repositorio [laucraft](https://github.com/lautarojessen59-create/laucraft):

```powershell
node tools/laucraft.mjs publish <carpeta> --key <clave-privada.pem>
```

Cada version de un proyecto se sube como Release de este repositorio. La clave privada
no vive aca: sin ella, los cambios del catalogo no son aceptados por los launchers.
