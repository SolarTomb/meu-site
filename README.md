# Solar Tomb — site da banda

Site estático da **Solar Tomb** (doom metal), feito com HTML, CSS e JavaScript puro.

Publicado em: https://solartomb.pages.dev  
Repositório: https://github.com/SolarTomb/meu-site  
Deploy automático: cada push na branch `main` atualiza o Pages.

## Estrutura

```
.
├── index.html   # textos da banda: sobre, integrantes e contato
├── styles.css   # tema escuro, contraste forte, tipografia Impact
├── script.js    # ano no rodapé e menu mobile
├── favicon.svg  # ícone "ST"
└── .gitignore
```

## Editar o site

1. Abra `index.html` e substitua:
   - o texto de **Sobre** pela história da banda;
   - os nomes dos **Integrantes** e seus instrumentos;
   - o e-mail e os links de **Instagram / YouTube / Bandcamp** (os links estão como `#`).
2. Salve o arquivo.
3. Envie:

```bash
cd ~/Projects/meu-site
git add . && git commit -m "Atualiza site da banda" && git push
```

O Cloudflare Pages publica a nova versão automaticamente.

## Ver localmente

```bash
cd ~/Projects/meu-site
python3 -m http.server 8000
```

Abra http://localhost:8000. Pare com `Ctrl + C`.

## Ajustar o visual

As cores e a tipografia ficam no bloco `:root` de `styles.css`:

- `--bg` — fundo preto
- `--text` — texto principal
- `--accent` — vermelho usado nos destaques
- `h1, h2` — fonte Impact/Arial Black (sem dependência externa)
