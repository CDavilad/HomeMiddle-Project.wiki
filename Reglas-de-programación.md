## Reglas para modelos

* Todos los modelos deben seguir el estándar de nombres en singular y en mayúscula, por ejemplo: Producto en lugar de Productos.
* Usa campos explícitos en lugar de null=True o blank=True cuando sea posible para mejorar la claridad del modelo.
* Evita el uso excesivo de campos ManyToManyField y prefiere relaciones ForeignKey o OneToOneField cuando sea apropiado.

***
## Reglas para Vistas

* Las vistas deben ser funciones o clases de vista basadas en Django, siguiendo el principio de "una vista, una responsabilidad".
* Utiliza decoradores para gestionar la autenticación, permisos y otras lógicas relacionadas con la vista.
* Usa nombres de funciones y clases de vista descriptivos, por ejemplo, def detalle_producto(request, producto_id) en lugar de def view(request, pk).
* No importar elementos que no se están utilizando

***
## Reglas para Rutas

* Cada ruta en el archivo de urls.py debe estar asociada a una vista específica.
* Organiza tus rutas de manera jerárquica y coherente para facilitar la gestión y mantenimiento del proyecto.

***
## Reglas para Templates

* Todos los templates deben ser archivos HTML válidos.
* Utiliza plantillas base (base.html) para evitar duplicación de código HTML y mantener un aspecto coherente en todo el sitio.
* Separa la lógica de presentación de la lógica de negocio en los templates. Evita incluir lógica compleja en las plantillas.

***
## Reglas Generales

* Documenta tu código de manera clara y coherente utilizando comentarios.
* Realiza pruebas unitarias para cada componente del proyecto, incluyendo modelos, vistas y formularios.
* Realiza revisiones de código periódicas para asegurarte de que todos los miembros del equipo sigan las reglas y directrices de programación establecidas en el proyecto Django.