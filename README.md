# Inventario y Ventas

Monorepo del sistema de gestión de inventario y ventas, estructurado con **Django** en el backend, **React + Vite + ESLint** en el frontend y documentación técnica en `docs/`.

## Estructura del proyecto

```text
Inventario-y-Ventas/
├── backend/                  # Proyecto Django y lógica de negocio
│   ├── config/               # Configuración principal (settings.py, urls.py, wsgi.py, asgi.py)
│   ├── inventario/           # App de inventario y ventas (models.py, views.py, admin.py, migrations/)
│   ├── env/                  # Entorno virtual local de Python (ignorado por Git)
│   ├── manage.py             # CLI de administración de Django
│   └── requirements.txt      # Dependencias de Python del backend
├── frontend/                 # Interfaz web con React, Vite y ESLint
│   ├── src/                  # Código fuente (components/, pages/, services/, assets/, App.jsx, main.jsx)
│   ├── node_modules/         # Dependencias instaladas de Node.js (ignorado por Git)
│   ├── index.html            # Plantilla HTML base
│   ├── package.json          # Scripts y dependencias del frontend
│   └── vite.config.js        # Configuración de Vite
├── docs/                     # Documentación y diagramas
│   └── der_inventario_ventas.drawio.png  # DER combinado editable en Draw.io y visible en GitHub
├── .gitignore                # Reglas de exclusión de archivos/carpetas (se aplica automáticamente al clonar)
└── README.md                 # Guía general del proyecto
```

### Cómo funciona cada carpeta principal

* **`backend/`:** Contiene el proyecto Django (`config/`) y la aplicación `inventario/`, donde se definen los modelos de datos (`models.py`), vistas/endpoints (`views.py`), migraciones (`migrations/`) y registros en el panel (`admin.py`). Cada integrante debe crear su propio entorno virtual `env/` e instalar `requirements.txt`.
* **`frontend/`:** Contiene la aplicación de React armada con Vite (`src/` y `package.json`), lista para desarrollarse y verificarse con ESLint. Cada integrante debe ejecutar `npm install` para descargar `node_modules/` en su máquina.
* **`docs/`:** Guarda la documentación del proyecto, incluyendo `der_inventario_ventas.drawio.png`, que combina la imagen visible en GitHub con los datos editables del diagrama.
* **`.gitignore`:** Ya está configurado en la raíz y se aplica automáticamente al clonar o trabajar con Git; evita que se suban carpetas pesadas o locales como `env/`, `node_modules/`, `__pycache__/` o archivos sensibles.

## Requisitos previos

* **Git**
* **Python 3** (con `pip` y soporte para `venv`)
* **Node.js** (con `npm`)
* **Visual Studio Code** (recomendado)
* **DBeaver** (opcional, útil para inspeccionar tablas y diseñar/consultar la base de datos)
* **PostgreSQL** (opcional si se desea usar Postgres en lugar del motor por defecto)

## Extensiones recomendadas para Visual Studio Code

No son obligatorias (depende de cómo trabaje cada persona), pero ayudan mucho en el día a día:

* **Draw.io Integration** (*Henning Dieterichs*): permite abrir, editar y guardar `docs/der_inventario_ventas.drawio.png` directamente dentro de VS Code sin salir del editor.
* **Python** y **Pylance** (*Microsoft*): autocompletado, tipado y soporte para trabajar en `backend/`.
* **ESLint** (*Microsoft*): resalta advertencias y errores de estilo/sintaxis en tiempo real dentro de `frontend/`.
* **Prettier - Code formatter** (opcional): ayuda a mantener un formato consistente en archivos JS/JSX/JSON/Markdown.
* **GitLens** (opcional): facilita revisar historial de commits, autorías y ramas dentro del editor.

## Instalación y puesta en marcha

### 1. Backend (Django)

1. Entrá a la carpeta `backend/` y creá el entorno virtual:
   ```bash
   cd backend
   python -m venv env
   ```
2. Activá el entorno virtual:
   * **Windows (Git Bash / MINGW64):**
```bash
source env/Scripts/activate
```
   * **Windows (PowerShell):**
```powershell
.\env\Scripts\Activate.ps1
```
   * **Linux / macOS:**
```bash
source env/bin/activate
```
3. Instalá las dependencias y levantá el servidor:
   ```bash
   pip install -r requirements.txt
   python manage.py migrate
   python manage.py runserver
   ```

### 2. Frontend (React + Vite + ESLint)

1. Desde la raíz del repositorio, entrá a `frontend/`, instalá dependencias y arrancá el servidor de desarrollo:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
2. Para ejecutar ESLint y revisar el código del frontend:
   ```bash
   npm run lint
   ```

## Base de datos y DER

* **Diagrama Entidad-Relación:** Se encuentra en `docs/der_inventario_ventas.drawio.png`. Se puede visualizar directo en GitHub o editar en VS Code con la extensión **Draw.io Integration**.
* **Conexión a PostgreSQL (opcional):** Por defecto Django puede arrancar con SQLite si aún no se configuró otro motor. Quienes quieran trabajar con **PostgreSQL** pueden instalar el adaptador correspondiente en su entorno virtual (por ejemplo `psycopg[binary]`, agregándolo a `requirements.txt` si se adopta para el equipo), crear la base en Postgres / DBeaver y actualizar el bloque `DATABASES` en `backend/config/settings.py` (evitando subir credenciales reales al repositorio).

## Ramas y flujo de trabajo en Git

La rama principal de integración del equipo es **`desarrollo`**. Ya se encuentran creadas las ramas iniciales de trabajo:

* `desarrollo` (integración del equipo)
* `feat/javier`
* `feat/pierre`
* `feat/dog`
* `feat/isa`
* *(Pendiente de crear al sumarse: rama para Juli / Julieta, por ejemplo `feat/juli`)*

### Cómo trabajar en tu rama

1. Actualizá `desarrollo` antes de empezar:
   ```bash
   git checkout desarrollo
   git pull origin desarrollo
   ```
2. Cambiá a tu rama asignada (o creá una nueva desde `desarrollo` si hace falta):
   ```bash
   git checkout feat/tu-rama
   git merge desarrollo
   ```
3. Hacé tus cambios, guardá commits claros y subilos a tu rama:
   ```bash
   git add .
   git commit -m "feat: describir brevemente el cambio"
   git push origin feat/tu-rama
   ```
4. Cuando tengas un avance listo para compartir o integrar, abrí un **Pull Request** hacia **`desarrollo`** en GitHub en lugar de hacer push directo a `desarrollo`.