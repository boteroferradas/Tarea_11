# Tarea 11 - Configuracion y carga de datos


## Ejercicio 1 - Dependencias

![Dependencias sin instalar](capturas/ej1/fact_dependencias.png)

![Dependencias instaladas](capturas/ej1/dependencias_instaladas.png)


## Ejercicio 2 - Configuración

### Datos de la empresa
![Datos de empresa](capturas/ej2/datos_empresa.png)
### Ajustes de facturacion
![Ajustes de facturacion](capturas/ej2/ajustes_facturacion.png)
### Datos del banco
![Datos de banco](capturas/ej2/datos_banco.png)
### Configuracion de contabilidad
![Configuracion de contabilidad](capturas/ej2/conf_contable.png)
![Configuracion de contabilida en facturacion](capturas/ej2/conf_contable2.png)


## Ejercicio 3 - Configuración

### Errores

![Error de importacion 1](capturas/ej3/error_importacion1.png)

Error al importar hoja de Clientes-Proveedores

En este error, primero mi tabla de excel tenia "A Coruña" en la columna de state, y Odoo no lo reconocia, asi que tuve que cambiarlo a A Coruña(La Coruña)

Y de segundo, los tags de de Cliente y Proveedor no existian en la base de datos, por lo que en el desplegable del error seleccione que se crearan nuevos valores para que Odoo los creara automáticamente.


![Error de importacion 2](capturas/ej3/error_importacion1.png)

Error al importar la hoja de productos

El primer error en la Categorias de Producto fue a causa de importar erroneamente las categorias en el ejercicio anterior a este, asi que solo revise esa hoja y la importe de nuevo.

El segundo  y tercer error en los impuestos fue porque en el producto de combo tenia puestos 2 impuestos, tanto el de bienes como servicios en ambas celdas, por lo que al igual que los otros productos, solo le asigne un tipo de impuesto.

![Error de importacion 2](capturas/ej3/error_importacion1.png)

Este fue en la misma hoja de productos al arreglar los errores anteriores

Lo que ocurria es que el ultimo producto tenia de tipo "combo", pero no tenia una tabla dedicada para las opciones de combinacion. Lo que hice fue asignarle de tipo "consu" para que se saltara el error, y luego manualmente desde la ficha del producto en Odoo lo cambie a Combinacion y seleccione los articulos que puedan componerlo.