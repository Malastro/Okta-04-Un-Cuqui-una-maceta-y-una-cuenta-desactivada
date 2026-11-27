# Okta 04 — Un Cuqui, una maceta y una cuenta desactivada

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
