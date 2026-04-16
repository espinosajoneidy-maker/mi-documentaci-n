# Bloque 2: Optimización Síncrona y Asíncrona (CE3.6.2)

## 16. Diferencia entre operación síncrona y asíncrona
- Síncrona: se ejecuta paso a paso y bloquea el proceso.
- Asíncrona: permite continuar ejecutando otras tareas mientras espera una respuesta.

## 17. ¿Por qué el código bloqueante es perjudicial?
Porque detiene el renderizado del DOM y hace que la página se sienta lenta o congelada.

## 18. async y await en JavaScript
- async define una función asíncrona
- await espera el resultado de una promesa sin bloquear el programa

## 19. ¿Qué es una Promise?
Es un objeto que representa una operación futura.
Estados:
- Pending
- Fulfilled
- Rejected

## 20. async vs defer en scripts
- async: carga el script de forma independiente
- defer: espera a que el HTML cargue completamente

## 21. Lazy Loading
Técnica que carga recursos solo cuando son necesarios.

---

## 22. Critical Rendering Path
Es el proceso que sigue el navegador para convertir HTML, CSS y JS en una página visible.

## 23. Compresión (Gzip/Brotli)
Reduce el tamaño de los archivos para que carguen más rápido.

## 24. Evitar congelamiento de interfaz
Usar programación asíncrona o Web Workers.

## 25. Web Worker
Permite ejecutar código en segundo plano sin bloquear la interfaz.

## 26. Minificación
Eliminar espacios y caracteres innecesarios en código CSS y JS.

## 27. Core Web Vitals
Son métricas de Google para medir experiencia del usuario:
- LCP
- FID
- CLS

## 28. Exceso de peticiones HTTP
Aumenta el tiempo de carga y reduce el rendimiento.

## 29. Debounce
Técnica que limita la frecuencia de ejecución de una función.

## 30. Cache-Control
Permite almacenar recursos en caché para acelerar cargas futuras.

## 31. Prefetching
Carga recursos antes de que el usuario los necesite.

## 32. Tree Shaking
Elimina código no usado en el bundle final.

## 33. Optimización con librerías pesadas
- Cargar solo lo necesario
- Usar lazy loading
- Usar versiones ligeras

---

## Diagrama de ejecución asíncrona

```mermaid
sequenceDiagram
Usuario->>UI: Acción
UI->>API: Request
API-->>UI: Respuesta (async)
UI-->>Usuario: Actualiza vista sin bloquear
```
