# Herramienta utilizada: Claude Code

# Prompts para el diseño del sistema LTI (ATS)

## Prompt 0: Instrucciones Generales del Sistema

```
Vas a diseñar un sistema ATS (Applicant-Tracking System) llamado LTI siguiendo estos prompts secuencialmente.

REGLAS GENERALES:
- Respuestas específicas y concisas (máximo 50 líneas por sección de texto)
- Diagramas compactos y legibles (máximo 8-10 elementos por diagrama)
- Scope del sistema: PYME (50-200 empleados), funcionalidad core sin features avanzadas
- Ejecutar prompts en orden secuencial (1 → 9)
- Cada prompt genera una sección del documento final
- El documento final debe ser en formato Markdown (.md)
- El documento completo no debe exceder 800 líneas en total
- Los diagramas deben ser legibles sin zoom
- Enfócate en funcionalidad CORE, no en features avanzadas

FORMATO DEL DOCUMENTO FINAL:
- Archivo: LTI-LDLB.md
- Formato: Markdown con secciones claras
- Estructura: Título, índice, secciones por cada prompt, diagramas embebidos
- Estilo: Profesional, técnico, conciso

Confirma que has entendido estas instrucciones antes de continuar con los siguientes prompts.
```

---

## Prompt 1: Investigación y Propuesta de Valor

```
Eres un product manager senior con experiencia en ATS y HRTech.

Analiza brevemente:
1. ¿Qué es un ATS y sus 5 funcionalidades core prioritarias?
2. 3 beneficios concretos de implementar un ATS moderno
3. Nombra 3 ATS populares (con 1 fortaleza y 1 debilidad cada uno)
4. Propón 3 características diferenciadoras para LTI enfocadas en:
   - Eficiencia para HR
   - Colaboración en tiempo real
   - Automatización con IA

Describe cada característica con: nombre, valor añadido y ventaja competitiva (máximo 3 líneas cada una).

Total de respuesta: máximo 40 líneas.
```

---

## Prompt 2: Lean Canvas

```
Eres un experto en Lean Startup.

Crea un Lean Canvas CONCISO para LTI (ATS enfocado en eficiencia, colaboración en tiempo real y IA) con:

1. Problema (top 3 específicos)
2. Segmentos de clientes (1-2 principales)
3. Propuesta de valor única (1 frase)
4. Solución (top 3 características)
5. Canales (2-3 principales)
6. Flujos de ingresos (modelo principal)
7. Estructura de costes (3 categorías principales)
8. Métricas clave (3 KPIs)
9. Ventaja diferencial (1-2 puntos)

Genera también un diagrama Mermaid COMPACTO del Lean Canvas (sin sobrecargar visualmente).

Total de respuesta: máximo 80 líneas (incluyendo diagrama).
```

---

## Prompt 3: Casos de Uso Principales

```
Eres un analista de software especializado en ATS.

Para LTI (ATS con enfoque en eficiencia, colaboración y IA para PYMEs):

1. Lista los 3 casos de uso MÁS CRÍTICOS del sistema
   - Identifica el actor principal de cada uno
   - Asigna prioridad (crítica)

2. Para cada caso de uso detalla:
   - Nombre
   - Actor(es)
   - Descripción (3-4 líneas)
   - Flujo principal (5-7 pasos máximo)
   - 1 punto donde la IA asiste

3. Genera un diagrama UML de casos de uso en PlantUML:
   - 4 actores máximo (Candidato, Reclutador, Manager, Sistema IA)
   - Solo los 3 casos de uso críticos
   - Relaciones básicas (include/extend solo si es esencial)
   - Diagrama limpio y legible

Total de respuesta: máximo 100 líneas (incluyendo diagrama)
```

---

## Prompt 4: Modelo de Datos

```
Eres un arquitecto de bases de datos experto en sistemas HR.

Para el ATS LTI (funcionalidad core: gestión de candidatos, vacantes, aplicaciones, evaluaciones y colaboración):

1. Define las 5 ENTIDADES PRINCIPALES del modelo de datos:
   - Nombre de entidad
   - 5-6 atributos esenciales (nombre: tipo)
   - Clave primaria
   - Relaciones con otras entidades (cardinalidad)

2. Crea un diagrama ER en Mermaid:
   - Solo las 5 entidades principales
   - Atributos clave (no todos)
   - Relaciones con cardinalidad
   - Diagrama COMPACTO y claro (evita saturación visual)

Enfócate en el modelo mínimo viable para las funcionalidades core.

Total de respuesta: máximo 100 líneas (incluyendo diagrama).
```

---

## Prompt 5: Arquitectura de Alto Nivel

