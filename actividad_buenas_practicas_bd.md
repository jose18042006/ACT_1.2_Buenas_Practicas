## Parte 1
Organización y nomenclatura
# Analice los siguientes nombres:
tabla1 · datosx · clientes2026 · user1 · prueba · indice1

Para cada uno:
• Indique qué problema presenta.
• Proponga un nombre más descriptivo.
• Explique brevemente por qué el nuevo nombre es mejor

## Respuesta

1- Los nomnbres no presentan un orden y son dificiles de comprender.

2- un nombre mas descriptivo por ejemplo tabla1, ya que nos falta informacion
 seria algo como esto: tbl_nombre_tabla, datos_nombre_tabla, tbl_clientes, tbl_users, tbl_prueba, idx_nombre.

3- El nuevo nombre es mejor debido a que explica y descrive mejor a lo que hace la tabla, si tenemos tbl_clientes y sabemos que
es una TABLA de CLIENTES, haciendo que no se confunda por ejemplo con indices, sequencias y etc.

## Parte 2

Estrategia de respaldo
# Actualmente TecnoStore realiza respaldos ocasionales y los almacena en el mismo servidor.
Proponga una estrategia básica indicando:
• ¿Cada cuánto realizaría un respaldo?
• ¿Dónde almacenaría los respaldos?
• ¿Cómo identificaría cada archivo?
• ¿Por qué sería importante probar periódicamente la restauración?

## Respuesta

1- Los respaldos los realizaria cada 30m o 1hr dependiendo el trabajo hecho y tambien terminando el dia de trabajo.

2- Los respaldos los almacenaria en un lugar o servidor aparte del original evitando que cuando el servidor original
se caiga por cualquier motivo, pueda obtener los respaldos sin ningun problema.

3- Para poder identificarlo, lo mejor seria que cada vez que se almacene un respaldo venga con una descripcion
tal como la fecha y hora, donde se guardo y que hay dentro de esto, asi cuando tengamos que buscarlo sea mas facil
y tambien saber que contiene este respaldo.

4- La importancia de probar la restauracion creo yo que es para probar que nuestros respaldos esten bien
guarados, que no tengan errores, y que se puedan montar de manera facil.

## Parte 3

Registro de cambios
# Un administrador creó un nuevo usuario para que el equipo de ventas pueda consultar información.

## Respuesta

-- Campo --                               Información

Fecha y hora:                          17/08/2026  14:20

Responsable:                             usuario_admin

Cambio realizado:                     Se realizo una modificacion a la tabla tbl_productos.

Script/comando utilizado:             UPDATE tbl_productos SET precio = 7990 WHERE id_producto = 101;

Motivo del cambio:                    Se modifico el precio de un producto por las rebajas de verano.

## Parte 4

Situación final
Un desarrollador informa:
# “Necesito modificar una tabla de producción ahora mismo. Es un cambio pequeño, así que no
# creo que sea necesario hacer respaldo ni registrarlo.”
Responda:
• ¿Autorizaría el procedimiento?
• ¿Qué debería realizar antes del cambio?
• ¿Qué debería registrar después?
• Justifique brevemente su decisión.

## Respuesta

1- No lo autorizaria ya que si realiza este cambio sea pequeño o grande, llegara a dejar de funcionar algo, habria que
revisar el script ejecutado de la persona, ademas tambien debemos respetar la organizacion y estandares de la empresa.

2- Deberia realizar un registro de cambios conteniendo el que, quien, cuando y porque este cambio.

3- Despues deberia subir estos cambios a donde la empresa los guarde pudiendo ser en google sheetso github.

4- Esta decision la tomo ya que respetamos los estandares de la empresa y la etica, evitando problemas con jefes
o tambien evitando errores haciendo que nos retrasemos como empresa, tambien ayudamos al equipo a entender mas
facil si llegara a ver algun error agilizando el trabajo.