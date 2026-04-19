# Sistema Automático de Diagnóstico de Datos

Pipeline de automatización que entrega diagnósticos personalizados
a emprendedoras según su nivel de madurez con los datos,
sin intervención manual.

## Problema que resuelve

Las emprendedoras que se digitalizan no saben qué datos medir.
Este sistema las clasifica automáticamente y les entrega
las métricas exactas que necesitan según su situación.

## Cómo funciona

1. La emprendedora llena un formulario de 8 preguntas (Google Forms)
2. n8n detecta la nueva respuesta en menos de 1 minuto
3. Un nodo IF clasifica su perfil: Tipo A o Tipo D
4. Gmail envía un diagnóstico personalizado con sus métricas clave
5. Cada diagnóstico queda registrado en Google Sheets

## Stack

| Herramienta   | Rol                            | Costo  |
|---------------|--------------------------------|--------|
| Google Forms  | Captura de información         | Gratis |
| Google Sheets | Trigger + base de datos        | Gratis |
| n8n Cloud     | Motor de automatización        | Gratis |
| Gmail         | Entrega del diagnóstico        | Gratis |

## Casos de referencia

Ver `docs/auditorias_datos_emprendedoras.pdf` —
3 auditorías completas que documentan la lógica de clasificación
y las recomendaciones por tipo de cliente.

## Cómo usar este flujo

1. Importa `workflow/diagnostico_automatico.json` en tu n8n
2. Conecta tus credenciales de Google y Gmail
3. Crea tu copia del formulario con las preguntas en `forms/`
4. Activa el workflow

## Autor

[Eliana Orozco] · Bogotá, Colombia
[LinkedIn](https://www.linkedin.com/in/elianaorozco/)
[GitHub](https://github.com/Eliana23or)