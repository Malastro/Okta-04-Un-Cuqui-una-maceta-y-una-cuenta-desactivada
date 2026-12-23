# Okta 04 — Un Cuqui, una maceta y una cuenta desactivada

## Resumen

- **Problema:** Desactivar una cuenta en Okta no garantiza que se desactiven sus cuentas en otras aplicaciones.
- **Solución prevista:** Ciclo de altas, cambios y bajas en Okta, con aprovisionamiento SCIM 2.0 hacia una aplicación externa.
- **Resultado:** Todavía no hay. El laboratorio está **en desarrollo** y por ahora solo contiene el planteamiento.

## 1. Descripción del proyecto

Este laboratorio está inspirado en el episodio 3x01 de *La que se avecina*: **«Un delfín, dos huevones y un moroso muerto»**.

Amador Rivas decide reincorporarse a su puesto de trabajo en el banco antes de finalizar su baja de paternidad. Sin embargo, cuando llega a la sucursal, descubre que ha sido despedido y que su puesto de trabajo ha sido ocupado por una maceta.

Incapaz de asumir la situación y preocupado por la reacción de Maite, Amador intenta ocultar que se ha quedado sin trabajo. El supuesto éxito profesional del Cuqui comienza a desmoronarse.

Trasladamos esta situación al universo IAM de **Mirador de Montepinar S. L.**, donde la entidad bancaria utiliza Okta como plataforma centralizada de gestión de identidades y accesos.

Durante su trayectoria profesional, Amador ha recibido acceso a distintas aplicaciones corporativas en función de su puesto de trabajo. Su despido obliga al departamento de Recursos Humanos a comunicar la baja al equipo de IAM, que deberá garantizar la retirada de todos sus accesos.

El problema es que desactivar una identidad corporativa en Okta no garantiza, por sí solo, que todas las cuentas externas asociadas queden desactivadas.

Una gestión incorrecta del ciclo de vida de las identidades podría permitir que un antiguo empleado conservara acceso a información confidencial, aplicaciones internas o recursos empresariales después de abandonar la organización.

Para abordar este problema, se reproducirá el ciclo de vida profesional de Amador mediante el modelo **Joiner-Mover-Leaver (JML)**:

- **Joiner:** incorporación a la empresa y asignación de los accesos correspondientes a su puesto.
- **Mover:** cambio de posición profesional y actualización de sus permisos.
- **Leaver:** salida de la organización, desactivación de su identidad y retirada de accesos.

También se comprobarán las diferencias entre la suspensión temporal y la desactivación de una cuenta, así como las consecuencias de una posterior reactivación.

El laboratorio buscará implementar una integración mediante **SCIM 2.0 (System for Cross-domain Identity Management)** para automatizar la creación, actualización y desactivación de identidades en una aplicación externa.

Se utilizará Okta System Log para auditar las operaciones, investigar posibles incidencias y comprobar el comportamiento de los mecanismos de aprovisionamiento y desaprovisionamiento.

El objetivo será demostrar cómo una organización puede gestionar el ciclo de vida de sus empleados de forma centralizada, reducir la acumulación de privilegios y evitar que permanezcan activas cuentas de usuarios que ya no pertenecen a la empresa.

**Escenario ficticio:** Amador Rivas ha perdido su empleo, su despacho y su sueldo. Lo que todavía no sabemos es si también ha perdido todos sus accesos corporativos. El departamento IAM tendrá que asegurarse de que la maceta es lo único que queda de su paso por el banco.

## 2. Objetivos técnicos

El objetivo de este laboratorio es implementar y verificar un proceso de gestión del ciclo de vida de las identidades mediante Okta, utilizando el modelo **Joiner-Mover-Leaver (JML)** y una integración de aprovisionamiento basada en SCIM 2.0.

Para ello, se establecen los siguientes objetivos:

1. **Lifecycle Management:** gestionar las distintas etapas del ciclo de vida de una identidad, desde su incorporación hasta su salida de la organización.
2. **SCIM 2.0 Provisioning:** configurar una integración que permita automatizar la creación, actualización y desactivación de cuentas en un sistema externo.
3. **Joiner:** incorporar una identidad y automatizar la asignación de aplicaciones mediante atributos, grupos y Group Rules.
4. **Attribute Mapping:** configurar la correspondencia entre los atributos de Universal Directory y los perfiles de la aplicación externa.
5. **Mover:** modificar los atributos profesionales del usuario, actualizar sus accesos y comprobar la retirada de permisos que ya no necesita.
6. **Suspensión temporal:** analizar el comportamiento de las asignaciones, los accesos y las cuentas externas durante la suspensión y posterior recuperación de una identidad.
7. **Leaver y Deprovisioning:** desactivar una identidad y verificar las consecuencias sobre las aplicaciones asignadas y las cuentas aprovisionadas.
8. **Reactivación:** comprobar qué accesos y asignaciones se recuperan al reactivar una identidad previamente desactivada.
9. **Auditoría y troubleshooting:** investigar las operaciones del ciclo de vida mediante System Log y contrastar los resultados con el estado del sistema de destino.

Se prestará especial atención a la diferencia entre el estado de una identidad en Okta y el de sus cuentas en aplicaciones externas, así como a los riesgos derivados de una retirada incompleta de accesos.

El laboratorio buscará validar los procesos mediante pruebas funcionales y evidencias obtenidas tanto en Okta como en el servicio de destino.
