# SACFINPRO · actualizaciones

Repositorio público que consulta **SACFINLauncher** al abrir SACFIN.

- `actualizacion.json` (rama `main`): manifiesto vigente con `version`, `posVersion`, `zipUrl`, `sha256` y `notes`.
- **Releases**: cada versión publica un ZIP con `Sacfin.exe` y `SacfinPos.exe` en la raíz.

URL que se configura en las estaciones:

```
https://raw.githubusercontent.com/ghylo-owner/sacfinpro-actualizaciones/main/actualizacion.json
```

El contenido lo publica el equipo de desarrollo con SACFINReleasePublisher: primero el ZIP y después el manifiesto. No edites `actualizacion.json` a mano.
