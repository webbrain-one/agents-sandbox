# Agents Sandbox

**Todo el poder para tus agentes. Total seguridad para tu máquina.**

El mejor entorno de ejecución para tus agentes de IA.

<details>
<summary><b>El dilema de los permisos al ejecutar agentes de IA localmente</b></summary>

Cada agente de IA que se ejecuta hoy en una máquina personal se enfrenta al mismo dilema sin salida. Si utilizas Claude Code o Codex, ya conoces la dinámica: el agente está a mitad de una tarea y aparecen una docena de diálogos de permisos. Haces clic en `Yes` hasta que se te adormecen los dedos. O cambias a `Yes always` y pasas el resto del día preguntándote si el agente acaba de hacer un `rm -rf` de algo importante.

Claude Code y Codex ofrecen capacidades similares a un sandbox que te permiten configurar los niveles de permisos, pero en la práctica se resumen en dos opciones:

<p align="center">
<img width="600" src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/en/images/contrast-v3.png" alt="The Dilemma: Lock Down Permissions or Open Everything">
</p>

Esta es exactamente la razón por la que los Mac Mini despegaron en la comunidad de agentes de IA. La gente empezó a comprar una máquina dedicada solo para el agente; de esa manera, incluso si destruye algo, son los archivos del agente, no los tuyos. Tiene sentido, excepto que ahora tienes una computadora entera extra.

Si le das a Claude Code permisos totales (`claude --dangerously-skip-permissions`), te encuentras con el propio aviso de Anthropic: ejecútalo únicamente en un sandbox o VM, porque los comandos peligrosos se ejecutarán sin preguntar. La opción predeterminada es rechazar y salir. Puedes ignorar la advertencia y ejecutarlo directamente sobre el hardware (bare metal), pero si algo se rompe, es responsabilidad tuya.

<p align="center">
<img width="600" src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/zh-CN/images/claude_code_reminder.jpg" alt="Claude Code reminder">
</p>

</details>

## ¿Qué es lo más importante al ejecutar agentes de IA localmente?

<p align="center">
<img width="600" src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/en/images/feature-cards.png" alt="Six Core Capabilities">
</p>

Ese es el problema que resuelve **Agents Sandbox**. El trato es este: dale al agente permisos totales mientras mantienes tu máquina completamente segura. Dejas de vigilar al agente constantemente. Todo tu flujo de trabajo se resume en dos cosas: pulsar "Yes Always" y describir lo que quieres.

<p align="center">
<img src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/zh-CN/images/2_keyboards.png" alt="Agents Sandbox Keyboard: Just Hit Yes Always">
</p>

## Mismo flujo de trabajo, cero coste adicional

Agents Sandbox no cambia tu flujo de trabajo. Antes era un comando; sigue siendo un comando. La única diferencia: el agente se ejecuta dentro de un sandbox aislado en lugar de en tu host.

```bash
# Install agents-sandbox (requires Docker and curl)
curl -fsSL https://agents-sandbox.com/install.sh | bash

# Run Claude Code in an isolated sandbox with full permissions
# Equivalent to: claude --dangerously-skip-permissions
agbox claude

# Run Codex in an isolated sandbox with full permissions
# Equivalent to: codex --dangerously-bypass-approvals-and-sandbox
agbox codex
```

El mismo comando único, pero ahora el agente está en un sandbox y tu host permanece intacto.

<p align="center">
<img src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/en/images/terminal-comparison-en-side-by-side.gif" alt="Sandbox Create → Agent Execute → Results → Sandbox Destroy">
</p>

Esto no es simplemente "levantar un contenedor de Docker". A diferencia de los sandboxes integrados, Agents Sandbox monta automáticamente el código de tu proyecto y despliega un runtime preconfigurado, y notarás la diferencia de inmediato. Cuando la tarea termina, se autodestruye; consulta [Why Not Built-in Sandboxes?](docs/why_not_builtin_sandboxes.md) para ver la comparación completa.

## Modelo de Seguridad

**El sandbox está totalmente aislado del host. Sin excepciones.**

<p align="center">
<img src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/en/images/security-model.png" alt="Security Model: Host and Sandbox Isolation">
</p>

