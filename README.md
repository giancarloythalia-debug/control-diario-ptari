# Control diario PTARI · La Ibérica

Aplicación completa para registrar Consumos, Tablas 01–03, personal, firmas, límites, gráficas y exportación a Excel.

Para ejecutar Wrangler localmente se necesita Node.js 22 o superior (`.nvmrc` incluido).

## Estructura

- `public/index.html`: única copia de la interfaz web, adaptable a celular y computadora.
- `public/assets/logo-iberica.png`: logo usado por la interfaz.
- `worker.js`: API y lógica de registro. Ya no contiene una copia embebida de la interfaz.
- `wrangler.jsonc`: configuración de Cloudflare Worker, D1 y R2.
- `public/robots.txt` y la etiqueta `noindex`: evitan que el sitio sea indexado por buscadores.

## Publicar desde GitHub

1. Crea un repositorio **privado** en GitHub y sube **el contenido de esta carpeta `github`**, no la carpeta completa. Si subes la carpeta, en Cloudflare tendrás que usar `github` como directorio raíz. El respaldo de la carpeta `respaldo-privado` contiene lecturas y DNI reales: no lo subas.
2. En Cloudflare, crea o conecta un Worker llamado **exactamente** `control-diario-ptari` con ese repositorio mediante **Workers Builds**. El nombre debe coincidir con `name` de `wrangler.jsonc` o el build falla. Usa la raíz del repositorio como directorio, `npm install` como comando de instalación y `npm run deploy` como comando de despliegue.
3. La configuración declara `DB` (D1, nombre `ptari-control`) y `BUCKET` (R2) sin IDs para que Cloudflare los aprovisione automáticamente. Comprueba en el primer despliegue que ambos recursos se hayan creado y vinculado. Desde GitHub, los IDs no se escriben de vuelta al repositorio: si necesitas nombres o IDs deterministas, crea la D1 y el R2 antes y agrega `database_id` y `bucket_name` en `wrangler.jsonc`.
4. Abre la URL del Worker. La interfaz debe cargar; al inicio la base nueva estará vacía.
5. Para recuperar los registros actuales, desde tu computadora inicia sesión en Cloudflare con `npx wrangler login` y ejecuta desde esta carpeta, después del primer despliegue:

   ```bash
   npx wrangler d1 execute ptari-control --remote --file=../respaldo-privado/restore.sql
   ```

   Usa el nombre exacto de la base D1 que aparece en Cloudflare si difiere de `ptari-control`. Si el respaldo está en otra ubicación, indica su ruta absoluta después de `--file=`. Ejecuta la restauración **una sola vez** sobre la base nueva.

6. Recarga la URL y verifica los consumos. Revisa también usuarios, límites y la clave de exportación (ver abajo).

## Contenido del respaldo incluido

La copia `respaldo-privado/restore.sql` revisada el 2026-12-01 contiene:

- 102 consumos diarios (agosto a diciembre).
- 18 lecturas semanales (agosto a noviembre).
- 2 usuarios.
- 18 registros de auditoría.

**No contiene** filas de Tabla 01, Tabla 02, Tabla 03, `measurement_limits` ni `app_settings`. Si el sitio actual tiene muestras de esas tablas o límites configurados, genera un respaldo nuevo antes de migrar. Las auditorías no reconstruyen las muestras borradas.

Después de restaurar, la clave de exportación será la clave por defecto `iberica` si el respaldo no trae `app_settings`. Cámbiala antes de compartir el sitio.

## Importante

GitHub Pages solo sirve archivos estáticos: mostraría el `index.html`, pero no ejecutaría la API ni guardaría datos. Para este proyecto usa **Cloudflare Workers** conectado al repositorio de GitHub.

La restricción de acceso privada del sitio actual de ChatGPT Sites **no se traslada** automáticamente al nuevo Worker. Configura **Cloudflare Access** antes de usar la nueva URL con personal de la empresa. Dentro de la aplicación, el DNI por sí solo no verifica la identidad.

Mientras la base esté vacía, el endpoint `/api/bootstrap` permite crear el primer Admin a cualquiera que llegue a la URL. Despliega y restaura de inmediato, o protege el Worker con Cloudflare Access antes de publicarlo.

La base D1 y el depósito R2 nuevos son independientes de los del sitio actual. El respaldo incluido no contiene imágenes de firmas: actualmente los perfiles no tienen firmas cargadas.

Si varios operarios registran desde sus celulares, sigue usando el sitio PTARI actual hasta que este Worker y su D1 estén activos. El archivo `restore.sql` es una foto de los datos al preparar la entrega: no recibe automáticamente los registros posteriores. Haz un respaldo actualizado justo antes de trasladar la operación para no perder esas entradas.

Documentación: [GitHub y Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/), [configuración de recursos](https://developers.cloudflare.com/workers/wrangler/configuration/), [importación D1](https://developers.cloudflare.com/d1/best-practices/import-export-data/).
