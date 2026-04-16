# Bloque 3: Documentación e Ilustración Gráfica (CE3.6.3)

## 34. Importancia de un diagrama de secuencia en una API
Permite entender cómo se comunican los diferentes componentes paso a paso.

## 35. Elementos de una documentación técnica útil
- Descripción del sistema
- Endpoints o funciones
- Ejemplos de uso
- Errores comunes
- Diagramas

## 36. Conexión entre HTML y elemento programable
Se puede representar como la interacción entre el DOM y scripts que actualizan elementos dinámicamente.

## 37. Herramientas para diagramas
- Lucidchart
- Miro
- Draw.io

## 38. Importancia de comunicar cambios técnicos
Permite que el equipo de diseño y backend trabajen de forma coordinada sin errores.

## 39. ¿Qué es README.md?
Es el archivo principal de documentación de un proyecto. Explica qué hace el proyecto y cómo usarlo.

## 40. Documentar funciones de manejo de errores
Se documenta explicando parámetros, retorno y posibles errores.

## 41. Mockup técnico vs diseño visual
- Mockup técnico: estructura funcional del sistema
- Diseño visual: apariencia estética

## 42. Importancia de documentar parámetros de API
Evita errores de uso y facilita la integración.

## 43. Uso de comentarios JSDoc
Permite documentar funciones para que otros desarrolladores las entiendan fácilmente.

## 44. Mejor gráfico para autenticación
Un diagrama de secuencia.

## 45. Presentar informe de rendimiento
Usando gráficos simples y explicaciones claras de métricas como Lighthouse.

---

## Diagrama de comunicación frontend-backend

```mermaid
sequenceDiagram
Frontend->>Backend: Solicita datos
Backend->>BaseDeDatos: Consulta
BaseDeDatos-->>Backend: Respuesta
Backend-->>Frontend: Datos
Frontend-->>Usuario: Renderiza información
```
