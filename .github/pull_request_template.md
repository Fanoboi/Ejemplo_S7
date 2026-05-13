Contenido:
## Descripción del cambio

Explicar brevemente qué se implementa en este Pull Request.

## Rama origen

`nombre-de-la-rama`

## Rama destino

`main`

## Tipo de cambio

- [ ] Nueva funcionalidad
- [ ] Corrección de error
- [ ] Refactorización
- [ ] Documentación
- [ ] Prueba experimental

## Cambios realizados

- Cambio 1
- Cambio 2
- Cambio 3

## Evidencia de pruebas

Comandos ejecutados:

```bash
javac Factorial.java EjemploPrueba.java
java EjemploPrueba
Resultado obtenido:
Agregar salida de consola





Análisis técnico
Ventajas:
•	
Limitaciones:
•	
Riesgos
•	
Decisión solicitada
•	 Aprobar y fusionar 
•	 Solicitar cambios 
•	 Mantener como alternativa 
•	 Cerrar sin fusionar 
Comentarios adicionales
Agregar observaciones relevantes para el revisor.

---

# 17. Flujo visual del caso

```text
main
 │
 ├── feat/iterativo
 │       │
 │       ├── commit local
 │       ├── push a GitHub
 │       └── PR #1 → main
 │              ├── revisión
 │              ├── discusión
 │              └── no fusionado
 │
 ├── feat/recursivo
 │       │
 │       ├── commit local
 │       ├── push a GitHub
 │       └── PR #2 → main
 │              ├── revisión
 │              ├── discusión
 │              ├── aprobación
 │              └── merge a main
 │
 └── feat/funcional
         │
         ├── commit local
         ├── push a GitHub
         └── PR #3 → main
                ├── revisión
                ├── discusión
                └── cerrado sin fusionar

main final = versión recursiva
tag final = v1.0.0
