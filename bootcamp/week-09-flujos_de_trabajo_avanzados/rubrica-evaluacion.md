# Rúbrica de Evaluación - Semana 9: Flujos de Trabajo Avanzados

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Evidencia de Conocimiento (30%)

| Criterio | Excelente (100%) | Bueno (80%) | Suficiente (60%) | Insuficiente (0%) |
|----------|------------------|-------------|-------------------|--------------------|
| Quickfix vs Location list | Diferencia ámbito, persistencia y casos de uso | Diferencia ámbito básico | Confunde los conceptos | No los conoce |
| :argdo batch processing | Explica el flujo y precauciones (hidden, confirm) | Describe el flujo básico | Sabe que existe | No lo conoce |
| Flujo de refactorización | Describe paso a paso con comandos específicos | Describe pasos sin comandos | Descripción vaga | No sabe |

## Evidencia de Desempeño (40%)

| Criterio | Excelente (100%) | Bueno (80%) | Suficiente (60%) | Insuficiente (0%) |
|----------|------------------|-------------|-------------------|--------------------|
| Buscar con :grep/:vimgrep | Encuentra todas las ocurrencias, usa quickfix | Encuentra la mayoría | Parcial | No sabe usar |
| Navegar quickfix | Usa :cnext/:cprev/:copen fluidamente | Usa :cnext/:cprev | Solo :copen | No navega |
| Corregir errores con :make | Ejecuta make, lee quickfix, corrige y recompila | Flujo parcial | Solo ejecuta make | No completa |

## Evidencia de Producto (30%)

| Criterio | Excelente (100%) | Bueno (80%) | Suficiente (60%) | Insuficiente (0%) |
|----------|------------------|-------------|-------------------|--------------------|
| Documentación del flujo | 6 pasos documentados con capturas y comandos exactos | 4-5 pasos | 2-3 pasos | No entregada |
| Refactorización con :argdo | Cambios correctos en todos los archivos | Cambios con 1-2 errores | Errores múltiples | No completada |
| Uso de fugitive | Commits atómicos, mensajes descriptivos | Commits funcionales | Commits genéricos | Sin commits |
| Quickfix workflow | Evidencia de navegación y corrección desde quickfix | Evidencia parcial | Sin evidencia | No usado |
