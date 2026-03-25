[Context7](https://github.com/upstash/context7) es un servidor [MCP](https://www.thoughtworks.com/es-es/radar/platforms/model-context-protocol-mcp) que aborda las imprecisiones en el código generado por IA. Mientras los LLMs dependen de datos de entrenamiento desactualizados, Context7 garantiza que generen código preciso, actualizado y específico para la versión de las bibliotecas y frameworks utilizados en un proyecto. Lo consigue extrayendo la documentación más reciente y ejemplos de código funcional directamente de los repositorios de código fuente de los frameworks e inyectándolos en la ventana de contexto del LLM en el momento del prompt. En nuestra experiencia, Context7 ha reducido significativamente las alucinaciones de código y la dependencia de datos de entrenamiento obsoletos. Puede configurarse con editores de código con IA como Claude Code, Cursor o VS Code para generar, refactorizar o depurar código dependiente de frameworks.

Fuente:
https://www.thoughtworks.com/es-es/radar/tools/context7

Para configurarlo en Antigravity:
```json
{
  "mcpServers": {
    "context7": {
      "serverUrl": "https://mcp.context7.com/mcp",
      "headers": {
        "CONTEXT7_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```
Fuente: https://context7.com/docs/resources/all-clients#google-antigravity

Ver dashboard: https://context7.com/dashboard