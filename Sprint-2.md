-fecha de inicio: 11/02 fecha fin 19/02
Actualización: fecha de fin 05/03

***

PROBLEMA: el 13/02 Se rompio la herramienta de trabajo(computadora)...
         El proyecto se pausara aproximadente 2 semanas

Solucion: La computadora se disponibilizo nuevamente el 26/03, retomamos el proyecto

## Temas pendientes para este sprint:

* Desarrollo de todas las clases para que cada vista cumpla su función
* Pruebas en el formulario de Registro
* Pruebas del Login
* Incorporar al menu opciones para realizar un CRUD con los datos de las cuentas
* Pruebas para insertar y ver el listado de los pedidos en curso
* Aplicar medidas de ciberseguridad

## Temas listos de este sprint:
-Se desarrollaron todas las clases para cada vista {Inicio-Main-Mispedidos-Mostrar-Proveedor-Registrar-Usuario- DaoUsuario(bd)}

-Se realizaron pruebas en el formulario de registro, logra conectarse y registrar nuevos datos en la bd con éxito(sin aplicar medidas de seguridad aun)

-Pruebas de login exitosas(Los usuarios registrados pueden ingresar el inicio, falta aplicar medidas de seguridad)

- Menú listo y funcional, se pueden editar las cuentas de los usuarios, el único dato que no se puede modificar es el mail con el que se registra)

- Los pedidos se registran correctamente y la vista de mostrar funciona perfectamente, agregar btn para actualizar o eliminar un pedido


## Temas que pasan al siguiente Sprint:
-Medidas de seguridad:
1. el usuario para registrarse se debe registrar unicamente con el mail de la empresa
 (ttt@empresa.com) Esto se debe validar a nivel front y a nivel bd(por ahora solo nivel front, abria que consultar en la tabla de la empresa a los mails 
 registrados y encaso de estar alli se autoriza al registro de la cuenta)
2. En login se deben limitar el numero de intentos fallidos al introducir el usuario y la contraseña.
3. Utilizar contraseñas seguras. (+8 caracteres, incluyendo Mayusc. y minusc., combinando letras y numeros)




