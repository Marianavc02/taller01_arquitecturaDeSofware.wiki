# Entregable 

## Actividad 2 Revisión Autocritica 
**Usabilidad**

* Fortalezas: La interfaz es clara y ordenada gracias a Bootstrap, y los formularios de registro y login son fáciles de usar.

* Debilidades: Falta un feedback más visual para los usuarios, por ejemplo, notificaciones tipo “toast” cuando se agrega o elimina un usuario.

* Posibles aplicaciones de inversión de dependencias: Ahora mismo las vistas dependen directamente de los modelos como Computer o User. Si creamos un repositorio o un servicio intermedio, las vistas solo hablarían con la interfaz, no con el modelo concreto. Así, cambios en la lógica de datos no afectarían la interfaz.

**Compatibilidad**

* Fortalezas: Funciona bien en navegadores modernos como Chrome, Edge y Firefox.

* Debilidades: No existe una app dedicada responsive, pero la interfaz web sí se adapta a distintos tamaños de pantalla.

* Posibles aplicaciones de inversión de dependencias: Las vistas dependen mucho del ORM de Django. Si usamos interfaces y repositorios, podríamos cambiar de SQLite a PostgreSQL o usar una API externa sin tener que modificar las vistas.

**Rendimiento**

* Fortalezas: La base de datos es ligera, las consultas son simples y las páginas cargan rápido.

* Debilidades: Manejar imágenes en /media puede saturar el sistema, y falta optimizar CSS y JS.

* Posibles aplicaciones de inversión de dependencias: Actualmente las vistas hacen cosas como Computer.objects.all() directamente. Con un repositorio que implemente caching o consultas optimizadas, podríamos mejorar el rendimiento sin tocar la vista.

**Seguridad**

* Fortalezas: Se usan @login_required y roles (es_admin) para separar usuarios autorizados de no autorizados.

* Debilidades: Falta cifrado de datos sensibles, control más fino de permisos y validación más estricta en formularios.

* Posibles aplicaciones de inversión de dependencias: La validación de usuarios está en la vista. Si creamos un servicio de seguridad que gestione los roles y permisos, podríamos cambiar las reglas sin modificar todas las vistas.


## Actividad 3 Inversión de dependencias 

**Clase seleccionada: Computer**

**Cambios**

Creacion repositories.py

