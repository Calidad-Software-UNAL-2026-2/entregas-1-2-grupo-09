# Mapa de Procesos y Modelo de Ciclo de Vida — LiveStream

> Generado con el workflow de flujo único. Contiene los 7 procesos
> clave del ciclo de vida, en su orden de ejecución. Requisitos y
> arquitectura se ejecutan en la fase 0; implementación, integración
> y verificación se repiten en cada uno de los 3 incrementos; al final
> vienen la validación y la transición. La definición formal del
> modelo de ciclo de vida está en la wiki, página `04c-Modelo-Ciclo-Vida`,
> y el mapa completo (estratégicos, apoyo y clave) en `03a-Mapa-Procesos-Caracterizacion`.

## Proceso: Definición de requisitos (6.4.2 y 6.4.3)

- **Entradas:** Necesidades de negocio e interesados, extensión del modelo verbal
- **Actividades:** Analizar el negocio, elicitar, analizar, especificar y validar requisitos
- **Salidas:** 41 RF, 14 RNF, 8 interfaces, trazabilidad a necesidades
- **Recursos:** BABOK v3, issues de requisitos

## Proceso: Definición de arquitectura y diseño (6.4.4 y 6.4.5)

- **Entradas:** Requisitos, RNF
- **Actividades:** Definir la arquitectura (fase 0, con prototipo WebRTC), evaluar alternativas y diseñar los componentes de cada incremento
- **Salidas:** Documento de arquitectura, diseño por incremento
- **Recursos:** UML/C4, prototipo WebRTC

## Proceso: Implementación (6.4.7)

- **Entradas:** Diseño, requisitos del incremento
- **Actividades:** Programar, pruebas unitarias, revisión de código
- **Salidas:** Software del incremento
- **Recursos:** Equipo de ejecución de 5 desarrolladores, IDE, Git, CI

## Proceso: Integración (6.4.8)

- **Entradas:** Componentes implementados
- **Actividades:** Integrar, probar interfaces, resolver defectos
- **Salidas:** Incremento integrado
- **Recursos:** Entorno de integración, Wompi y PayPal en modo sandbox

## Proceso: Verificación (6.4.9)

- **Entradas:** Incremento integrado, plan de verificación
- **Actividades:** Revisión entre pares, pruebas funcionales, de carga y de seguridad
- **Salidas:** Informe de verificación por incremento
- **Recursos:** Herramientas de prueba de carga y seguridad

## Proceso: Validación (6.4.11)

- **Entradas:** Producto verificado, usuarios piloto
- **Actividades:** Pruebas de usabilidad (SUS), piloto con usuarios
- **Salidas:** Informe de validación
- **Recursos:** Usuarios piloto, cuestionario SUS

## Proceso: Transición (6.4.10)

- **Entradas:** Producto validado, plan de despliegue
- **Actividades:** Desplegar en producción, capacitar, entregar documentación
- **Salidas:** Producto en producción, acta de entrega
- **Recursos:** Infraestructura en la nube, manuales

