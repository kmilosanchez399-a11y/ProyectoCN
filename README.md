# Proyecto E-commerce Serverless en Azure

## Planteamiento del problema y Pregunta problema
Las arquitecturas monolíticas tradicionales enfrentan retos significativos de escalabilidad, disponibilidad y costos operativos, especialmente en aplicaciones de e-commerce que experimentan picos de tráfico impredecibles (por ejemplo, en Black Friday o Cyber Monday).

**Pregunta problema:** ¿Cómo diseñar y desplegar una plataforma de comercio electrónico que escale automáticamente según la demanda, minimice los costos de infraestructura inactiva y asegure despliegues rápidos, seguros y confiables?

## Metodología DevOps / CI-CD utilizada
Para la construcción y mantenimiento de este proyecto se emplea una metodología DevOps con un enfoque "Infraestructura como Código" (IaC) y flujos de integración y despliegue continuo (CI/CD):
- **IaC con Azure Bicep:** Permite definir de manera declarativa los recursos en la nube de Azure, asegurando repetibilidad, consistencia en los entornos y versionado de la infraestructura.
- **CI/CD con GitHub Actions:**
  - **Integración Continua (CI):** Ante cada cambio en la rama `main` o en un Pull Request, se realizan validaciones sintácticas del código (Node.js) para detectar errores tempranos y garantizar la calidad mínima del código.
  - **Despliegue Continuo (CD):** Tras superar la etapa de pruebas en la rama `main`, el pipeline despliega automáticamente la infraestructura con Bicep y empaqueta/sube el código fuente a Azure Functions.

## Arquitectura propuesta en Azure
El sistema se compone de los siguientes servicios administrados en modelo de pago por uso (Serverless):
1. **Azure API Management:** Funciona como Gateway público, ofreciendo una capa de abstracción, seguridad (rate limiting, policies) y ruteo hacia los servicios backend subyacentes.
2. **Azure Functions (Node.js):** Contiene la lógica de negocio (backend). Implementa un handler Serverless que procesa el JSON del pedido, validando campos requeridos (`id`, `cliente` y `monto`). Escala automáticamente a cero y factura solo por el tiempo y memoria en uso.
3. **Azure Cosmos DB:** Base de datos NoSQL altamente disponible y de baja latencia diseñada para almacenar y consultar la información de los pedidos procesados de manera escalable.

## Instrucciones paso a paso

### Ejecutar el proyecto de forma local
1. **Prerrequisitos:**
   - [Node.js](https://nodejs.org/) (v18+) instalado.
   - [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local) instalado.
2. Clona el repositorio en tu máquina local.
3. Crea un archivo llamado `local.settings.json` en la raíz del proyecto (este archivo es ignorado por git) con la configuración básica:
   ```json
   {
     "IsEncrypted": false,
     "Values": {
       "FUNCTIONS_WORKER_RUNTIME": "node",
       "AzureWebJobsStorage": "UseDevelopmentStorage=true"
     }
   }
   ```
4. Abre una terminal en la raíz del proyecto y ejecuta el servidor local de funciones:
   ```bash
   func start
   ```
5. Realiza una petición POST al endpoint local (por defecto `http://localhost:7071/api/ProcessOrder` o el que corresponda a tu function) con el siguiente payload de prueba en JSON:
   ```json
   {
       "id": "1234",
       "cliente": "Juan Perez",
       "monto": 99.99
   }
   ```

### Desplegar en producción
1. Ve a los **Settings > Secrets and variables > Actions** de tu repositorio en GitHub y configura los siguientes secretos:
   - `AZURE_CREDENTIALS`: Un JSON con las credenciales de un Service Principal de Azure (RBAC) con permisos de Contributor sobre el Resource Group.
   - `AZURE_SUBSCRIPTION`: El ID de tu suscripción de Azure.
   - `AZURE_RG`: El nombre del Resource Group de destino donde se desplegará.
   - `AZURE_FUNCTIONAPP_PUBLISH_PROFILE`: El perfil de publicación de la Azure Function (puedes obtenerlo tras el primer despliegue o crearlo previamente).
2. Haz un commit de tus cambios y súbelos (push) a la rama `main`.
3. GitHub Actions disparará automáticamente el flujo definido en `.github/workflows/deploy.yml`. Validará el código fuente y, si todo está bien, desplegará la infraestructura mediante Bicep y posteriormente el código de tu Function.
