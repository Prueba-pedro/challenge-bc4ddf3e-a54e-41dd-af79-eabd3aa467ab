# Implementación de Autenticación JWT en una API REST

La empresa de servicios financieros necesita implementar un sistema de autenticación robusto para su API REST que gestiona las transacciones de los clientes. El objetivo es asegurar que solo los usuarios autorizados puedan acceder a los datos sensibles. Deberás implementar la autenticación utilizando JWT (JSON Web Tokens) en una API REST. Los actores involucrados son el cliente (usuario final), el servidor de autenticación (que emite los tokens) y el API REST (que valida los tokens). La API debe manejar la emisión y validación de tokens, así como la gestión de sesiones. Los tokens deben ser válidos por un máximo de 24 horas y deben ser renovados automáticamente si el usuario realiza una acción dentro de ese periodo. La API debe ser capaz de manejar un mínimo de 1000 solicitudes por segundo con una latencia máxima de 500ms.

## Informacion General

| Campo | Valor |
|-------|-------|
| **Tema** | Implementar autenticacion JWT en una API REST con Spring Security |
| **Nivel** | junior-l1 |
| **Tipo** | practical |
| **Tiempo estimado** | 8 horas |

## Fases del Reto

### Fase 0: Configuración del Proyecto

**Objetivo:** Obtener el proyecto base funcional enviando el Código Base a un asistente de IA, que lo analizará, corregirá errores y generará un ZIP listo para usar.

**Tiempo estimado:** 15-30 minutos

**Instrucciones:**

- Asegúrate de tener instalado para ejecutar el proyecto: Un IDE o editor de código.
- Copia todo el contenido del campo **Código Base** de este reto — incluyendo el texto de instrucciones que aparece al inicio.
- Abre un asistente de IA (Claude en claude.ai, ChatGPT o Gemini — se recomienda Claude), pega el contenido copiado en el chat y envíalo.
- El asistente analizará los archivos, corregirá errores y generará un archivo ZIP descargable. Descárgalo y extráelo en la carpeta donde quieras trabajar.
- Verifica que el proyecto arranca sin errores.

**Entregable:** El proyecto compila/arranca sin errores.

<details>
<summary>Pistas de conocimiento</summary>

- Copia el Código Base completo incluyendo el texto de instrucciones al inicio — esas instrucciones le indican al asistente exactamente qué hacer con los archivos.
- Si el asistente no genera el ZIP automáticamente al terminar el análisis, escríbele: "genera el ZIP ahora".
- Si el proyecto tiene errores al arrancar, comparte el mensaje de error con el mismo asistente para que lo corrija.

</details>

### Fase 1: Configuración inicial del proyecto

**Objetivo:** Configurar el proyecto para soportar la autenticación JWT.

**Tiempo estimado:** 2 horas

**Instrucciones:**

- Identificar las dependencias necesarias para la autenticación JWT.
- Configurar el proyecto para soportar la autenticación JWT.

**Entregable:** Proyecto configurado para soportar la autenticación JWT.

<details>
<summary>Pistas de conocimiento</summary>

- Investigar sobre la estructura de un JWT.
- Entender la diferencia entre autenticación y autorización.

</details>

### Fase 2: Implementación de la emisión de tokens

**Objetivo:** Implementar la lógica para emitir tokens JWT.

**Tiempo estimado:** 3 horas

**Instrucciones:**

- Implementar el endpoint para la autenticación del usuario y la emisión del token.
- Asegurar que el token contenga la información necesaria para la autorización.

**Entregable:** Endpoint funcional para la autenticación del usuario y la emisión del token JWT.

<details>
<summary>Pistas de conocimiento</summary>

- Entender la estructura de un JWT y cómo se emite.
- Asegurarse de que el token contenga la información necesaria para la autorización.

</details>

### Fase 3: Implementación de la validación de tokens

**Objetivo:** Implementar la lógica para validar tokens JWT.

**Tiempo estimado:** 3 horas

**Instrucciones:**

- Implementar el middleware para validar los tokens en las solicitudes.
- Asegurar que los tokens caducados o inválidos sean rechazados.

**Entregable:** Middleware funcional para validar tokens JWT en las solicitudes.

<details>
<summary>Pistas de conocimiento</summary>

- Entender cómo se valida un JWT.
- Asegurarse de que los tokens caducados o inválidos sean rechazados.

</details>

## Dimensiones Evaluadas

- **queEs**: ¿Qué es un JWT y cómo se utiliza en la autenticación?
- **paraQueSirve**: ¿Para qué sirve la autenticación JWT en una API REST?
- **comoSeUsa**: ¿Cómo se implementa la emisión y validación de tokens JWT en una API REST?
- **erroresComunes**: ¿Cuáles son los errores comunes al implementar la autenticación JWT y cómo se pueden evitar?

## Criterios de Evaluacion

- Configuración correcta del proyecto para soportar la autenticación JWT.
- Implementación correcta del endpoint para la emisión de tokens JWT.
- Implementación correcta del middleware para la validación de tokens JWT.
- Manejo adecuado de errores y excepciones en la implementación.

---

*Reto generado automaticamente por Challenge Generator - Pragma*
