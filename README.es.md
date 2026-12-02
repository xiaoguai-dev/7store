<p align="center">
  <img src="assets/hero.jpg" alt="7store: un dependiente Shiba Inu con delantal azul detrás del mostrador" width="720">
</p>

<h1 align="center">7store</h1>

<p align="center">¿Claude Code, ChatGPT Codex, Gemini? Imagina una tienda de conveniencia.</p>

<p align="center"><a href="README.md">English</a> · <b>Español</b> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.zh-Hans.md">简体中文</a></p>

> ¿Perdido entre context, tokens, skills, MCP y hooks? Imagina una tienda de conveniencia: tú eres el dueño y el dependiente hace el trabajo.

7store es un manual que guardas en el cajón (un skill). Le enseña una sola cosa a la IA: cuando encuentres algo que no entiendes, explicártelo con esta tienda. Cada respuesta empieza por la respuesta directa, usa algo de la tienda para explicar el porqué y al final te devuelve el nombre real, para que lo reconozcas la próxima vez que aparezca en pantalla.

## La tienda de un vistazo

| Lo que ves en la herramienta de IA | Lo que es en la tienda |
|---|---|
| Tú (el usuario) | El dueño |
| El modelo (Claude, GPT, Gemini) | El dependiente |
| Una conversación | Un dependiente que te atiende de principio a fin; una conversación nueva llama a otro dependiente, igual de capaz, pero que no sabe nada de lo que le dijiste al primero |
| Context | Todo lo que este dependiente tiene en la cabeza; cuanto más tiene, más horas extra cobra |
| Instrucciones permanentes (como `CLAUDE.md`) | El aviso en la pared, que cada dependiente lee antes de ponerse a trabajar |
| Skill | Un manual de procedimientos en el cajón, que solo se saca cuando hace falta |

La lista completa (plugins, marketplaces, subagentes, MCP…) está en [`skills/7store/references/glossary.md`](skills/7store/references/glossary.md) (en inglés).

## Instalación

Guía paso a paso para cada herramienta (en inglés): [INSTALL.md](INSTALL.md)

**Necesitas**: [Claude Code](https://docs.claude.com/en/docs/claude-code/setup) ya instalado.

1. En el **cuadro de chat** de Claude Code, pega una línea cada vez:

   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```

2. Cuando te pregunte el alcance, elige **Install for you** (todos tus proyectos).
3. Abre una conversación nueva y escribe "¿Cómo uso 7store?". Si responde en dos o tres líneas, ya está instalado.

Este plugin es solo texto; no ejecuta ningún programa en tu ordenador.

<details>
<summary>¿No usas Claude Code?</summary>

En las herramientas de IA que leen carpetas de skills (como ChatGPT Codex), copia la carpeta `skills/7store` completa en la carpeta de skills de esa herramienta. Cómo llama cada herramienta al aviso y a los manuales está en [`tool-names.md`](skills/7store/references/tool-names.md).

</details>

## Cómo usarlo

No hay comandos que aprender. Habla con normalidad:

- "Soy nuevo en esto. ¿Qué es un token?"
- "No lo entiendo. Dame una analogía."
- "Explícamelo al estilo 7store."
- "¿Cómo uso 7store?"

Si preguntas con términos técnicos o quieres detalles técnicos exactos, no forzará una analogía.

## Actualizar y desinstalar

- **Actualizar**: en el cuadro de chat, escribe `/plugin` y luego Marketplaces → 7store → Update marketplace.
- **Desinstalar**: en el cuadro de chat, escribe `/plugin` y quita 7store en Installed; o en la **terminal** de tu ordenador (no en el cuadro de chat):

  ```
  claude plugin uninstall 7store@7store
  ```

<details>
<summary>Preguntas frecuentes</summary>

- **No pasa nada al pegar**: asegúrate de pegar en el cuadro de chat de Claude Code, no en la terminal, y una línea cada vez.
- **Instalado, pero no usa analogías**: di "explícamelo al estilo 7store" o "soy nuevo en esto".

</details>

## Licencia

[MIT](LICENSE)
