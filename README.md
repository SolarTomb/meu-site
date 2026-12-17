# Meu site estático

Site simples em HTML, CSS e JavaScript puro, pronto para publicar no GitHub e hospedar gratuitamente no Cloudflare Pages.

## Estrutura

```
.
├── index.html   # conteúdo da página (edite aqui)
├── styles.css   # cores, espaçamentos e responsividade
├── script.js    # ano no rodapé e menu mobile
├── favicon.svg  # ícone da aba
└── README.md
```

## Ver localmente

Na pasta do projeto:

```bash
python3 -m http.server 8000
```

Abra http://localhost:8000 no navegador. Pare com `Ctrl + C`.

## Publicar no GitHub

1. Autentique a CLI do GitHub (uma vez só):

   ```bash
   gh auth login
   ```

   Escolha **GitHub.com → HTTPS → Login with a web browser** e siga as instruções.

2. Ajuste seu nome/e-mail de autor do commit (uma vez só):

   ```bash
   git config user.name "Seu Nome"
   git config user.email "seuemail@example.com"
   git commit --amend --reset-author --no-edit
   ```

3. Crie o repositório e envie o código:

   ```bash
   gh repo create meu-site --public --source=. --remote=origin --push
   ```

   Se o nome `meu-site` já estiver em uso na sua conta, escolha outro (por exemplo `meu-site-2026`).

## Publicar no Cloudflare Pages (gratuito)

1. Entre em https://dash.cloudflare.com → **Workers & Pages**.
2. Clique em **Create** → aba **Pages** → **Import an existing Git repository**.
3. Autorize o GitHub e selecione o repositório `meu-site` → **Begin setup**.
4. Configure:
   - **Production branch:** `main`
   - **Framework preset:** deixe em branco / *None*
   - **Build command:** deixe em branco (ou use `exit 0`)
   - **Build output directory:** `/` (a raiz, onde está o `index.html`)
5. Clique em **Save and Deploy**.

Você receberá uma URL tipo `https://meu-site.pages.dev`. A partir daí, todo `git push` na branch `main` atualiza o site automaticamente; pushes em outras branches geram previews.

## Atualizar o site

Edite os arquivos e envie:

```bash
git add .
git commit -m "Atualiza conteúdo do site"
git push
```

## Personalizar

- Troque **Seu Nome**, os textos e o e-mail em `index.html`.
- Mude as cores no bloco `:root` no início de `styles.css`.
- Para um domínio próprio: aba **Custom domains** no projeto do Cloudflare Pages.