El acceso a la red del host está desactivado por defecto y se mantendrá así, por diseño, no por descuido.

¿Necesitas una base de datos o un caché para tu agente? Levanta un Companion Container: un tipo de contenedor integrado en Agents Sandbox que comparte la red aislada del sandbox, pero que sigue sin poder alcanzar tu host. Tu sandbox y sus compañeros pueden comunicarse libremente entre sí mientras permanecen completamente aislados de todo lo demás. Detalles completos en [Isolation and Security](docs/isolation_and_security.md).

Un sandbox en tu propia máquina te ofrece el mismo aislamiento que un servidor en la nube remoto, pero sin la latencia, el coste o los dolores de cabeza de la residencia de datos.

<details>
<summary><b>Tus suscripciones actuales funcionan directamente</b></summary>

Los sandboxes en la nube te cobran dos veces: computación por hora y tokens por millón. Ya estás pagando a Anthropic por los tokens. ¿Por qué pagarle a alguien más por un servidor solo para usarlos?

Agents Sandbox invierte ese modelo. Los sandboxes se ejecutan localmente en Docker: coste de infraestructura cero. Tu suscripción a Claude Max o Codex Pro funciona directamente dentro del sandbox. Sin claves de API adicionales. Sin facturación por token. Para los usuarios intensivos, esto significa dinero real que vuelve a tu bolsillo cada mes.

</details>

<details>
<summary><b>Escenarios del mundo real</b></summary>

<p align="center">
<img width="600" src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/en/images/scenario-1.png" alt="Scenario 1: Agent Codes at Full Speed, Zero Confirmation Interrupts">
</p>

<br/>
<br/>
<br/>

<p align="center">
<img width="600" src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/en/images/scenario-2.png" alt="Scenario 2: Multiple Isolated Instances in Parallel">
</p>

<br/>
<br/>
<br/>

<p align="center">
<img width="600" src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/en/images/scenario-3.png" alt="Scenario 3: Ephemeral Lifecycle — Destroyed When Done">
</p>

</details>

<details>
<summary><b>Más que un simple contenedor</b></summary>

Agents Sandbox no es un simple wrapper sobre `docker run`. Es un plano de control de sandboxes diseñado específicamente para agentes de IA; funciona directamente para el desarrollo cotidiano y escala hasta la integración total en una plataforma:

<p align="center">
<img width="500" src="https://raw.githubusercontent.com/DaladaLee/blogs/main/agents-sandbox/2026-04-01-introducing-agents-sandbox/en/images/not-just-container.png" alt="Seven Key Features: Runtime, Mount/Copy, Credential Injection, Companion Containers, YAML Config, SDK, Auto Cleanup">
</p>

¿Recuerdas aquel Mac Mini? No lo necesitas. Una sola instalación de Docker, un comando, y tu agente obtiene permisos totales dentro de un sandbox que jamás podrá tocar tu host.

</details>

<details>
<summary><b>Acceso Programático (Python SDK)</b></summary>

Para control programático, utiliza el SDK de Python:

```python
import asyncio

from agents_sandbox import AgentsSandboxClient

async def main() -> None:
    async with AgentsSandboxClient() as client:
        sandbox = await client.create_sandbox(
            image="ghcr.io/agents-sandbox/coding-runtime:latest",
        )
        try:
            result = await client.run(
                sandbox.sandbox_id,
                ("python", "-c", "print('hello from sandbox')"),
            )
            print(result.stdout_log_path)
        finally:
            await client.delete_sandbox(sandbox.sandbox_id)


asyncio.run(main())
```

Para ver ejemplos completos, consulta `examples/`.

</details>

<details>
<summary><b>Estructura del Repositorio</b></summary>

- Los puntos de entrada de Go se encuentran en `cmd/`
- La implementación del runtime está organizada en `internal/`
- Los archivos fuente del protocolo están en `api/proto/`
- El SDK de Python se encuentra en `sdk/python/`
- El activo de la imagen base mínima del runtime está en `images/base-runtime/`
- El activo de la imagen del runtime de codificación alineado al home está en `images/coding-runtime/`
- Los ejemplos se encuentran en `examples/`

</details>
