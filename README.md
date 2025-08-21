
# Site estático – eproc (TRF2 + TRF4)

Este pacote contém arquivos Markdown com *front matter* (YAML) para publicação em **GitHub Pages** (ou Cloudflare Pages/Netlify/Vercel).

## Publicar no GitHub Pages (5 passos)
1. Crie um repositório público no GitHub (ex.: `eproc-kb-v4`).
2. Faça upload de **todo o conteúdo desta pasta** (inclusive `index.md`).
3. Em **Settings → Pages**:
   - **Source**: `Deploy from a branch`.
   - **Branch**: `main` e `/ (root)`.
4. Salve e aguarde 1–2 minutos.
5. Acesse `https://SEU-USUARIO.github.io/eproc-kb-v4/` (adicione essa URL no **Copilot Studio** em **Data → Add → Website**).

## Estrutura dos arquivos
- `index.md` → sumário por **órgão** e por **perfil de usuário**.
- `*.md` → um arquivo por recurso, com campos: `title`, `source_url`, `issuer`, `jurisdiction`, `content_type`, `profiles`, `published_on`, `status`, `norms`, `topics`, `hash`.

## Observações
- Este conjunto foi gerado automaticamente a partir do JSONL `kb_eproc_consolidada_v4_trf2_trf4.jsonl`.
- Atualizações: adicione/edite `.md` conforme novos manuais/vídeos forem publicados nos portais oficiais.
