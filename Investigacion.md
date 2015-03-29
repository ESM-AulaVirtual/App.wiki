# Log de investigaciones.


### Elegir un DBMS


###[Modelo base de datos:](https://github.com/ESM-AulaVirtual/App/wiki/Modelo base de datos)

####[Requerimientos funcionales del Aula virtual](https://github.com/ESM-AulaVirtual/App/wiki/Requerimientos-funcionales-del-Aula-virtual)
#### Requerimientos funcionales del aula virtual
#### Estándares de denominación:
Para la creación de la base de datos es necesario adoptar un protocolo de nombramiento especifico, esto para no presentar conflictos en el futuro al revisarla o si se requiere modificar en alguna vez. Luego de investigar encontramos un protocolo descrito en la pagina de un trabajador de oracle.En el link se encuentra la descripción de este en detalle.
[Link protocolo](http://www.gplivna.eu/papers/naming_conventions.htm)

Con esto nos fue posible establecer de forma clara los diferentes campos que requería la base de datos, adicionalmente evitar conflictos de denominación de campos. 

### Crear un servidor local:
Con el propósito de testear nuestra base de datos, así como también nuestra interfaz, debíamos crear un servidor local que nos permitiera almacenar, modificar y manejar nuestra base de datos.A razón de lo anterior fue necesario investigar que software nos permitiría realizar lo anteriormente mencionado.Tras probar algunos programas y buscar en diversas páginas referidas al tema nos decidimos por utilizar [**Bitnami**](https://bitnami.com/tag/postgresql), pues este posee soporte para codigo en [**Ruby**](https://www.ruby-lang.org/es/) y el DBMS [**Postgresql**](http://www.postgresql.org.es/)

[Link referencia 1](http://www.emezeta.com/articulos/15-aplicaciones-para-montar-servidores-web-en-local)

