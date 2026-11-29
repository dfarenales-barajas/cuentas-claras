# CuentasClaras – Control de cartera para tiendas

**Autor del desarrollo y adaptación:** Daniel Felipe Arenales Barajas  
**Proyecto académico:** Universidad Nacional Abierta y a Distancia (UNAD)

## Descripción
CuentasClaras es un prototipo web adaptable para apoyar el control de clientes, ventas a crédito (fiados), abonos y saldos pendientes en una tienda comercial. La interfaz fue reconstruida y adaptada como una versión independiente para publicación estática.

## Funcionalidades
- Panel de resumen con cartera pendiente, clientes y abonos.
- Registro y búsqueda de clientes.
- Definición de cupo máximo de crédito.
- Registro de fiados y abonos con validaciones.
- Prevención de documentos duplicados y de abonos superiores a la deuda.
- Historial por cliente y listado general de movimientos.
- Exportación de movimientos a CSV.
- Diseño adaptable a computadores, tabletas y móviles.

## Tecnologías
HTML5, CSS3 y JavaScript (ES6). No requiere instalación de dependencias ni servidor backend para ejecutar la demostración.

## Ejecución local
Abre `index.html` en un navegador moderno. Para probarlo como sitio, también puedes ejecutar un servidor estático local desde esta carpeta, por ejemplo `python -m http.server 8000`, y visitar `http://localhost:8000`.

## Publicación en GitHub Pages
1. Crea un repositorio nuevo en GitHub, por ejemplo `cuentasclaras-daniel`.
2. Sube `index.html`, `styles.css`, `app.js` y este `README.md` a la raíz del repositorio.
3. En el repositorio abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages genere la dirección pública del sitio.

## Alcance y limitaciones
Esta entrega es un prototipo frontend para demostración académica. Los datos se almacenan en `localStorage` del navegador utilizado: no se sincronizan entre dispositivos, no hay cuentas reales ni autenticación de usuarios, y borrar los datos del navegador puede eliminarlos. No debe utilizarse para administrar información personal o financiera real. Para un despliegue productivo se requiere un backend, una base de datos, autenticación y controles de seguridad.

## Base de trabajo y adaptación
El proyecto se elaboró tomando como referencia la estructura y el propósito funcional del repositorio de CuentasClaras compartido para la actividad. La interfaz y la lógica de esta versión estática se reescribieron y adaptaron para que pueda ejecutarse en GitHub Pages, que no ejecuta aplicaciones Java/Spring Boot ni bases de datos PostgreSQL.
