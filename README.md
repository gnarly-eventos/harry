# Festa do Harry Styles · Ingressos

Página de ingressos (link na bio do @festadoharry): https://harry.gnarlyeventos.com.br/

- `eventos.json`: gerado sozinho pelo robô (de hora em hora) a partir do Sympla (nomes com "Harry"). Não editar.
- `ajustes.json`: editar à mão para marcar `"selo": "esgotado"` ou `"ultimos"`, trocar o `"titulo"` ou `"ocultar": true` um evento (pelo id, ex.: `s37c10b`).
- Para atualizar na hora: aba Actions → "Publicar página" → Run workflow.
- O token do Sympla fica em Settings → Secrets → `SYMPLA_TOKEN_1`. Nunca colocar token nos arquivos.
- No `index.html`: links das redes em `LINKS` (link vazio = botão não aparece) e fotos em `FOTOS` (`fotos/01.webp` + `fotos/01-t.webp`).
