<<<<<<< HEAD
# Proyecto Tornillitos Grupo 2

**Integrantes:**
- David Alejandro Laverde Martínez
- Nicol Yuliana Piragauta Gómez
- Fabián Andrés Torres Torres
- Wilianny Nazareth Jiménez López
=======
# Proyecto Tornillitos

### Sistema de Gestión Comercial Tornillería La Playa (SGC-TLP)
>>>>>>> b2a27120b2a10213cf955bd518003889989bbb15

**Servicio Nacional de Aprendizaje (SENA) | Regional Boyacá – Centro Minero**  
**Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)

---

## Descripción del Proyecto

<<<<<<< HEAD
**Tornillitos** es el proyecto formativo que desarrolla el **Sistema de Gestión Comercial Tornillería La Playa (SGC-TLP)**, un sistema de información para la ferretería *Tornillería La Playa*, ubicada en el sector "La Playa" de Sogamoso, Boyacá, y administrada por sus dueños Ángel Montenegro y Carolina Laverde.
=======
Este repositorio contiene la documentación y el modelado UML del **Sistema de Gestión Comercial Tornillería La Playa (SGC-TLP)**, un sistema de información para la ferretería _Tornillería La Playa_, ubicada en el sector "La Playa" de Sogamoso, Boyacá.
>>>>>>> b2a27120b2a10213cf955bd518003889989bbb15

La tornillería gestionaba manualmente sus compras y ventas, lo que generaba inconsistencias en el libro contable, productos de baja rotación olvidados y mercancía que no se pedía a tiempo. El sistema centraliza en una sola plataforma el **control de inventario, ventas, compras y clientes**, con el fin de reducir errores humanos, optimizar los tiempos de respuesta y ofrecer información confiable en tiempo real para la toma de decisiones.

**Objetivo general:** desarrollar e implementar un sistema de información que automatice los procesos de control de inventario, gestión de ventas y administración de clientes, reduciendo errores en el manejo de la información, optimizando los procesos administrativos y mejorando la atención al cliente.

---

## 1. Propósito del Repositorio

Este repositorio contiene la documentación y el modelado UML del proyecto.

El objetivo de este repositorio es articular los **Requisitos Funcionales (RF)** definidos en la Especificación de Requisitos de Software (ERS, basada en IEEE 830) con especificaciones formales y diagramas de interacción entre actores y sistema mediante el Lenguaje Unificado de Modelado (**UML**).

### Alcance de la primera versión

- Registro, consulta y actualización de productos.
- Control de inventario en tiempo real.
- Registro y seguimiento de entradas y salidas de mercancía.
- Gestión de ventas y generación de comprobantes.
- Registro y administración de clientes.
- Reportes básicos de inventario y ventas.
- Gestión de usuarios, roles y permisos de acceso.

**Fuera de alcance (versiones futuras):** comercio electrónico, aplicación móvil para clientes e integración con plataformas externas de pago.

---

## 2. Estructura del Repositorio

```bash
├── docs/
│   ├── ERS_Tornillitos_IEEE830.pdf                  # Especificación de Requisitos de Software (Revisión 1)
│   └── diagramas/                                   # Diagramas UML exportados (.png, .svg)
│       ├── casos_de_uso/                            # Un diagrama por módulo
│       ├── actividades/                             # Diagramas de estados/actividades (sección 4.2)
│       └── clases/                                  # Diagrama de clases (sección 4.3)
├── casos_de_uso/
│   ├── MOD-00_usuarios/
│   ├── MOD-01_categorias/
│   ├── MOD-02_proveedores/
│   ├── MOD-03_productos/
│   ├── MOD-04_compras/
│   ├── MOD-05_unidades_medida/
│   ├── MOD-06_inventario/
│   ├── MOD-07_ofertas_promociones/
│   ├── MOD-08_ventas/
│   └── MOD-09_metodos_pago/
├── templates/
│   └── plantilla_caso_de_uso.md                     # Plantilla editable en Markdown
└── README.md                                        # Guía metodológica e instructivo de uso
```

> La estructura es una propuesta de organización: ajústela a las carpetas reales de su repositorio.

---

## 3. Actores del Sistema

