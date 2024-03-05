
fecha de inicio: 29/01 fecha fin: 10/2


## Temas relevantes para este sprint:

- Crear bd
- Conectar bd al proyecto
- Crear todas las activitys
- Darle funcionabilidad a las activitys (crear clases necesarias)
- Estructurar las vistas
- Incorporar el menu


## Retrospective:
* Base de datos definida, contara con 2 tablas las cuales registraran la informacion de usuarios y pedidos
* Activtys definidas {Login, Registro, Inicio, Editar cuenta, Mostrar pedidos} 
* Problema para visualizar el menu: No se podia ver el menu, el togle bottom especificamente debido a que estabamos usando un tema que especificamente anulaba el menú, al identificar este obstruccion se cambio el andorid manifest y se soluciono eliginedo otro theme...
linea de la solucion: android:theme="@style/Theme.AppCompat.Light.DarkActionBar"