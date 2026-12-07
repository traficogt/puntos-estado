# Redirección del estado anterior de PuntosFieles

El estado vigente está en [status.puntosfieles.com](https://status.puntosfieles.com/).
Este paquete conserva los enlaces anteriores al repositorio público
`traficogt/puntos-estado` mediante una redirección en GitHub Pages. No ejecuta
comprobaciones de disponibilidad ni actualiza incidentes.

## Preparar y publicar

Desde el checkout de PuntosFieles, ejecutar
`node src/scripts/prepare-status-site.mjs <directorio-nuevo-absoluto>`.
El resultado contiene `site/index.html` y solo el workflow de publicación
`.github/workflows/pages.yml`. Revisar el artefacto antes de publicarlo.

Al actualizar el repositorio anterior, **eliminar y registrar la eliminación** de
`.github/workflows/monitor.yml` antes de copiar el paquete. Una copia que solo
superponga archivos dejaría activo ese workflow programado con permisos de
escritura. En un checkout de ese repositorio:

```sh
git rm -f --ignore-unmatch .github/workflows/monitor.yml
cp -a <directorio-del-paquete>/. .
git add -A
git diff --cached --name-status
```

Confirmar que el cambio preparado elimina el monitor y conserva únicamente
`pages.yml` en `.github/workflows/`. Publicar el cambio mediante el proceso
normal del repositorio anterior; GitHub Pages debe servir `site/` bajo
`/puntos-estado`.