| Actor                              | Descripción                                                                                                                                             | Módulos principales     |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------- |
| **Administrador**                  | Dueño o administrador de la tornillería (Carolina Laverde). Accede a todas las funciones: usuarios, catálogos, compras, inventario, reportes y precios. | Todos                   |
| **Vendedor / Encargado de ventas** | Personal que registra ventas, procesa pagos y consulta productos.                                                                                       | Ventas, Métodos de pago |
| **Encargado de inventario**        | Personal que consulta y controla el stock.                                                                                                              | Inventario              |

**Reglas de modelado de actores:**

- A la izquierda: actor primario (inicia la interacción).
- A la derecha: actores secundarios o de apoyo (servicio de respaldo en la nube, servicio de correo, etc.).
- Un "botón" o un "formulario" **no** es un actor.

---

## 4. Módulos, Requisitos y Casos de Uso

Cada caso de uso debe estar vinculado al menos a un RF de la ERS (trazabilidad).

| Módulo                           | Prefijo RF | Requisitos Funcionales  | Casos de uso modelados                                                                                                                                                   |
| :------------------------------- | :--------- | :---------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MOD-00 Usuarios**              | `RF-US`    | RF-US-01 a RF-US-04     | Crear usuario, Ingresar usuarios, Administrar usuarios, Controlar acceso y permisos                                                                                      |
| **MOD-01 Categorías**            | `RF-CAT`   | RF-CAT-01 a RF-CAT-03   | Crear categorías, Administrar categorías, Consultar categorías                                                                                                           |
| **MOD-02 Proveedores**           | `PD-RF`    | PD-RF-01 a PD-RF-05     | Registrar proveedor, Actualizar proveedor, Eliminar proveedor, Consultar proveedores, Ver historial de compras                                                           |
| **MOD-03 Productos**             | `RF-PR`    | RF-PR-01 a RF-PR-06     | Crear producto, Administrar producto, Consultar producto                                                                                                                 |
| **MOD-04 Compras**               | `COM`      | COM-01 a COM-06         | Registrar compras, Gestionar pedidos, Consultar historial, Sugerir compra, Informar compras                                                                              |
| **MOD-05 Unidades de medida**    | `RF-UM`    | RF-UM-01 a RF-UM-04     | Crear sistemas de medida, Asignar unidad a producto, Consultar listado de medidas, Desactivar unidades de medida                                                         |
| **MOD-06 Inventario**            | `RF-INV`   | RF-INV-01 a RF-INV-06   | Clasificar mercancía, Realizar consulta de inventario, Controlar cambios, Controlar devoluciones, Generar informes de inventario, Identificar stock alto / baja rotación |
| **MOD-07 Ofertas y promociones** | `OF-RF`    | OF-RF-01 a OF-RF-06     | Gestión de promociones de proveedores                                                                                                                                    |
| **MOD-08 Ventas**                | `VENT-RF`  | VENT-RF-01 a VENT-RF-07 | Configurar venta, Registrar ventas, Procesar pago, Generar reportes, Promocionar productos                                                                               |
| **MOD-09 Métodos de pago**       | `MP-RF`    | MP-RF-01 a MP-RF-05     | Registrar método de pago, Actualizar método de pago, Validar método de pago, Deshabilitar método de pago                                                                 |

---

## 5. Instrucciones Paso a Paso para el Equipo

```
[1. Identificar RF] ➔ [2. Modelar Diagrama UML] ➔ [3. Exportar Imagen/SVG] ➔ [4. Diligenciar Especificación] ➔ [5. Control de Versiones]
```

### Paso 1: Identificación y Alcance

- Revise la matriz de requisitos funcionales de la ERS (sección 3.1).
- Tome un RF (ej. `PD-RF-01`) y delimite el objetivo que persigue el usuario al interactuar con el sistema.

### Paso 2: Construcción del Diagrama UML

