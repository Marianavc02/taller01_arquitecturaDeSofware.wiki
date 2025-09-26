# Cambios realizados en el codigo 
## Actividad 3

Clase seleccionada: Computer 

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

## Actividad 4 

Patrón Seleccionado: Factory Pattern.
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

## Actividad 5
Patron seleccionado: Normalización de modelos 
 Cambios:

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
