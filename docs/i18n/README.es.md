# TagLedger

[English](../../README.md) · [简体中文](../../README.zh-CN.md)

TagLedger guarda una instantánea de las etiquetas Git de una dependencia. Al verificarla más tarde, indica qué etiquetas aparecieron, desaparecieron o cambiaron de objeto. En una etiqueta anotada distingue el identificador de la propia anotación del identificador del destino final.

## Instalación

Se necesita Python 3.11 o posterior y Git 2.30 o posterior. Desde el directorio del código fuente, ejecuta estos comandos en el entorno de Python que vayas a utilizar.

```console
python -m pip install .
tagledger --version
```

## Una prueba sin conexión

Estos comandos de PowerShell crean un repositorio de prueba en el directorio temporal, guardan la primera etiqueta y añaden una segunda. No necesitas configurar un remoto ni cambiar la identidad global de Git.

```powershell
$demo = Join-Path $env:TEMP ("tagledger-demo-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $demo | Out-Null
git -C $demo init --quiet
git -C $demo -c commit.gpgsign=false -c user.name=Demo -c user.email=demo@example.invalid commit --quiet --allow-empty -m Demo
git -C $demo -c tag.gpgsign=false tag v1.0.0
tagledger snapshot $demo --output (Join-Path $demo 'baseline.json')
git -C $demo -c tag.gpgsign=false tag v1.1.0
tagledger verify (Join-Path $demo 'baseline.json') --json (Join-Path $demo 'report.json')
```

El informe registra `v1.1.0` como `added`. El código de salida es `0`, ya que esa etiqueta nueva se incluye solo como información. El código `1` indica un cambio de versión fija o un aviso que requiere revisión. El código `2` indica un error de entrada, de Git o de escritura del informe.

## Uso con una dependencia

En `snapshot` puedes pasar la ruta al repositorio o su URL Git. Revisa el origen de la primera instantánea antes de guardarla junto a la configuración de la dependencia. Indica las etiquetas flotantes que deban poder moverse con opciones como `--mutable stable`. Usa `verify` para comparar y, después de revisar el resultado, `advance --yes` para sustituir la instantánea. Si una etiqueta de versión fija cambió de destino o desapareció, pasa también `--accept-changes`.

La verificación solo lee referencias y deja intacta la instantánea. Los identificadores muestran qué objetos estaban asociados a las etiquetas, pero la autenticidad de una versión se comprueba por separado. Evita incluir credenciales en la URL. Antes de publicar una instantánea o informe, revisa si contiene rutas locales, nombres privados de repositorios o convenciones de etiquetas internas.

[Licencia MIT](../../LICENSE) · [Contribuir](../../CONTRIBUTING.md) · [Arquitectura](../../ARCHITECTURE.md)
