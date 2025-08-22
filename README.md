# MoveBuss Caixas

Site para registro de caixas pagos (Firebase Auth + Firestore). Login por **matrícula** (internamente usa `matricula@movebuss.local`).

## Publicação
- Suba todos os arquivos em um repositório novo no GitHub.
- Ative GitHub Pages (Deploy from branch, root).
- Em `firebase-config.js` já está configurado com seu projeto.

## Regras Firestore
Publique `firestore.rules` no Console → Firestore → Rules → **Publish**.

## Páginas
- `login.html` / `register.html`
- `home.html` (abrir/fechar caixa, navegação)
- `abastecimento.html` (somente com caixa aberto hoje)
- `relatorios.html` (totais, aprovar sangria, exportar CSV/PDF)
- `usuarios.html` (somente admin)
- `alterar-senha.html`

Admins: matrículas `4144`, `70029`, `6266` (definido em `utils.js`).
