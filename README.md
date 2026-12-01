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


## Ejercicio 3 - Importacion

### Orden de carga

etiquetas.xlsx >> clientes_proveedores.xlsx >> personas_contacto.xlsx >> categorias_producto.xlsx >> productos.xlsx


### Lista de contactos

![Lista de contactos](capturas/ej3/contactos1.png)

### Lista de productos

![Lista de productos](capturas/ej3/productos.png)

### Categoria

![Categoria con sus cuentas](capturas/ej3/categoria.png)

### Producto con impuestos y su proveedor

![Producto con impuestos](capturas/ej3/producto_impuestos.png)
![Producto con proveedor](capturas/ej3/producto_proveedor.png)

### Errores
#### Error al importar hoja de Clientes-Proveedores

![Error de importacion 1](capturas/ej3/error_importacion1.png)

En este error, primero mi tabla de excel tenia "A Coruña" en la columna de state, y Odoo no lo reconocia, asi que tuve que cambiarlo a A Coruña(La Coruña)

Y de segundo, los tags de de Cliente y Proveedor no existian en la base de datos, por lo que en el desplegable del error seleccione que se crearan nuevos valores para que Odoo los creara automáticamente.


#### Error al importar la hoja de productos

![Error de importacion 2](capturas/ej3/error_importacion2.png)

El primer error en la Categorias de Producto fue a causa de importar erroneamente las categorias en el ejercicio anterior a este, asi que solo revise esa hoja y la importe de nuevo.

El segundo  y tercer error en los impuestos fue porque en el producto de combo tenia puestos 2 impuestos, tanto el de bienes como servicios en ambas celdas, por lo que al igual que los otros productos, solo le asigne un tipo de impuesto.

Al arreglar los anteriores, me saltaba este al intentar importar:

![Error de importacion 3](capturas/ej3/error_importacion3.png)

Lo que ocurria es que el ultimo producto tenia de tipo "combo", pero no tenia una tabla dedicada para las opciones de combinacion. Lo que hice fue asignarle de tipo "consu" para que no saltara el error, y luego manualmente desde la ficha del producto en Odoo lo cambie a Combinacion y seleccione los articulos que lo formaban.


## Ejercicio 4. Numeracion

### Lista de facturas de cliente

![Lista de facturas de cliente](capturas/ej4/lista_facturas.png)


## Ejercicio 5. Facturas

## Backup

![Backup](capturas/ej5/backup.png)


## Facturas recibidas

### Lista de facturas recibidas

![Lista de facturas recibidas](capturas/ej5/lista_recibidas.png)


### Factura en PDF con Recargo de equivalencia

![Factur en PDF con recargo](capturas/ej5/pdf_recargo.png)

### Factura en PDF con intracomunitario

![Factura en PDF con intracomunitario](capturas/ej5/pdf_intracomunitario.png)

### Factura con retencion

![Factura recibida con retencion](capturas/ej5/factura_retencion.png)

## Ejercicio 6. Exportacion y Verificacion

| Modelo | Filas en la hoja | Registros en Odoo | Diferencia y causa |
| :--- | :---: | :---: | :--- |
| **Clientes** | 8 | 8 | Ninguna diferencia quitando algunas columnas no incluidas al exportar los datos desde Odoo |
| **Proveedores** | 5 | 5 | Lo mismo que los clientes |
| **Personas de contacto** | 12 | 16 | Odoo incluye el usuario interno `Administrator` y `Simplified Invoide Partner`creado por defecto al inicializar la base de datos. Tambien se me añadió Ferreterias Castro y Marta Gómez Fernandez porque cuenta como individuo al filtrar en Contactos |
| **Productos** | 14 | 17 | Se suman tres productos `DUA Valoracion` que se crean automaticamente por Odoo
| **Facturas emitidas** | 14 (6 facturas) | 6 | En la hoja de cálculo cada línea de producto ocupa una fila (14 filas en total), mientras que Odoo agrupa las líneas por documento (6 facturas históricas `F2026-0101` a `F2026-0106`, más las emitidas posteriormente a partir de `F2026-0107`). |
| **Facturas recibidas** | 8 (5 facturas) | 5 | Al igual que en ventas, la hoja original desglosa 8 filas (una por concepto/producto), mientras que Odoo las consolida en las 5 facturas de proveedor correspondientes. |


## Ejercicio 7. Modulo adicional

### Eleccion y justificacion frente a otras opciones

Para ampliar la funcionalidad del ERP he seleccionado el módulo de Proyectos frente a los otros dos propuestos, ya que creo que se alinea mejor con el catálogo de ParguelaPlus, que combina venta de hardware con servicios recurrentes y técnicos (como el mantenimiento informatico mensual y la instalacion y configuracion de equipo), por lo que este módulo permite planificar y hacer seguimiento de estas intervenciones asociadas directamente a cada cliente.

No elegí el modulo de Punto de venta porque la empresea opera principalmente facturando a clientes registrados, por lo que no requiere de un terminal de caja rápida de mostrador, y el modulo de Empleados dependería de la plantilla que se disponga, por lo que tampoco es mala elección, pero actualmente creo que Proyectos sería mas útil.

![Proyectos](capturas/ej7/proyecto.png)

## Declaración de uso de IA:

Se ha utilizado Gemini para dudas puntuales del funcionamiento de Odoo y de resolver errores a la hora de importar los datos desde las hojas de cálculo.