El proyecto utiliza un flujo de trabajo basado en control de versiones con Git, organizando el desarrollo mediante un sistema de ramas para garantizar el trabajo colaborativo y la estabilidad del código, inspirado en el sistema Git Flow

Ramas principales:

- main: contiene la versión estable del proyecto utilizada para entregas finales.
- develop: rama de integración donde se unifican las funcionalidades completadas por el equipo.
- feat/*: ramas creadas por cada integrante para el desarrollo de funcionalidades específicas sin afectar el código principal.

Flujo de trabajo:

1. Cada integrante crea una rama feat/* a partir de develop.
2. Se desarrollan las funcionalidades correspondientes realizando commits atómicos y descriptivos.
3. Una vez finalizado el trabajo, se realiza un pull request hacia la rama develop.
4. El código es revisado por el equipo antes de ser integrado.
5. Finalmente, develop se fusiona con main para la entrega del proyecto.