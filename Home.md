# Detalle Taller 1
Este post presenta las aclaraciones y detalle en el desarrollo del Taller 1

#### F1: Agregue el código necesario para inyectar datos en el primer reload del cliente (provenientes del API mencionado anteriormente). Recuerde diferenciar el primer reload al resto.

Con la ayuda de IndexedDB se crea la inyección de datos para la primera carga del cliente.
![´código ejecución](images/f1.PNG)

#### F2: Cada vez que el usuario agrega una nueva estación, esta debe ser guardada.

Se modifica el código del Event Listener butAddCity para insertar en la bd creada el nuevo registro
![´código ejecución](images/f2.PNG)

#### F3: Cree y utilice un ServiceWorker para guardar en el cache la App Shell.

Se crea el service worker tal como se presenta en el taller de Google de la parte 1
![´código ejecución](images/f3.PNG)

#### F4: Utilice el ServiceWorker para guardar en cache los datos de los horarios de cada estación.

A través del Event Listener 'fecth', se guardan en caché los datos
![´código ejecución](images/f4.PNG)

#### F5: Realice las modificaciones necesarias para integrar nativamente las aplicaciones a Android y iOS.

Se crea el web manifest que será soportado por Android.
![´código ejecución](images/f5-1.PNG)

Se insertan en el index.html los meta'tags necesarios para ser soportados por IOS
![´código ejecución](images/f5-2.PNG)

#### F6: Despliegue su aplicación en Firebase tal como hizo en la parte 1 en el tutorial de Google.

Se despliega la app en Firebase
![´código ejecución](images/f6.PNG)

### Lighthouse

A continuación se presenta el reporte de Lighthouse de la aplicación luego de aplicar los cambios mencionados anteriormente:

![´código ejecución](images/lighthouse1.PNG)
![´código ejecución](images/lighthouse2.PNG)