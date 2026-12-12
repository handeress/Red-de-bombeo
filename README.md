# Red de bombeo · Casa Guake

Aplicación interactiva de presentación técnica del sistema de agua de Casa Guake (Suesca).

## Visor

**[Abrir el visor](https://handeress.github.io/Red-de-bombeo/)** (GitHub Pages)

### Novedad: inspección detallada de A2

Desde el visor general pulsa **Explorar caja A2** (o selecciona A2). Se abre una vista de la caja enterrada, con tapa retirada y componentes diferenciados:

- bomba de diafragma 24 V, cuerpo, cabezal y soportes;
- hidrotanque de 24 L, filtro tipo Y, manómetro, presostato de baja, cheque y llaves;
- bypass por gravedad, entrada y salida de la red, conexiones y drenaje.

Puedes girar, desplazar, acercar, cambiar a planta o perfil, tocar una pieza directamente y consultar su función, datos y conexiones **debajo del 3D**. **Volver al proyecto** recupera la vista general.

**Alcance real:** las piezas representan su forma y función; no son modelos exactos de fabricante ni planos de construcción. Se conserva sin cambios la geometría original del IFC y la red general preexistente; esta primera ampliación se concentra en **A2**.

La escena general abre con circuitos apagados para evitar que las tuberías tapen las construcciones. Puedes activar cada red cuando la necesites. No existe control ni animación de flujo.

### Esquema de funcionamiento (3D)

**[Abrir el esquema](https://handeress.github.io/Red-de-bombeo/funcionamiento.html)**: recorrido del agua de los tanques a la caja de la bomba, la torre del calentador, el presurizador y la ducha, con el sistema solar de 24 V y la alarma. Esquema: la distancia tanques – cabaña está acortada y el depósito, la ducha y los paneles van en posición esquemática; las cotas son las de obra.

## Documentación

- [Especificación obligatoria](ESPECIFICACION_OBLIGATORIA.md)
- [Plan de trabajo](PLAN_Y_PRUEBAS.md)
- [Pruebas de inspección A2](QA_A2_DETALLE.md)
- [Control de calidad de la fase hidráulica previa](QA_INSTALACIONES_FASE3.md)

Fuentes de proyecto: `Bombeo.ifc`, `Proyecto Guake.pdf`, `Suesca sistema de agua V2.docx` y correcciones posteriores del propietario. Estos documentos originales **no se publican**. El IFC se emplea solo como base gráfica y no como fuente de medidas fiables.

## Estado de desarrollo

La instalación **A2 ya tiene un modelo de inspección detallado**. Todavía está pendiente dar ese mismo nivel de reconocimiento visual a los demás equipos y completar las fichas técnicas del sistema, los cambios frente a SGE y la sección de presupuesto.
