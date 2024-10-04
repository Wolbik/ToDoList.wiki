Este documento describe el proceso de Integración Continua (CI) y Despliegue Continuo (CD) implementado en el proyecto **To-Do List** utilizando GitHub Actions. El objetivo es asegurar que todas las pruebas sean ejecutadas automáticamente cada vez que se realice un _pull request_ hacia la rama `QA` y manejar correctamente los fallos antes de fusionar cambios al código principal.

---

## Configuración del Workflow de GitHub Actions

El archivo que define el workflow de GitHub Actions está ubicado en el directorio `.github/workflows/python-tests.yml` y describe los pasos para ejecutar las pruebas en cada _pull request_ hacia la rama `QA`.

### Estructura del Workflow

- **Trigger de Ejecución**: 
  El workflow se activa automáticamente cuando hay un _pull request_ dirigido a la rama `QA`.
  
- **Entorno de Pruebas**: 
  El flujo se ejecuta en un _runner_ con sistema operativo Ubuntu (la versión más reciente).
  
- **Pasos del Workflow**:
  1. **Clonar el repositorio** usando `actions/checkout@v2`.
  2. **Configurar Python** usando `actions/setup-python@v2`, para especificar la versión de Python (en este caso `3.x`).
  3. **Instalar las dependencias** del proyecto utilizando el archivo `requirements.txt`.
  4. **Ejecutar las pruebas unitarias** con el comando `pytest`.

### Archivo del Workflow - `.github/workflows/python-tests.yml`

```yaml
name: Python Test Suite

on:
  pull_request:
    branches:
      - QA

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
    - name: Check out repository
      uses: actions/checkout@v2

    - name: Set up Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.x'

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt

    - name: Run Tests
      run: |
        pytest
      continue-on-error: false
```

## Explicación de los pasos:

- **Check out repository**: Clona el repositorio para que los archivos de código estén disponibles en el runner.

- **Set up Python**: Configura el entorno Python en la versión especificada (3.x).

- **Install dependencies**: Instala las dependencias del proyecto que están listadas en el archivo requirements.txt.

- **Run Tests**: Ejecuta el conjunto de pruebas utilizando pytest. Si alguna prueba falla, el workflow también falla y no se permitirá fusionar el pull request hasta que las pruebas pasen.

## Manejo de Fallos:
* Si alguna de las pruebas falla, el workflow será marcado como fallido. En la pestaña de "Actions" del repositorio, se puede ver el registro detallado de los errores.
* Condición de éxito: El workflow solo se considerará exitoso cuando todas las pruebas pasen correctamente.