El archivo que define el workflow de GitHub Actions está ubicado en el directorio .github/workflows/python-tests.yml y describe los pasos para ejecutar las pruebas en cada pull request hacia la rama QA.

Estructura del Workflow
Trigger de Ejecución: El workflow se activa automáticamente cuando hay un pull request dirigido a la rama QA.

Entorno de Pruebas: El flujo se ejecuta en un runner con sistema operativo Ubuntu (la versión más reciente).

Pasos del Workflow:
1. Clonar el repositorio usando actions/checkout@v2.
1. Configurar Python usando actions/setup-python@v2, para especificar la versión de Python (en este caso 3.x).
1. Instalar las dependencias del proyecto utilizando el archivo requirements.txt.
1. Ejecutar las pruebas unitarias con el comando pytest.