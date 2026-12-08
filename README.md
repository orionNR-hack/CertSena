# CertSena by Orion

Documentación del proyecto y guía de instalación para su uso **autorizado**.

> **Importante — privacidad y autorización:** los certificados de formación contienen datos personales. Utiliza únicamente documentos propios o aquellos para los que tengas autorización expresa. No uses este proyecto para enumerar documentos, consultar datos de terceros, evadir controles antiabuso ni distribuir certificados ajenos. Respeta los mecanismos de verificación del portal oficial del SENA.

## Tabla de contenido

- [Descripción](#descripción)
- [Uso responsable](#uso-responsable)
- [Requisitos](#requisitos)
- [Preparación del entorno](#preparación-del-entorno)
- [Configuración de Telegram](#configuración-de-telegram)
- [Ejecución](#ejecución)
- [Seguridad](#seguridad)
- [Solución de problemas](#solución-de-problemas)
- [Derechos reservados](#derechos-reservados)
- [Canal de WhatsApp](#canal-de-whatsapp)

## Descripción

CertSena by Orion es un proyecto educativo en Python orientado al aprendizaje de:

- Solicitudes HTTP y manejo de sesiones.
- Lectura de respuestas HTML.
- Integración con la API de Telegram.
- Manejo temporal de documentos en memoria.

El portal oficial del SENA es el medio autorizado para consultar y descargar certificados. Este README no documenta técnicas para resolver o eludir captchas, automatizar consultas masivas de números de identificación ni extraer certificados de otras personas.

## Uso responsable

1. Consulta únicamente información propia o para la que tengas autorización verificable.
2. Realiza las consultas mediante los mecanismos permitidos por el portal oficial.
3. No intentes saltarte captchas, límites de uso ni controles de acceso.
4. No envíes certificados a chats o personas que no estén autorizados para recibirlos.
5. Si el portal no permite automatizar una operación, realiza el proceso manualmente desde el sitio oficial.

## Requisitos

- Python 3.9 o superior.
- `pip`.
- Conexión a Internet.
- Opcional: un bot de Telegram si tu flujo autorizado necesita enviarte un archivo propio.

## Preparación del entorno

### Fedora

```bash
# Actualizar el sistema
sudo dnf upgrade --refresh -y

# Instalar Python, pip y soporte para entornos virtuales
sudo dnf install -y python3 python3-pip

# Crear la carpeta del proyecto
mkdir -p ~/certsena
cd ~/certsena

# Crear y activar un entorno virtual
python3 -m venv .venv
source .venv/bin/activate

# Actualizar pip
python -m pip install --upgrade pip
```

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv

mkdir -p ~/certsena
cd ~/certsena

python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
```

### Termux (Android)

```bash
pkg update -y
pkg upgrade -y
pkg install -y python

mkdir -p ~/certsena
cd ~/certsena

python -m pip install --upgrade pip
```

### Windows (PowerShell)

```powershell
# Comprueba que Python esté instalado
python --version
py -m pip --version

# Crea y abre la carpeta del proyecto
New-Item -ItemType Directory -Force "$HOME\certsena"
Set-Location "$HOME\certsena"

# Crea y activa un entorno virtual
py -m venv .venv
.\.venv\Scripts\Activate.ps1

# Actualiza pip
python -m pip install --upgrade pip
```

## Instalación de dependencias

Instala solamente las dependencias que realmente utilice tu versión del proyecto. Por ejemplo, si el código utiliza `httpx`:

```bash
python -m pip install httpx
```

Para guardar las dependencias instaladas en un archivo:

```bash
python -m pip freeze > requirements.txt
```

Para reinstalarlas posteriormente:

```bash
python -m pip install -r requirements.txt
```

## Configuración de Telegram

Configura Telegram únicamente para enviarte documentos propios o archivos cuyo envío esté autorizado.

### Crear un bot

1. Abre Telegram y busca `@BotFather`.
2. Envía `/newbot`.
3. Sigue las instrucciones para asignar nombre y usuario.
4. Guarda el token en un lugar seguro.

**No publiques el token** en GitHub, capturas, registros ni archivos compartidos.

### Obtener tu Chat ID

1. Abre tu bot y envíale `/start`.
2. Consulta el método `getUpdates` de la API oficial de Telegram usando tu token.
3. Identifica el campo `message.chat.id` correspondiente a tu conversación.

No compartas la URL que contiene el token. Si el token se expone, revócalo desde `@BotFather` y genera uno nuevo.

## Ejecución

Activa primero el entorno virtual.

Linux / macOS / Termux:

```bash
cd ~/certsena
source .venv/bin/activate
python --version
```

Windows:

```powershell
Set-Location "$HOME\certsena"
.\.venv\Scripts\Activate.ps1
python --version
```

Ejecuta el programa según el nombre real del archivo principal de tu proyecto. Por ejemplo:

```bash
python certsena.py
```

La ejecución debe respetar los controles del portal oficial y limitarse a operaciones autorizadas. No introduzcas listas de documentos de terceros ni automatices la evasión de mecanismos de verificación.

## Seguridad

- Añade archivos con tokens y credenciales a `.gitignore`.
- No guardes tokens directamente en el código fuente.
- No registres números de identificación, certificados ni tokens en logs.
- Limita el acceso al chat de Telegram de destino.
- Elimina de forma segura los documentos temporales cuando ya no sean necesarios.
- Si compartes el repositorio, utiliza datos ficticios en ejemplos y capturas.

Ejemplo de `.gitignore`:

```gitignore
.venv/
__pycache__/
*.py[cod]
.env
certsena.json
*.pdf
*.csv
```

## Solución de problemas

### `ModuleNotFoundError`

Activa el entorno virtual e instala la dependencia que indique el error:

```bash
python -m pip install NOMBRE_DEL_PAQUETE
```

### `python: command not found`

En algunas distribuciones el ejecutable se llama `python3`:

```bash
python3 --version
python3 -m pip --version
```

### Error de conexión

- Comprueba tu conexión a Internet.
- Verifica que el portal oficial esté disponible.
- Revisa si un proxy o firewall está bloqueando la conexión.
- No intentes eludir bloqueos o límites del servicio.

### Problemas con Telegram

- Verifica que el token siga vigente.
- Confirma que hayas iniciado la conversación con el bot mediante `/start`.
- Comprueba que el Chat ID corresponda al chat autorizado.
- Si el token se filtró, revócalo y crea uno nuevo.

## Derechos reservados

```text
CertSena by Orion
Copyright (c) 2026 Orion

Todos los derechos reservados.

Este proyecto se proporciona "tal cual", sin garantías de ningún tipo.
La redistribución, modificación o uso comercial debe contar con la
autorización correspondiente del titular de los derechos.

El usuario es responsable de cumplir la legislación aplicable,
las condiciones del portal oficial del SENA y las normas sobre
protección de datos personales.
```

## Canal de WhatsApp

Canal para novedades y publicaciones del proyecto:

https://whatsapp.com/channel/0029Vb9hDti0bIdec0f3l61M

## Aviso final

Este proyecto tiene fines educativos. Úsalo de forma responsable, con datos propios o autorizados y respetando los controles de seguridad del portal oficial.

Hecho con 🖤 por Orion.