- Herramientas CASE recomendadas: [Draw.io](https://app.diagrams.net/), [StarUML](https://staruml.io/), [PlantUML](https://plantuml.com/), Astah / Enterprise Architect.
- **Reglas de modelado:**
  - **Límite del sistema (_boundary_):** debe encerrar todos los casos de uso del módulo (ej. `GESTIONAR PROVEEDORES`).
  - **Relación `<<include>>`:** funcionalidad obligatoria que se ejecuta siempre como parte del caso base (flecha discontinua que apunta al caso incluido). Ej.: _Registrar proveedor_ incluye _Ingresar datos_.
  - **Relación `<<extend>>`:** flujo opcional, condicional o excepción (flecha discontinua que apunta al caso base). Ej.: _Autenticar información_ se extiende con _Restablecer contraseña_.

### Paso 3: Exportar el diagrama

- Exporte a `.png` o `.svg` y guárdelo en `docs/diagramas/casos_de_uso/`.

### Paso 4: Diligenciamiento de la Ficha Técnica

- Complete la plantilla de la sección 6 con información concisa, técnica y verificable. Evite ambigüedades.

### Paso 5: Control de versiones

- Use un commit por caso de uso, con mensaje del tipo `docs(MOD-02): agrega CU Registrar proveedor`.

---

## 6. Plantilla de Especificación (Estructura Estándar)

```markdown
| Campo                               | Detalle / Especificación                                                                            |
| :---------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **Nombre del caso de uso**          | Verbo en infinitivo + objeto (ej. Registrar proveedor)                                              |
| **Código**                          | `CU0# - Nombre_del_caso_de_uso`                                                                     |
| **Versión**                         | 1.0 (Borrador / Revisión / Aprobado)                                                                |
| **Fecha de Creación**               | DD/MM/AAAA                                                                                          |
| **Autor(es)**                       | Nombres y apellidos del aprendiz responsable                                                        |
| **Requisito(s) Asociado(s)**        | `RF` - Código y descripción del requisito según la ERS                                              |
| **Descripción**                     | Resumen conciso del objetivo y resultado del caso de uso.                                           |
| **Actor(es)**                       | **Principal:** actor que ejecuta la acción.<br>**Secundario(s):** sistemas o servicios de apoyo.    |
| **Precondiciones**                  | Estados previos necesarios (ej. administrador autenticado, registros existentes).                   |
| **Flujo Normal**                    | 1. El actor...<br>2. El sistema...<br>3. ...                                                        |
| **Flujo Alternativo / Excepciones** | **A1 – Nombre:**<br>4a. El sistema detecta...<br>4b. El sistema muestra...<br>4c. El caso de uso... |
| **Postcondiciones**                 | Estado de la base de datos y de la interfaz tras finalizar.                                         |
| **Prioridad**                       | Alta / Media / Baja                                                                                 |
| **Reglas de Negocio (RN)**          | Ver sección 8.                                                                                      |
| **Observaciones**                   | Dependencias técnicas, conexión a internet, servicios de terceros.                                  |
```

---

## 7. Ejemplo Orientador Resuelto

### CU - Registrar proveedor

| Campo                               | Detalle / Especificación                                                                                                                                                                                                                                                                                                                                                                                      |
| :---------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Nombre del caso de uso**          | Registrar proveedor                                                                                                                                                                                                                                                                                                                                                                                           |
| **Código**                          | `CU - Registrar_proveedor` (MOD-02)                                                                                                                                                                                                                                                                                                                                                                           |
| **Versión**                         | 1.0                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Fecha de Creación**               | 11/08/2026                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Autor(es)**                       | David Alejandro Laverde Martínez                                                                                                                                                                                                                                                                                                                                                                              |
| **Requisito(s) Asociado(s)**        | `PD-RF-01` - Registrar proveedor (nombre, NIT, teléfono, correo, dirección y tipo de insumos que suministra)                                                                                                                                                                                                                                                                                                  |
| **Descripción**                     | El administrador registra un nuevo proveedor en el sistema, ingresando sus datos, definiendo el tipo de producto que suministra y guardando la información.                                                                                                                                                                                                                                                   |
| **Actor(es)**                       | **Principal:** Administrador.                                                                                                                                                                                                                                                                                                                                                                                 |
| **Precondiciones**                  | El administrador debe estar autenticado y tener acceso al módulo de gestión de proveedores. Debe contar con la información necesaria del proveedor.                                                                                                                                                                                                                                                           |
| **Flujo Normal**                    | 1. El administrador ingresa al módulo _Gestionar Proveedores_.<br>2. Selecciona "Registrar proveedor".<br>3. El sistema solicita los datos del proveedor.<br>4. El administrador ingresa la información.<br>5. El administrador define el tipo de producto que suministra.<br>6. El sistema valida la información.<br>7. El sistema guarda el proveedor.<br>8. El sistema muestra un mensaje de confirmación. |
| **Flujo Alternativo / Excepciones** | **A1 – Datos incompletos o inválidos:**<br>4a. El sistema detecta campos vacíos o información inválida.<br>4b. El sistema solicita completar o corregir los datos.<br>4c. El proveedor no se registra hasta que la información sea corregida.                                                                                                                                                                 |
| **Postcondiciones**                 | El proveedor queda registrado con su tipo de producto asociado y disponible para consultas y compras futuras.                                                                                                                                                                                                                                                                                                 |
| **Prioridad**                       | Alta                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Reglas de Negocio (RN)**          | RN-06: no se puede registrar una compra sin un proveedor previamente registrado.                                                                                                                                                                                                                                                                                                                              |
| **Observaciones**                   | Relaciones del diagrama: `<<include>>` Ingresar datos → Guardar proveedor; `<<include>>` Definir tipo de producto.                                                                                                                                                                                                                                                                                            |

---

## 8. Reglas del Negocio (RN)

| Código    | Regla                                                                                                                       |
| :-------- | :-------------------------------------------------------------------------------------------------------------------------- |
| **RN-01** | Solo el administrador puede registrar, modificar o eliminar productos del inventario.                                       |
| **RN-02** | No se podrá registrar una venta si la cantidad solicitada supera el stock disponible, salvo autorización del administrador. |
| **RN-03** | El precio de venta y el de compra solo podrán ser modificados por el administrador.                                         |
| **RN-04** | Cada venta registrada debe actualizar automáticamente el inventario, descontando la cantidad vendida.                       |
| **RN-05** | Toda compra a un proveedor debe incrementar automáticamente el inventario con las cantidades registradas.                   |
| **RN-06** | No se podrá registrar una compra si no se ha seleccionado un proveedor previamente registrado.                              |
| **RN-07** | El sistema debe conservar el historial de compras y ventas para efectos de control e inventario.                            |

---

## 9. Requisitos No Funcionales Relevantes para los Casos de Uso

| Categoría          | Requisito clave                                                                                                                          |
| :----------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| **Rendimiento**    | Facturar y registrar ventas en máximo 3 s; consultas en menos de 2 s; actualización automática del inventario tras cada venta.           |
| **Seguridad**      | Autenticación usuario/contraseña, acceso restringido por rol, datos cifrados y copias de seguridad automáticas (pérdida máxima de 24 h). |
| **Disponibilidad** | 99,5 % en horario laboral; recuperación tras caída en máximo 5 minutos; operación con conexión intermitente y sincronización posterior.  |
| **Usabilidad**     | Funciones frecuentes en máximo 3 clics; mensajes claros sin tecnicismos; curva de aprendizaje de una jornada laboral.                    |
| **Portabilidad**   | Funcionamiento en Google Chrome y Microsoft Edge; base de datos escalable.                                                               |

---

## 10. Criterios de Evaluación y Buenas Prácticas

| Aspecto                        | Criterio de Aceptación (SENA)                                                                                                                     |
| :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Consistencia**               | Los nombres de los casos de uso inician con un **verbo en infinitivo** (_Registrar_, _Consultar_, _Modificar_, _Desactivar_, _Generar_).          |
| **Trazabilidad**               | Todo caso de uso está vinculado al menos a un **Requisito Funcional (RF)** de la ERS.                                                             |
| **Complitud de flujos**        | El flujo normal describe la acción del actor y la respuesta del sistema.                                                                          |
| **Manejo de errores**          | Los flujos alternativos no se dejan en blanco: contemplan datos inválidos, registros no encontrados, fallos de conexión y denegación de permisos. |
| **Claridad de actores**        | No se confunden actores con componentes internos del software.                                                                                    |
| **Coherencia con el diagrama** | Cada `<<include>>` y `<<extend>>` del diagrama se refleja en el flujo normal o alternativo de la ficha.                                           |

---

## 11. Equipo de Trabajo y Créditos

**Cliente:** Tornillería La Playa, Sogamoso (Boyacá). Dueños: Ángel Montenegro y Carolina Laverde (administradora).

**Aprendices desarrolladores (SENA ADSO):**

- David Alejandro Laverde Martínez
- Nicol Yuliana Piragauta Gómez
- Fabián Andrés Torres Torres
- Wilianny Nazareth Jiménez López

- **Centro:** SENA Centro Minero – Regional Boyacá (Sogamoso, Colombia)
- **Coordinación:** Área de Teleinformática, Sistemas y Software (ADSO)
- **Documento base:** Especificación de Requisitos de Software (IEEE 830) – Proyecto Tornillitos, Revisión 1
- **Vigencia:** Año 2026
