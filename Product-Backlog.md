# Product Backlog - Nuevos Canales

## Product Backlog inicial

El Product Backlog presentado a continuación corresponde a una versión inicial del trabajo identificado dentro del alcance del equipo **Front Offshore**, principalmente en los módulos de **Documentos** y **E-Divisas**.

El backlog contiene tanto elementos que actualmente cuentan con historias de usuario y criterios de aceptación definidos, como funcionalidades previstas que todavía requieren refinamiento.

## Backlog

| Orden | ID | Product Backlog Item | Módulo | Nivel de definición |
| ---: | --- | --- | --- | --- |
| 1 | DOC-01 | Consultar y descargar extractos mensuales disponibles desde el módulo de Documentos | Documentos | Refinado |
| 2 | DOC-02 | Consultar y descargar certificados tributarios disponibles desde el módulo de Documentos | Documentos | Refinado |
| 3 | EDV-01 | Habilitar el acceso a E-Divisas desde la navegación de Portal Admin y Portal Clientes | E-Divisas | Refinado |
| 4 | DOC-03 | Integrar la consulta y descarga de extractos con los servicios backend reales | Documentos | Pendiente de refinamiento |
| 5 | DOC-04 | Integrar la consulta y descarga de certificados tributarios con los servicios backend reales | Documentos | Pendiente de refinamiento |
| 6 | DOC-05 | Permitir solicitar extractos personalizados de acuerdo con los criterios definidos por el usuario | Documentos | Pendiente de refinamiento |
| 7 | DOC-06 | Permitir consultar el estado de las solicitudes de extractos personalizados | Documentos | Pendiente de refinamiento |
| 8 | DOC-07 | Permitir descargar los extractos personalizados que se encuentren disponibles | Documentos | Pendiente de refinamiento |
| 9 | DOC-08 | Permitir solicitar certificados tributarios personalizados | Documentos | Pendiente de refinamiento |
| 10 | DOC-09 | Permitir consultar y descargar certificaciones disponibles | Documentos | Pendiente de refinamiento |
| 11 | EDV-02 | Gestionar el flujo de acceso y autenticación hacia el servicio externo de E-Divisas | E-Divisas | Pendiente de refinamiento |
| 12 | EDV-03 | Gestionar la redirección hacia el portal externo de E-Divisas, contemplando escenarios exitosos y de error | E-Divisas | Pendiente de refinamiento |

> **Nota sobre el orden:** El orden actual representa una primera aproximación basada en el conocimiento disponible del producto. No representa necesariamente una secuencia estricta de implementación. El orden podrá modificarse durante el refinamiento del Product Backlog de acuerdo con el valor aportado, las dependencias identificadas, la disponibilidad de servicios y las necesidades del producto.

---

## Product Backlog Items refinados

Actualmente, algunos elementos del Product Backlog ya cuentan con historias de usuario y criterios de aceptación definidos. A continuación se presenta un resumen funcional de estos elementos.

### DOC-01 - Consulta y descarga de extractos mensuales

**Historia de usuario**

> Como usuario de los portales web, quiero visualizar el listado de mis extractos mensuales disponibles y descargarlos desde la sección de documentos del portal, para acceder de forma autónoma a mi información histórica mensual.

**Criterios funcionales principales**

- Visualizar los extractos mensuales disponibles.
- Mostrar la información relevante de cada extracto.
- Permitir la descarga de los documentos disponibles.
- Mostrar un indicador mientras la información se encuentra cargando.
- Informar al usuario cuando ocurre un error y permitir reintentar la consulta.
- Mostrar un estado informativo cuando no existan extractos disponibles.
- Informar al usuario cuando la descarga se realice correctamente.

**Estado técnico actual**

La implementación frontend utiliza una arquitectura basada en adaptadores. Actualmente, los datos son suministrados mediante implementaciones mock, permitiendo desarrollar y validar la experiencia del usuario mientras los servicios backend correspondientes se encuentran disponibles.

La utilización de adaptadores permite posteriormente sustituir la fuente mock por la implementación que consuma los servicios reales sin modificar los componentes de presentación.

---

### DOC-02 - Consulta y descarga de certificados tributarios

**Historia de usuario**

> Como usuario de los portales web, quiero visualizar el listado de mis certificados tributarios disponibles y descargarlos desde la sección de documentos del portal, para acceder de forma autónoma a mi documentación tributaria.

**Criterios funcionales principales**

- Visualizar los certificados tributarios disponibles.
- Mostrar información relevante de cada certificado, como período, tipo y producto relacionado.
- Permitir la descarga de los certificados disponibles.
- Mostrar un indicador durante la carga de la información.
- Gestionar los escenarios de error y permitir reintentar la consulta.
- Mostrar un estado informativo cuando no existan certificados disponibles.
- Informar al usuario sobre el resultado de la descarga.

**Estado técnico actual**

Al igual que el flujo de extractos, esta funcionalidad se desarrolla inicialmente utilizando adaptadores e información mock. La integración con los servicios backend reales será incorporada posteriormente manteniendo separada la implementación de acceso a datos de los componentes de presentación.

---

### EDV-01 - Acceso a E-Divisas

**Historia de usuario**

> Como usuario de Portal Admin o Portal Clientes, quiero visualizar la opción E-Divisas dentro de la navegación de Plataformas y herramientas, para acceder a esta funcionalidad desde la navegación principal del portal.

**Criterios funcionales principales**

- Mostrar E-Divisas como una opción dentro de la sección correspondiente del menú.
- Mantener una presentación consistente con los demás elementos de navegación.
- Habilitar la opción tanto para Portal Admin como para Portal Clientes.
- Iniciar el flujo correspondiente de E-Divisas cuando el usuario selecciona la opción.
- Mantener el comportamiento esperado de apertura y cierre de los diferentes niveles del menú.

---

## Refinamiento del Product Backlog

Los elementos futuros del backlog presentan inicialmente un menor nivel de detalle. Estos serán refinados conforme exista mayor información sobre sus requerimientos, reglas de negocio, diseños de experiencia de usuario, dependencias técnicas e integraciones.

Por ejemplo, los flujos relacionados con documentos personalizados se encuentran identificados dentro del Product Backlog, aunque todavía requieren mayor refinamiento. Actualmente se contempla que el usuario pueda solicitar documentos indicando determinadas características, consultar posteriormente el estado de la solicitud y descargar el documento cuando se encuentre disponible.

De manera similar, las funcionalidades futuras de E-Divisas serán refinadas conforme se avance en la definición e implementación de su flujo de autenticación y redirección hacia el servicio correspondiente.

Este refinamiento continuo permite que el Product Backlog evolucione junto con el conocimiento adquirido durante el desarrollo del producto.