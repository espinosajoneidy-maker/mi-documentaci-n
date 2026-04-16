# Bloque 1: Monitoreo, APIs y Seguridad (CE3.6.1)

## 1. ¿Qué métrica es fundamental para medir la latencia de una API?
El **tiempo de respuesta (Response Time)**, ya que indica cuánto tarda la API en responder a una solicitud.

## 2. ¿Cuál es la principal diferencia entre un error 401 y un 403 en OAuth?
- 401: El usuario no está autenticado o el token es inválido.
- 403: El usuario está autenticado pero no tiene permisos.

## 3. Define qué es el "Tiempo de Respuesta" y por qué afecta al SEO.
Es el tiempo que tarda un servidor en responder una solicitud.  
Afecta al SEO porque las páginas lentas empeoran la experiencia del usuario y bajan en los rankings.

## 4. ¿Qué herramienta de navegador usarías para inspeccionar fallos de carga en una librería externa?
Las **DevTools del navegador**, en la pestaña “Network” o “Console”.

## 5. ¿Cómo puede un error de JavaScript detener una página?
Si ocurre un error no controlado, el código deja de ejecutarse y puede bloquear la renderización de la página.

## 6. ¿Qué es el manejo de errores (Try-Catch)?
Es una estructura que permite capturar errores y evitar que el programa se detenga completamente.

## 7. ¿Qué función cumple el Access Token en OAuth?
Permite acceder a recursos protegidos sin exponer credenciales del usuario.

## 8. ¿Para qué sirve el Refresh Token?
Sirve para generar nuevos Access Tokens sin pedir nuevamente login.

## 9. ¿Cómo influye el peso de una librería en el LCP?
Mientras más pesada sea, más tarda en cargar la página, aumentando el Largest Contentful Paint.

## 10. ¿Qué es un Endpoint?
Es una URL donde una API recibe solicitudes y devuelve respuestas.

## 11. Estrategia contra inyección en APIs
Validar y sanitizar todos los datos de entrada antes de procesarlos.

## 12. ¿Qué significa error 502?
Significa que un servidor intermedio recibió una respuesta inválida del servidor principal.

## 13. ¿Por qué validar datos de terceros?
Para evitar errores, ataques o datos corruptos en la aplicación.

## 14. ¿Qué es la tasa de error?
Es el porcentaje de solicitudes que fallan dentro de una API o sistema.

## 15. ¿Cómo ayuda HTTPS en OAuth?
Cifra la comunicación, evitando robo de tokens o credenciales.

---

## Diagrama de flujo de una API

```mermaid
sequenceDiagram
Usuario->>Frontend: Solicitud
Frontend->>Servidor API: Request
Servidor API-->>Frontend: Respuesta
Frontend-->>Usuario: Muestra resultado
```