```
Eres un arquitecto de software senior especializado en SaaS.

Diseña la arquitectura de alto nivel para LTI (ATS para PYMEs con IA, colaboración en tiempo real):

1. Patrón de arquitectura recomendado (monolito modular o microservicios ligeros) con justificación breve

2. Componentes principales (máximo 6-8):
   - Frontend
   - Backend/APIs
   - Servicios core (especifica 3-4)
   - Base de datos
   - Servicios auxiliares (caché, colas, IA)

3. Stack tecnológico recomendado (1 opción por capa)

4. 2-3 integraciones externas críticas

5. 2 consideraciones de seguridad esenciales

Mantén el diseño pragmático y escalable para una PYME en crecimiento.

Total de respuesta: máximo 60 líneas.
```

---

## Prompt 6: Diagrama de Arquitectura

```
Eres un arquitecto de soluciones experto en diagramación.

Crea un diagrama de arquitectura en Mermaid (flowchart o C4Context) para LTI que muestre:

- Cliente (Web App)
- API Gateway
- 3-4 servicios backend principales:
  * Servicio de Autenticación
  * Servicio de Gestión de Candidatos
  * Servicio de Evaluación
  * Servicio de IA/Automatización
- Base de datos principal
- Caché (Redis)
- Cola de mensajes
- 2 servicios externos (Email, Job Boards)

El diagrama debe ser LIMPIO, COMPACTO y mostrar flujos de comunicación básicos.
Evita sobrecargar con detalles innecesarios.

Total de respuesta: máximo 80 líneas (principalmente diagrama).
```

---

## Prompt 7: Diagrama C4 - Nivel 1 (Contexto)

```
Eres un experto en el modelo C4.

Crea el diagrama de Contexto (nivel 1) del modelo C4 para LTI en PlantUML con C4-PlantUML.

Incluye:
- Sistema LTI (centro)
- 3 tipos de usuarios: Candidato, Reclutador, Hiring Manager
- 3-4 sistemas externos: Email, Job Boards, Calendario, Servicio IA
- Relaciones y flujos principales

Diagrama COMPACTO con descripciones de 1 línea por elemento.

Total de respuesta: máximo 70 líneas (principalmente diagrama).
```

---

## Prompt 8: Diagrama C4 - Nivel 2 (Contenedores)

```
Eres un arquitecto de software experto en C4.

Crea el diagrama de Contenedores (nivel 2) del modelo C4 para LTI en PlantUML con C4-PlantUML.

Descompón LTI en:
- Web App (React/Vue)
- API Gateway
- 4 servicios backend principales:
  * Auth Service
  * Candidate Management Service
  * Evaluation Service
  * AI/Automation Service
- Base de datos PostgreSQL
- Redis Cache
- Message Queue

Indica tecnología de cada contenedor y comunicación entre ellos.
Diagrama COMPACTO (máximo 8-10 contenedores).

Total de respuesta: máximo 90 líneas (principalmente diagrama).
```

---

## Prompt 9: Verificación de Integridad del Documento

```
Eres un arquitecto de software senior y revisor técnico experto.

Revisa el documento completo generado (LTI-LDLB.md) y verifica:

1. COHERENCIA Y CONSISTENCIA:
   - ¿El Lean Canvas está alineado con las características diferenciadoras propuestas?
   - ¿Los casos de uso reflejan las funcionalidades descritas en la propuesta de valor?
   - ¿El modelo de datos soporta todos los casos de uso principales?
   - ¿La arquitectura propuesta puede implementar los casos de uso y el modelo de datos?
   - ¿Los diagramas C4 son consistentes con el diagrama de arquitectura?

2. COMPLETITUD:
   - ¿Se han cubierto todas las secciones requeridas?
   - ¿Faltan elementos críticos en alguna sección?
   - ¿Los diagramas incluyen todos los componentes mencionados en el texto?

3. CALIDAD TÉCNICA:
   - ¿La arquitectura es apropiada para el scope definido (PYME 50-200 empleados)?
   - ¿El stack tecnológico es coherente y moderno?
   - ¿Las decisiones técnicas están justificadas?

4. FORMATO Y PRESENTACIÓN:
   - ¿El documento está en formato Markdown correcto?
   - ¿El total de líneas está dentro del límite de 800?
   - ¿Los diagramas son legibles y compactos?
   - ¿La estructura es clara y profesional?

INSTRUCCIONES:
- Proporciona un resumen ejecutivo de la verificación (10 líneas máximo)
- Lista 3-5 hallazgos críticos (si existen) con sugerencias de corrección
- Indica si el documento está APROBADO o REQUIERE AJUSTES
- Si requiere ajustes, proporciona las correcciones necesarias

Total de respuesta: máximo 50 líneas.
```
