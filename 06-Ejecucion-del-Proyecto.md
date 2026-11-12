# Ejecución desde un clon limpio

Requisitos en Windows: Docker Desktop iniciado con Compose y contenedores Linux, **Python 3.11+ de 64 bits** accesible como `python`, **JDK 21+ de 64 bits** para los conectores JDBC y PowerShell. La primera ejecución necesita Internet. Los scripts resuelven las dependencias JDBC configuradas; no se usa el prototipo.

```powershell
git clone https://github.com/dm2-ethazi/Reto01-Omni3.git
Set-Location Reto01-Omni3
git switch main
```

Desde esa raíz, pega este bloque para preparar las cinco bases y la API principal:

```powershell
& {
    $ErrorActionPreference = 'Stop'
    if (!(Test-Path ./compose.yaml)) { throw 'Ejecuta desde la raíz Reto01-Omni3.' }
    Push-Location ./api
    try {
        python -m venv .venv
        if ($LASTEXITCODE -ne 0) { throw 'No se pudo crear api/.venv.' }
    } finally { Pop-Location }
    & ./api/.venv/Scripts/python.exe -m pip install --upgrade pip
    if ($LASTEXITCODE -ne 0) { throw 'Falló pip.' }
    & ./api/.venv/Scripts/python.exe -m pip install -e ./api --group ./api/pyproject.toml:dev
    if ($LASTEXITCODE -ne 0) { throw 'Falló la instalación de dependencias.' }
    powershell -NoProfile -ExecutionPolicy Bypass -File ./scripts/start-local.ps1 -NoJava
    if ($LASTEXITCODE -ne 0) { throw 'Revisa el error de arranque y api/data/local-*.log.' }
    Invoke-RestMethod http://127.0.0.1:8000/health
}
```

`start-local.ps1 -NoJava` prepara la configuración compartida, espera los motores, crea/carga las cuatro tablas de origen con el seeder, inicia Uvicorn, importa los históricos y espera la coherencia central. `-NoJava` omite únicamente abrir JavaFX. No requiere tener un JAR compilado.

Resultado esperado: `/health` identifica **R01**, las dos centrales están `ok` y los cuatro conectores leen 203, 212, 267 y 303 registros en una instalación limpia. Swagger queda en `http://127.0.0.1:8000/docs`. Los conteos centrales pueden incluir registros inactivos de pruebas/migraciones: no exigir que su total sea exactamente 985.

La configuración efectiva está referenciada en `api/data/local-environment.json`. Todos los clones del mismo usuario comparten credenciales, volúmenes y SQLite. Si existe una API anterior, detén ese proceso antes de la primera migración; el arranque rechaza otra instalación en el puerto 8000. No copies plantillas ni cambies contraseñas para reparar un volumen existente.

Para volver a preparar las fuentes e importar sus datos, repite el arranque siguiente. Si ya has dado de baja un histórico de semilla o quieres comprobar la persistencia, usa el [reinicio sin carga de datos](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/07-Demo-Funcional#3-persistencia-tras-reinicio).

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ./scripts/start-local.ps1 -NoJava
```

La plantilla publica MariaDB en 33306, Oracle en 31521, H2 en 39092 (consola 38082), HSQLDB en 39001 y Derby en 31527. Una instalación migrada puede conservar otros puertos. Usa los del archivo efectivo; los clientes solo necesitan la URL HTTP de la API.

## Clientes y dirección de la API

**JavaFX:** el [bloque completo del README](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/README.md#copiar-y-pegar-montar-y-ejecutar-desde-la-raíz) compila mediante Maven en Docker y llama al mismo script sin `-NoJava`. Pasa explícitamente la URL local al cliente. El [paquete Windows](https://github.com/dm2-ethazi/Reto01-Omni3/releases/tag/v2.0.1) contiene el JAR y `config.properties`; extrae todo. La configuración del JAR se resuelve por `-Dgestor.api.url`, `GESTOR_API_URL` o `api.url` en `config.properties`. La cabecera de Ngrok está implementada; el túnel y la API deben estar activos.

**Android:** abre `gestorhogwartsmovil/` en Android Studio según su [README](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/gestorhogwartsmovil/README.md). En el emulador usa `http://10.0.2.2:8000`. En un dispositivo físico usa una dirección del servidor accesible desde ese dispositivo o el túnel. La URL se puede editar en la app.

**Unity:** abre `Omni3_Hogwarts_Unity/` con Unity **6000.3.25f1**, carga `Assets/Scenes/PatronusDirectory.unity` y pulsa Play. Tanto el componente serializado de la escena como el valor por defecto de `PatronusApiClient` usan inicialmente **`https://curator-caliber-magma.ngrok-free.dev`**. No se garantiza que ese túnel permanezca activo.

Para local, escribe `http://127.0.0.1:8000` en **API URL** y pulsa Enter o sal del campo. El texto local que aparece al vaciarlo es solo un *placeholder*: vaciar el campo **no cambia** el servidor activo. El cambio dura esa sesión; el valor inicial de una nueva ejecución procede de la escena. Unity no lee `.env`. Esta explicación coincide con el [README Unity](https://github.com/dm2-ethazi/Reto01-Omni3/blob/main/Omni3_Hogwarts_Unity/README.md) y `ApiUrlField.Start/ChangeUrl`.

## Diagnóstico

- Contenedores levantados pero conectores vacíos: revisar salida de `seed-origins.py`; hacen falta las tablas y datos, no solo los servidores.
- Autenticación rechazada: revisar el `local.env` efectivo y la instalación anterior, sin borrar volúmenes.
- Fallo JDBC: comprobar JDK 21+ de 64 bits y los logs de preparación.
- Ngrok devuelve texto/HTML: comprobar la URL base y, con herramientas HTTP, enviar `ngrok-skip-browser-warning: 1`.
- Imagen ausente: comprobar la URL individual; no todos los Patronus tienen imagen disponible.

Continúa con [Demo funcional](https://github.com/dm2-ethazi/Reto01-Omni3/wiki/07-Demo-Funcional).