![repositories](https://github.com/user-attachments/assets/693b8cbf-609b-4dba-985a-17a0aeacfafd)


Dentro de  este se puso el siguiente fragmento de codigo 

![codigorepositories](https://github.com/user-attachments/assets/bc1476bb-e1af-4504-8a26-5e18f3e4fbcc)


Y en las views se reemplazo este fragmento de codigo 

<img width="469" height="63" alt="views antes" src="https://github.com/user-attachments/assets/959d8713-b660-4bcb-abfe-59473dd07756" />


por el siguiente 

![Vista despues](https://github.com/user-attachments/assets/8bc0806c-b8d2-4179-96de-0da3c3f74012)


**Justificación**

Al aplicar esta inversión de dependencias, si llegamos a cambiar el ORM, la API externa o el sistema de caché, solo tenemos que tocar el repositorio creado. Las vistas y el resto de la app siguen funcionando igual, porque no dependen de la implementación concreta, sino de la interfaz.

## Actividad 4 Aplicación de patrón de diseño Python

**Patrón Seleccionado: Factory Pattern.**

**Cambios:**

En la app administration se creó el archivo factories.py 


![Factories](https://github.com/user-attachments/assets/6ae36c28-bb2b-4178-999b-8b7a62779491)

Con el siguiente codigo en su interior:

![factoriescodigo](https://github.com/user-attachments/assets/7e466c47-b28d-45f5-b206-0777b1ea8824)

Tambien se modificó este fragmento de la vista 

![alertAntes](https://github.com/user-attachments/assets/9c59acd4-3252-40c9-ad66-ea508c88c01d)

Por esto 


![AlertsDespues](https://github.com/user-attachments/assets/2abe106f-f59e-4937-b3d0-e3da8592e550)

**Justificación**

En el desarrollo de SafeDesk se identificó que las alertas del sistema pueden tener diferentes tipos, como alertas por intrusión, desconexión o movimiento. Si cada tipo de alerta se manejara directamente en las vistas con condicionales, el código se volvería difícil de mantener y extender, ya que cada vez que se agregara un nuevo tipo de alerta sería necesario modificar la lógica de varias funciones.

Por esta razón, se decidió aplicar el patrón de diseño Factory, que permite centralizar la creación de alertas en una sola clase encargada de producir el objeto adecuado según el tipo solicitado. De esta manera, las vistas solo necesitan pedirle a la fábrica una alerta del tipo requerido, sin preocuparse por cómo se construye internamente.

El uso del patrón Factory mejora la organización y la mantenibilidad del código, ya que al momento de añadir un nuevo tipo de alerta solo se modifica la fábrica y no el resto del sistema. Además, reduce el acoplamiento entre las vistas y los modelos, facilitando la escalabilidad del proyecto en el futuro.

## Actividad 5 Aplicación de patrón de Diseño Django
**Patron seleccionado: Normalización de modelos**

**Cambios:**

Este era el User Models antes 

![ModelsAntes](https://github.com/user-attachments/assets/303b163f-d799-4590-b780-42d255b456e6)

Se modifcó y quedó de la siguiente forma 

![ModelsDespues](https://github.com/user-attachments/assets/66fa557e-6c81-450a-82e6-c8f04f982e45)

También se realizaron cambios en el ComputerForms, el cual natyes estaba así 

![ComputerformsAntes](https://github.com/user-attachments/assets/3199a57a-cbad-4ae4-868b-95fe28564f43)

Y se modificó a esto

![ComputerFormsDespues](https://github.com/user-attachments/assets/1bb33501-0111-41d3-bf65-6c5b4a561c05)

**Justificación:**

Al normalizar el modelo, el campo purchase_date ahora se muestra con un calendario propio del navegador, así los usuarios pueden seleccionar la fecha fácilmente en lugar de escribirla manualmente. Esto disminuye la aparición de errores ya que no se debe ingresar la fecha manualmente, cada navegador muestra su calendario y siempre será una fecha válida, la interfaz será más amigable con el usuario y garantizamos que la fecha se guarde en la base de datos con el formato correcto. 

## Bono 

**Cambios en el código**

Administration models antes 

![MODEL ANTES](https://github.com/user-attachments/assets/df91cf96-f534-41f7-b14b-5f24db87ff72)

Administration models ahora:

![MODEL ACTUAL](https://github.com/user-attachments/assets/94ae620f-3fb2-450a-8cc1-31bf6524e643)

Se implementa el patrón Observer

El Observer se aplica con signals de Django (post_save, post_delete).

Creación del archivo observers.py

![OBSERVERS](https://github.com/user-attachments/assets/58cfddfd-1369-42f3-9c70-5e5825baa85d)

Con el siguiente contenido

![PBSER](https://github.com/user-attachments/assets/11851d86-2a28-4b24-8191-1fc6a8fb969f)

Administrations Apps Antes 

![admin apps antes](https://github.com/user-attachments/assets/8d482417-097a-4d86-8d4c-fd8dd2cf2230)

Administration Apps ahora:


![WhatsApp Image 2025-09-29 at 8 22 41 PM](https://github.com/user-attachments/assets/3b453d9a-884f-4d73-9353-35e69674c071)

Se añade el siguiente codigo a Administrations views

![WhatsApp Image 2025-09-29 at 8 25 09 PM](https://github.com/user-attachments/assets/9bd3b51f-ba63-4120-b41e-ac7affb7a0f7)

Creamos el template computer_logs.html con el siguiente codigo en su interior 

![WhatsApp Image 2025-09-29 at 8 26 04 PM](https://github.com/user-attachments/assets/32c1c571-03bf-460d-84f2-088f91a960a9)

Finalmente se añadio urls.py a administration 

**Justificación**

Para el bonus decidimos implementar un sistema de logs para registrar qué acciones se hacen sobre las computadoras, cuándo y en cuál equipo. Esto permite tener un historial claro y asignar responsabilidades si pasa algo importante, como borrar o modificar un recurso.

Para lograrlo usamos el patrón Observer con signals en Django, de manera que cada vez que ocurre una acción en una computadora, automáticamente se genera el registro en los logs sin tener que repetir código. Además, los administradores pueden consultar esos registros fácilmente desde la parte de administración.

Con estas modificaciones logramos seguridad en transparencia el sistema con ayuda del patron observer


