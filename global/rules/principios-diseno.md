---
paths:
  - "**/*.{ts,tsx,js,jsx,mjs,cjs,vue,svelte,py,go,rs,java,kt,cs,rb,php,swift,dart,ex,exs,scala}"
  - "**/*.{sql,prisma,graphql,proto}"
  - "**/migrations/**"
---
# Diseño de código y datos

<!-- Si este resumen y el contrato chocan, manda el contrato. Revisado por el consultor (Fable) 2026-12-02. -->
Base de todo desarrollo, agnóstica de stack. Canónico: `contracts/engineering-baseline.md` §12 en `~/Dev/alyp-studio/coding_practices_alyp`. Cada viñeta es un MUST salvo que diga "preferí".

## Tipos
- Cada dato con su tipo nativo al guardar y procesar; en intercambio, formato estándar (ISO 8601 con desplazamiento, UTF-8) convertido en el borde.
- Instante en UTC; fecha de calendario sin hora; momento futuro en hora local = hora local + zona, no UTC. La zona del usuario solo al mostrar.
- Dinero en decimal exacto o entero de unidad mínima, con su moneda y un único punto de redondeo; nunca flotante. Conjuntos cerrados como enumeración o catálogo, nunca texto libre.
- Estados ilegales irrepresentables: obligatorio por defecto, restricciones en la capa de datos, variantes en vez de banderas combinables. Sin centinelas (-1, "", "N/A") para la ausencia.
- Preferí: tamaño según el rango previsto, unidad en el nombre (`duracion_ms`), tipos semánticos para IDs, texto normalizado antes de comparar.

## Entradas e idempotencia
- Convertí en el borde y confiá en el tipo: toda entrada externa se convierte una sola vez; adentro nunca circula el dato crudo.
- Nada concatenado: consultas, comandos y plantillas por parámetros; rutas e identificadores contra lista de permitidos. Lo que varía por entorno o tenant va a configuración validada al arrancar; lo demás, constante con nombre.
- Operación con efectos repetible desde afuera = idempotente por naturaleza o con clave + restricción de unicidad. Nunca check-then-act sin bloqueo; crear o actualizar atómico.
- Consumidores de mensajes y jobs toleran entrega al menos una vez. Las lecturas no modifican estado de dominio.
- Escritura concurrente con control explícito (versión o bloqueo); "último gana" solo documentado.

## Contextos y diseño
- Transacciones cortas, sin E/S externa adentro; el efecto externo se registra en la misma transacción y se entrega después. Todo recurso se libera aun ante error. Sin datos de petición o tenant en estado de proceso.
- Contexto (traza, identidad, tenant, plazo) por un único mecanismo, fijado en el borde; plazo y cancelación se propagan.
- Variantes exhaustivas: una variante nueva sin manejar falla en compilación o test; la rama por defecto falla, no absorbe. Sin referencias polimórficas "tipo + id" sin integridad.
- Errores nunca silenciados; el esperado lleva código de dominio, la falla se propaga con su causa a un único punto de manejo.
- Una sola fuente de verdad por regla o constante; lo derivable se deriva. Se evita duplicar conocimiento, no texto.
- Preferí: composición sobre herencia, mapa de estrategias sobre condicionales por tipo, núcleo puro con efectos en los bordes, inmutabilidad, regla de tres, refactor separado del cambio de comportamiento.

## Rendimiento y esquema
- Límites explícitos en entradas, respuestas, concurrencia y tiempos de espera. Sin E/S por elemento en un bucle: por lote. Cache solo con invalidación definida.
- Preferí: medir antes de optimizar, paginación por cursor con orden determinista, flujo o lotes para conjuntos grandes, trabajo lento fuera de la petición.
- Esquemas de datos, mensajes y eventos con expand/contract: nunca rompen la versión en producción.

## Cumplimiento
- Si una tarea te obliga a romper un MUST, no lo decidas solo: devolvelo al orquestador o al usuario, con ADR si se acepta.
