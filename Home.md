# Cambios realizados en el codigo 

Clase seleccionada: Computer 

**Cambios **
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