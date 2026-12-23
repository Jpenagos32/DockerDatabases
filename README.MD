# Bases de datos para docker con docker compose

- [Notas Aclaratorias (Importante)](#notas-aclaratorias)
- [Corriendo Bases de datos con docker](#corriendo-bases-de-datos-con-docker)
- [Directorio Postgres](#directorio-postgres)
- [Directorio MySQL](#directorio-mysql)
- [Directorio OracleDatabase](#directorio-oracledatabase)

## Notas Aclaratorias (Importante)

Las bases de datos presentes en este repositorio son unicamente para uso en ambiente de desarrollo, por ningun motivo deben ser usadas en producción

## Corriendo bases de datos con docker

1. Es necesario tener instalado docker desktop, o docker cli y debe estár corriendo el servicio de docker

2. Dirigirse hacia la carpeta donde se encuentra el `docker-compose.yml` de la base de datos que necesite

3. En dicha carpeta abrir una terminal

4. Ejecutar el `comando docker compose up` (opcionalmente se puede agregar la etiqueta `-d` para que se ejecute en modo detach, la terminal utilizada para correr el `docker-compose.yml` no se debe cerrar si no se utiliza la etiqueta `-d`)

5. Probar la conexión a la base de datos desde la terminar o desde la aplicacion gráfica del RDBMS de nuestra preferencia (La contraseña para cualquiera de las bases de datos será `root`)

6. La base de datos ya se encuentra lista para ser utilizada

## Detener contenedores docker desde la terminal

Para poder detener un contenedor que se encuentre corriendo (y liberar memoria) dependerá de como se haya iniciado dicho contenedor.

### Detener el contenedor iniciado sin modo detach (bandera `-d`)

En la terminal en la que inició el contenedor simplemente presione `Ctrl+c` y espere que el contenedor se detenga

### Detener el contenedor iniciado en modo detach (bandera `-d`)

1. Ingrese al directorio con el archivo de configuración correspondiente a la base de datos (Postgres, MySQL, OracleDatabase).

2. Ejecute el comando `docker compose stop`.

3. Espere a que el contenedor se detenga y le aparezca el mensaje que el contenedor ha sido detenido.

### Detener y eliminar el contenedor sin eliminar los datos de la base de datos.

Tenga en cuenta que este paso hará que se libere espacio en disco duro y en memoria pero a su vez cuando requiera volver a iniciar el contenedor tendrá que esperar a que este descargue todas sus dependencias de nuevo, lo cual hará que tarde más en iniciarse y poder usar la base de datos.

Utilice esta opción unicamente si no tiene suficiente espacio en disco o en memoria.

Para poder limpiar el contenedor y la red asociada, pero mantener intactos los datos en el volumen nombrado siga los pasos a continuación:

1. Ingrese al directorio con el archivo de configuración correspondiente a la base de datos (Postgres, MySQL, OracleDatabase).

2. Ejecute el comando `docker compose down`.

3. Espere a que el contenedor se elimine y aparezca el mensaje indicando que el contenedor se ha detenido y limpiado.

## Directorio Postgres

Dentro de este directorio se encuentra el docker compose para la base de datos postgres, cuenta con un volumen para dicha base de datos

## Directorio MySQL

Dentro de este directorio se encuentra el docker compose para la base de datos MySQL, cuenta con un volumen para dicha base de datos

## Directorio OracleDatabase

Dentro de este directorio se encuentra el docker compose para la base de datos Oracle, cuenta con un volumen especificado para dicha base de datos.

En caso de que ocurra un error provocado porque no existe la ruta especificada para el volumen se debe crear la siguiente ruta `/opt/oracle/oradata` ya que es aquí donde se almacenaran los datos de la base de datos. (este directorio unicamente funcionará en usuarios de sistema operativo Linux).

