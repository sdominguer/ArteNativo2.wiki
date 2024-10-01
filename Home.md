Welcome to the ArteNativo wiki!

# 1. Logo Equipo
![image](https://github.com/user-attachments/assets/6015cd1f-3007-4b2a-88f8-1f53385dd611)

# 2. Modelo verbal definitivo
### Descripción del Proyecto:

Nuestro proyecto consiste en desarrollar una tienda de comercio electrónico especializada en la venta de artículos de arte y artesanías de la rica y diversa cultura colombiana. La plataforma ofrece una experiencia de compra única, permitiendo a los usuarios no solo adquirir productos artesanales auténticos, sino también conocer la historia y el significado detrás de cada pieza. Además, se integra una funcionalidad adicional de subastas en tiempo real, donde los usuarios pueden participar en la puja por artículos únicos y valiosos.

### Alcance del Proyecto:

El proyecto abarca el desarrollo de una plataforma digital completa que incluye varias funcionalidades clave:

   * Compra en Línea: Los usuarios pueden explorar y adquirir una amplia gama de productos artesanales, con opciones de búsqueda avanzada y un carrito de compras integrado con múltiples métodos de pago.

   * Gestión de Cuenta: La plataforma permite la creación y gestión de cuentas de usuario, facilitando la personalización de la experiencia de compra mediante listas de deseos, almacenamiento de información personal, y un historial detallado de pedidos.

   * Subasta en Tiempo Real: Esta funcionalidad permite a los usuarios participar en subastas dinámicas con actualizaciones en tiempo real, donde los productos más exclusivos y valiosos son vendidos al mejor postor. Las subastas finalizan automáticamente, notificando a 
   los ganadores de manera inmediata.

### Actores Involucrados:

   * Usuarios Finales: Personas interesadas en comprar productos artesanales o participar en subastas. Esto incluye tanto a compradores locales como internacionales que buscan productos auténticos colombianos.

   * Artesanos y Creadores Locales: Los productores de las artesanías, quienes se benefician de la visibilidad y las ventas a través de la plataforma.

   * Administradores de la Plataforma: Personal encargado de gestionar el catálogo de productos, manejar las subastas y proporcionar soporte a los usuarios.

   * Entidades de Pago: Proveedores de servicios de pago que facilitan las transacciones dentro de la plataforma.

### Beneficio de la Propuesta:

La propuesta tiene como objetivo facilitar la visibilidad y accesibilidad a las artesanías colombianas, ayudando a preservar y difundir la cultura nacional. La plataforma no solo ofrece a los usuarios la oportunidad de adquirir productos auténticos y de alta calidad, sino que también crea un puente entre los artesanos y un mercado más amplio, potenciando sus oportunidades económicas y permitiendo que sus historias sean conocidas a nivel global. La funcionalidad de subastas en tiempo real añade una capa adicional de emoción y exclusividad, atrayendo a un público más diverso y motivado. En última instancia, el proyecto busca contribuir al fortalecimiento y la preservación de las tradiciones culturales colombianas, mientras se proporciona una plataforma moderna y accesible para el comercio de productos artesanales.


# 3. Diagrama de clases
![image](https://github.com/user-attachments/assets/d7a8a790-963e-4eef-be43-422eb35696b9)


# 4. Diagrama de arquitectura

![Untitled Diagram-1](https://github.com/user-attachments/assets/5fb36282-31b1-4862-a4bb-5f36242e2d2e)

# 5. Implementación

## Guía Seleccionada

Para este proyecto, hemos seleccionado la guía de estilo de código de **PEP 8** para Python, que es ampliamente reconocida y utilizada en la comunidad de desarrollo de Python.

## Cómo Usar la Guía de Estilo PEP 8 en el Proyecto

### 1. Convenciones de Nombres
- **Nombres de Clases:** Usa `CamelCase` según lo recomendado por PEP 8. Ejemplo: `MiClase`.
- **Nombres de Métodos y Funciones:** Usa `snake_case`. Ejemplo: `mi_funcion`.
- **Nombres de Variables:** Usa `snake_case`. Ejemplo: `mi_variable`.
- **Constantes:** Usa `UPPER_CASE` para constantes. Ejemplo: `MI_CONSTANTE`.

### 2. Formato del Código
- **Indentación:** Usa 4 espacios para la indentación, sin tabulaciones.
- **Longitud de Línea:** Limita las líneas a un máximo de 79 caracteres, como recomienda PEP 8.
- **Espacios en Blanco:** Sigue las recomendaciones de PEP 8 para el uso de espacios alrededor de operadores, después de comas y alrededor de paréntesis.
  
### 3. Comentarios y Documentación
- **Comentarios:** Escribe comentarios claros y concisos. Usa comentarios en línea (`#`) para explicar secciones del código y docstrings (`"""` `"""`) para documentar clases y métodos.
- **Documentación:** Cada módulo, clase y función debe estar bien documentada con un docstring que explique su propósito y comportamiento.

### 4. Importaciones
- **Orden de Importaciones:** Las importaciones deben estar al inicio del archivo, organizadas en tres grupos: bibliotecas estándar, bibliotecas de terceros, y módulos locales.
  
### 5. Uso de Librerías de Python
- **Estandarización:** Siempre que sea posible, utiliza las librerías estándar de Python. Cuando se requieran bibliotecas de terceros, asegúrate de que estén bien documentadas y mantenidas.

### 6. Mantenimiento de Código
- **Refactorización:** Mantén el código limpio y revisa regularmente para refactorizar partes que se vuelvan complejas o difíciles de entender.
- **Pruebas:** Sigue las mejores prácticas de pruebas unitarias y asegúrate de que cada pieza de código esté cubierta por pruebas.

### 7. Integración en el Proyecto
- **Revisión de Código:** Antes de integrar nuevo código, asegúrate de que sigue la guía de estilo PEP 8. Las revisiones de código son fundamentales para mantener la calidad y consistencia.
- **Herramientas:** Puedes utilizar herramientas como `flake8` o `pylint` para verificar automáticamente que el código sigue las recomendaciones de PEP 

## Reglas de Programación

Estas son las reglas esenciales de programación que deben seguirse en este proyecto Django. Las reglas están organizadas por categorías para garantizar un desarrollo consistente y mantener la calidad del código.

### 1. Reglas para Controladores
- **Asociación de Rutas:** Toda ruta debe estar asociada a una vista (View). Asegúrate de que cada ruta en `urls.py` esté claramente mapeada a una vista específica.
- **Nombres Descriptivos:** Usa nombres descriptivos para las vistas y funciones de los controladores que reflejen claramente su propósito.

### 2. Reglas para Modelos
- **Método `__str__`:** Cada modelo debe tener un método `__str__` que devuelva una representación legible del objeto. Esto es útil para la administración y debugging.
- **Uso de Migraciones:** Usa migraciones para gestionar cambios en la estructura de la base de datos. Asegúrate de crear y aplicar migraciones después de cada cambio en los modelos.
- **Validación de Datos:** Implementa validaciones de datos en los modelos siempre que sea posible, usando el sistema de validación de Django para mantener la integridad de los datos.

### 3. Reglas para Vistas
- **Extensión de `base.html`:** Todas las vistas deben extender de `base.html` para mantener una estructura de plantilla consistente en toda la aplicación.
- **Simplicidad de Vistas:** Mantén las vistas lo más simples posible. La lógica compleja debe ser delegada a los modelos o formularios.
- **Uso de Vistas Basadas en Clases:** Para vistas más complejas, usa vistas basadas en clases (Class-Based Views) para una mayor modularidad y reutilización de código.

### 4. Reglas para Rutas
- **Nombres Claros:** Usa nombres claros y descriptivos para las rutas. Los nombres de las rutas deben ser auto-explicativos y reflejar la acción o el recurso asociado.
- **Evitar Anidaciones Profundas:** Mantén la estructura de URLs lo más plana posible para evitar rutas anidadas profundamente, lo que facilita la navegación y la gestión de rutas.

### 5. Reglas para Templates
- **Uso Exclusivo de HTML:** Todos los templates deben ser archivos HTML. Asegúrate de que los templates sean válidos y bien formateados.
- **Lógica en Templates:** Evita la lógica compleja en los templates. La lógica de negocio debe residir en las vistas o modelos. Usa filtros y etiquetas personalizadas para encapsular la lógica reutilizable en los templates.
- **Uso de Bloques:** Usa bloques en `base.html` y otras plantillas para definir áreas de contenido reutilizables y personalizables en diferentes páginas.

### 6. Reglas Generales
- **Revisión de Código:** Todo el código debe ser revisado mediante `pull requests` antes de ser integrado en la rama principal. Esto garantiza que el código cumple con las reglas establecidas.
- **Documentación y Comentarios:** Sigue la guía de estilo de programación y proporciona documentación y comentarios claros para facilitar la comprensión y mantenimiento del código.
- **Herramientas de Calidad:** Utiliza herramientas como `flake8` o `pylint` para verificar automáticamente la calidad del código y asegurar que cumple con las convenciones y reglas definidas.

## Enlaces a Otras Páginas
- [Funcionalidades-interesantes](Funcionalidades-interesantes)
- [Pantallazos](Pantallazos)


