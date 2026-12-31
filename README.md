# itsjustmy.blog para tu agente · for your agent

[Español](#español) · [English](#english)

---

## Español

### Qué es

Un plugin para agentes (Grok Bot y Cursor) que conecta tu blog de [itsjustmy.blog](https://itsjustmy.blog) con el **servidor MCP oficial** (`https://itsjustmy.blog/mcp`). No hace falta instalar nada: el agente lista y lee posts, crea y edita borradores, consulta métricas, lee o cambia la apariencia y el perfil, y publica solo cuando tú lo pides.

Incluye dos skills: `itsjustmy-mcp` (vía principal) e `itsjustmy-cli` (compañera opcional para la terminal y para subir imágenes o portadas desde archivos locales).

Las acciones de escritura y publicación respetan el plan activo y los scopes del token.

### Cómo instalar el plugin

- **Desde el marketplace:** busca "itsjustmy.blog" en el marketplace de Grok Bot o de Cursor e instálalo. *(Disponible cuando el plugin sea aprobado.)* Envío: [https://cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).
- **Local, para probarlo:** copia esta carpeta a `~/.cursor/plugins/local/itsjustmy/`.

#### Token del agente

1. Entra en el panel de [itsjustmy.blog](https://itsjustmy.blog) → **Ajustes → Escritores → Tokens del agente**, o ejecuta `itsjustmy login`.
2. Crea un token. El secreto empieza por `itsjustmy_` y se muestra una sola vez.
3. Al instalar el plugin, configura la variable **`ITSJUSTMY_TOKEN`** con ese secreto (Plugins → Configure). No lo pegues en el chat, no lo subas a un repositorio y no lo pongas en la URL.

Todo token incluye `draft`. `publish`, `profile` y `appearance` son casillas opcionales. Puedes revocar el token cuando quieras desde el mismo panel. El CLI y el MCP comparten la misma revocación.

El servidor MCP es Streamable HTTP, JSON-RPC 2.0. Autenticación: `Authorization: Bearer <token>`. Un token ausente, inválido o revocado recibe 401.

### Herramientas MCP

| Tool | Scope | Qué hace |
| --- | --- | --- |
| `list_posts` | `draft` | Lista posts (`status`: `all` \| `draft` \| `published`, `limit`). |
| `get_post` | `draft` | Obtiene un post por id o slug (contenido, categoría, etiquetas, URL pública). |
| `create_draft` | `draft` | Crea un borrador. Nunca publica. |
| `update_draft` | `draft` | Edita título, contenido, categoría o etiquetas de un borrador. |
| `get_metrics` | `draft` | Visitas de 7 y 30 días y posts más leídos. |
| `get_appearance` | `draft` | Apariencia actual y opciones válidas. |
| `publish_post` | `publish` | Publica un borrador o crea y publica. |
| `update_appearance` | `appearance` | Cambia layout, tema, tokens, manifiesto, interruptores o bloques del home. |
| `update_profile` | `profile` | Cambia nombre, bio, tagline o enlaces. |

Si falta un scope o el plan no permite la acción, la herramienta lo dice. El agente debe nombrarlo y parar, sin rodearlo.

### Ejemplos de prompts

- "Lista mis posts y dime cuáles siguen en borrador."
- "Escribe un borrador sobre cómo preparo mi café y déjalo en mi blog."
- "Muéstrame el post `mi-slug` con su contenido y la URL pública."
- "¿Cuántas visitas tuve en los últimos 7 y 30 días? ¿Cuáles son los posts más leídos?"
- "Enséñame la apariencia actual del blog y las opciones válidas."
- "Cambia el layout a magazine y el tema a oscuro." *(requiere el scope `appearance`)*
- "Actualiza mi bio con este texto." *(requiere el scope `profile`)*
- "Publica el post `mi-slug`." *(solo si lo pides de forma explícita y el token tiene `publish`)*
- "Sube `portada.png` como portada del borrador `mi-slug`." *(usa el CLI; el MCP no sube archivos locales)*

### Qué puede y qué no puede hacer el agente

**Puede (MCP, sin instalar nada):** listar y leer posts, crear y editar borradores, ver métricas, leer la apariencia y, con el scope correspondiente, publicar, cambiar la apariencia o editar el perfil.

**Solo si tú lo permites:**

- **Publicar:** scope `publish`, y solo cuando lo pides de forma explícita.
- **Editar el perfil:** scope `profile`.
- **Cambiar la apariencia:** scope `appearance`.

**No hace:** publicar por su cuenta, mostrar o guardar tu token, ni saltarse un scope o un límite del plan.

### CLI opcional (`itsjustmy`)

Si trabajas en la terminal, o necesitas subir una imagen o una portada desde un archivo en disco, usa el CLI. El MCP no lee archivos locales.

En la máquina donde corre el agente:

1. Hace falta Ruby 3.2 o más nuevo (`ruby -v`). Si falta: `brew install ruby` (macOS) o `sudo apt install ruby-full` (Debian/Ubuntu).
2. Instala el CLI:

   ```bash
   curl -fsSL https://itsjustmy.blog/install.sh | bash
   ```

3. Conecta tu blog: `itsjustmy login`. Se abre el navegador, eliges el blog y pulsas Conectar. El token se guarda en `~/.config/itsjustmy/credentials.json`. También puedes exportar `ITSJUSTMY_TOKEN` fuera de cualquier repositorio.

Para actualizar el CLI, vuelve a ejecutar el instalador. `itsjustmy logout` borra el token de tu máquina, pero no lo revoca.

### Enlaces

- Servidor MCP: https://itsjustmy.blog/mcp
- Guía del CLI: https://itsjustmy.blog/cli
- itsjustmy.blog: https://itsjustmy.blog
- Marketplace: https://cursor.com/marketplace/publish
- Grok Bot: https://x.ai/bot

---

## English

### What it is

A plugin for agents (Grok Bot and Cursor) that connects your [itsjustmy.blog](https://itsjustmy.blog) to the **official MCP server** (`https://itsjustmy.blog/mcp`). Nothing to install: the agent lists and reads posts, creates and edits drafts, checks metrics, reads or updates appearance and profile, and publishes only when you ask.

It ships two skills: `itsjustmy-mcp` (the primary path) and `itsjustmy-cli` (an optional companion for the terminal and for uploading images or covers from local files).

Write and publish actions respect the active plan and the token scopes.

### How to install the plugin

- **From the marketplace:** search for "itsjustmy.blog" in the Grok Bot or Cursor marketplace and install it. *(Available once the plugin is approved.)* Submit at [https://cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).
- **Locally, to try it:** copy this folder to `~/.cursor/plugins/local/itsjustmy/`.

#### Agent token

1. Open the [itsjustmy.blog](https://itsjustmy.blog) dashboard → **Settings → Writers → Agent tokens**, or run `itsjustmy login`.
2. Create a token. The secret starts with `itsjustmy_` and is shown once.
3. When you install the plugin, set the **`ITSJUSTMY_TOKEN`** variable to that secret (Plugins → Configure). Do not paste it into chat, commit it to a repository, or put it in the URL.

Every token includes `draft`. `publish`, `profile`, and `appearance` are optional checkboxes. You can revoke the token any time from the same dashboard. The CLI and MCP share the same revocation.

The MCP server is Streamable HTTP, JSON-RPC 2.0. Auth: `Authorization: Bearer <token>`. A missing, invalid, or revoked token gets 401.

### MCP tools

| Tool | Scope | What it does |
| --- | --- | --- |
| `list_posts` | `draft` | Lists posts (`status`: `all` \| `draft` \| `published`, `limit`). |
| `get_post` | `draft` | Gets a post by id or slug (content, category, tags, public URL). |
| `create_draft` | `draft` | Creates a draft. Never publishes. |
| `update_draft` | `draft` | Edits a draft's title, content, category, or tags. |
| `get_metrics` | `draft` | Views for 7 and 30 days, and the most-read posts. |
| `get_appearance` | `draft` | Current appearance and valid options. |
| `publish_post` | `publish` | Publishes a draft, or creates and publishes. |
| `update_appearance` | `appearance` | Changes layout, theme, tokens, manifesto, toggles, or home blocks. |
| `update_profile` | `profile` | Changes name, bio, tagline, or links. |

If a scope is missing or the plan does not allow the action, the tool says so. The agent should name the missing piece and stop, without working around it.

### Example prompts

- "List my posts and tell me which ones are still drafts."
- "Write a draft about how I make my coffee and leave it on my blog."
- "Show me the post `my-slug` with its content and public URL."
- "How many views did I get in the last 7 and 30 days? Which posts were read the most?"
- "Show me the blog's current appearance and the valid options."
- "Switch the layout to magazine and the theme to dark." *(needs the `appearance` scope)*
- "Update my bio with this text." *(needs the `profile` scope)*
- "Publish the post `my-slug`." *(only if you ask explicitly and the token has `publish`)*
- "Upload `cover.png` as the cover of draft `my-slug`." *(uses the CLI; MCP does not upload local files)*

### What the agent can and cannot do

**Can (MCP, nothing to install):** list and read posts, create and edit drafts, read metrics, read appearance, and, with the matching scope, publish, change appearance, or edit the profile.

**Only if you allow it:**

- **Publish:** `publish` scope, and only when you ask explicitly.
- **Edit your profile:** `profile` scope.
- **Change appearance:** `appearance` scope.

**Does not:** publish on its own, print or store your token, or work around a missing scope or plan limit.

### Optional CLI (`itsjustmy`)

If you work in the terminal, or you need to upload an image or cover from a file on disk, use the CLI. MCP does not read local files.

On the machine where the agent runs:

1. You need Ruby 3.2 or newer (`ruby -v`). If it is missing: `brew install ruby` (macOS) or `sudo apt install ruby-full` (Debian/Ubuntu).
2. Install the CLI:

   ```bash
   curl -fsSL https://itsjustmy.blog/install.sh | bash
   ```

3. Connect your blog: `itsjustmy login`. The browser opens, you pick the blog and press Connect. The token is stored at `~/.config/itsjustmy/credentials.json`. You can also export `ITSJUSTMY_TOKEN` outside any repository.

To update the CLI, run the installer again. `itsjustmy logout` deletes the token from your machine but does not revoke it.

### Links

- MCP server: https://itsjustmy.blog/mcp
- CLI guide: https://itsjustmy.blog/cli
- itsjustmy.blog: https://itsjustmy.blog
- Marketplace: https://cursor.com/marketplace/publish
- Grok Bot: https://x.ai/bot

## License

MIT
