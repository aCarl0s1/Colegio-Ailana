# Colegio Ailana — Semana 3: conexión y publicación

## Contenido del paquete
- `index.html`: inicio y navegación.
- `alumnos.html`, `estrategias.html`, `evaluacion.html`, `plan-estudios.html`, `formacion.html`: módulos independientes.
- `styles.css` y `app.js`: estilos y cliente de conexión.
- `apps-script/Code.gs`: API de Google Apps Script.

## Paso 1. Preparar Google Sheets
El proyecto usa el documento de Google Sheets indicado en la bitácora:
https://docs.google.com/spreadsheets/d/1-J54qDakDaStYVvGBcTTLswcEV0mUIVgwCZQz-lnhOY/edit

Confirma que existan estas seis pestañas con esos nombres exactos: `ALUMNOS`, `ESTRATEGIAS`, `COMPETENCIAS`, `EVALUACION`, `PLAN_ESTUDIOS`, `CURSOS`. La primera fila de cada pestaña debe contener los encabezados.

## Paso 2. Publicar Apps Script
1. Abre la hoja de Google Sheets.
2. Entra a **Extensiones → Apps Script**.
3. Abre `apps-script/Code.gs`, copia todo su contenido y reemplaza el código del editor.
4. Guarda el proyecto.
5. Selecciona **Implementar → Nueva implementación → Aplicación web**.
6. Ejecutar como: **Yo**. Quién tiene acceso: **Cualquier persona**.
7. Implementa, autoriza los permisos solicitados y copia la URL que termina en `/exec`.
8. No compartas la URL con parámetros ni la URL `/dev`; usa la URL `/exec`.

## Paso 3. Conectar el HTML
1. Abre `app.js`.
2. Reemplaza `PEGA_AQUI_LA_URL_WEB_APP_QUE_TERMINA_EN_EXEC` por la URL `/exec` que copiaste. Conserva las comillas simples.
3. Guarda el archivo.

La lectura usa JSONP para que GitHub Pages pueda consultar Apps Script sin una petición CORS preflight. El formulario guarda las evaluaciones en una pestaña nueva llamada `REGISTRO_WEB`; no altera la estructura de `EVALUACION`.

## Paso 4. Publicar en GitHub Pages
1. En GitHub crea un repositorio nuevo, por ejemplo `colegio-ailana`.
2. Sube los seis HTML, `styles.css`, `app.js` y la carpeta `apps-script` (puedes conservarla en el repositorio como documentación).
3. En **Settings → Pages**, elige **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
5. Espera a que GitHub Pages publique y abre la URL que muestra esa sección. Debe terminar normalmente en `github.io/colegio-ailana/`.

## Paso 5. Pruebas de aceptación
- Abrir la URL pública y navegar por los seis módulos.
- En Apps Script probar `?action=ping` (debe responder `Colegio Ailana API activa`).
- Probar la lectura de alumnos con `?action=read&sheet=ALUMNOS`.
- En Evaluación registrar `AIL-001`, elegir indicador y nivel y verificar una fila nueva en `REGISTRO_WEB`.
- Cambiar un dato ficticio de una pestaña de Google Sheets y recargar el módulo correspondiente para confirmar que se lee el dato actualizado.

## Importante: límites y seguridad
- Los datos entregados son ficticios, según el PDF curricular.
- El acceso público permite consultar las pestañas incluidas en `ALLOWED_SHEETS`; no uses información real, sensible ni identificable.
- La URL de Apps Script queda visible en el JavaScript del sitio público. No incluyas secretos ni claves en `app.js`.
- La escritura del formulario valida campos, pero el endpoint público no autentica usuarios. Es una demostración académica, no un sistema escolar de producción.
- No se puede afirmar que está publicado hasta que GitHub muestre la URL activa y las pruebas anteriores se completen.

## Diagnóstico rápido
- `No existe la pestaña`: verifica nombre exacto y mayúsculas.
- `Falta configurar URL`: pega la URL `/exec` en `app.js`.
- `No fue posible contactar Apps Script`: revisa permisos de implementación y vuelve a desplegar una nueva versión.
- Si cambias `Code.gs`, abre **Implementar → Administrar implementaciones → Editar → Nueva versión → Implementar**.
