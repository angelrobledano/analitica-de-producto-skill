# Skill de Analítica de Producto

**Español** · [English](./README.en.md)

Una skill para agentes de IA que audita tu analítica de producto: tracking plans, eventos, funnels, retención, North Star, dashboards, experimentos y definiciones de métricas. Cada hallazgo sale priorizado por impacto y con un arreglo concreto.

Sigue el estándar abierto [Agent Skills](https://agentskills.io) (`SKILL.md`), así que funciona en Claude, Claude Code, Codex, Antigravity, Cursor, Gemini CLI, GitHub Copilot y cualquier herramienta compatible.

Hay también una versión en inglés de la skill en `skills/product-analytics/` (ver [README en inglés](./README.en.md)).

Creada por [Ángel Robledano](https://angelrobledano.com). Te cuento cómo nació y cómo usarla en [este artículo](https://angelrobledano.com).

## Comandos

| Comando | Qué hace |
|---|---|
| `/tracking` | Audita tu instrumentación: naming, duplicados, propiedades, identidad, eventos huérfanos |
| `/plan` | Diseña un tracking plan desde cero a partir de las preguntas de negocio |
| `/funnel` | Diagnostica dónde y por qué cae la conversión |
| `/retencion` | Analiza curvas de retención, cohortes y momento aha |
| `/northstar` | Define o revisa tu North Star y su árbol de inputs |
| `/dashboard` | Revisa si un dashboard sirve para decidir algo |
| `/experimento` | Valida un A/B test y recomienda lanzar, descartar o seguir |
| `/metrica` | Revisa la definición de una métrica (y su SQL si lo hay) |

También entiende lenguaje natural: "¿por qué cae la conversión entre el paso 2 y el 3?" o "¿puedo parar ya este test?".

Fuera de Claude, los comandos no se registran como comandos nativos. No pasa nada: escríbelos en el chat con la skill activa y el agente los entiende, porque están definidos en las instrucciones.

## Instalación

En todos los casos lo que se instala es la carpeta `skills/analitica-de-producto/` (con el `SKILL.md` dentro). Descárgala clonando el repo:

```bash
git clone https://github.com/angelrobledano/analitica-de-producto-skill.git
cd analitica-de-producto-skill
```

### Claude (app web y escritorio)

1. Descarga [`analitica-de-producto.skill`](./analitica-de-producto.skill).
2. En Claude, abre Ajustes y busca el apartado de skills.
3. Sube el archivo y actívala.

### Claude Code

```bash
# Para todos tus proyectos
cp -r skills/analitica-de-producto ~/.claude/skills/
# Solo para un proyecto
cp -r skills/analitica-de-producto .claude/skills/
```

### OpenAI Codex (CLI, IDE y app)

```bash
# Para todos tus proyectos
cp -r skills/analitica-de-producto ~/.agents/skills/
# Solo para un proyecto
cp -r skills/analitica-de-producto .agents/skills/
```

Invócala con `$analitica-de-producto` o con `/skills`, o deja que Codex la elija sola.

### Google Antigravity

```bash
# Para todos tus proyectos
cp -r skills/analitica-de-producto ~/.gemini/antigravity/skills/
# Solo para un proyecto
cp -r skills/analitica-de-producto .agents/skills/
```

Invócala con `/analitica-de-producto`.

### Gemini CLI

```bash
cp -r skills/analitica-de-producto ~/.gemini/skills/
# o en el proyecto: .gemini/skills/
```

### Cursor

```bash
cp -r skills/analitica-de-producto ~/.cursor/skills/
# o en el proyecto: .cursor/skills/
```

Cursor también lee `~/.claude/skills/`, así que si ya la tienes en Claude Code no hace falta copiarla otra vez.

### GitHub Copilot (CLI, coding agent y VS Code en modo agente)

```bash
cp -r skills/analitica-de-producto ~/.copilot/skills/
# o en el proyecto: .github/skills/
```

### Con el instalador `skills` (cualquier herramienta)

Si usas el CLI abierto de skills, puedes instalarla para tu herramienta con:

```bash
npx skills add angelrobledano/analitica-de-producto-skill
```

> Las rutas cambian de vez en cuando. Si tu herramienta no la detecta, revisa su documentación de skills y reinicia el agente.

## Qué necesita para trabajar

No mira tu producto desde fuera. Pásale lo que tengas: una exportación de eventos (CSV), capturas de dashboards, tu tracking plan, una query SQL o los resultados de un experimento. Si le falta algo, te lo pide.

Antes de compartir datos de tu empresa, comprueba qué puedes enviar y anonimiza los IDs de usuario y de cuenta si tienes dudas.

## Contribuir

¿Echas en falta una auditoría o un check? Abre un issue o un pull request. La iré mejorando con lo que me contéis.

## Licencia

[MIT](./LICENSE)
