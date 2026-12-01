# TLISC 2027 — GitHub Pages

Versão leve do site, com os Chairs em destaque logo após o cabeçalho.

## Publicar
1. Envie `index.html` e a pasta `assets/` para a raiz do repositório.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch** e a branch principal, pasta `/ (root)`.

Os campos marcados como “Por definir” podem ser atualizados diretamente no `index.html`.

## Atualizar o site

Depois de configurar o GitHub Pages para publicar a branch `main`, alterações
enviadas para essa branch são publicadas automaticamente:

```sh
git add index.html assets/ README.md
git commit -m "Atualiza o site TLISC"
git push origin main
```

O arquivo `.nojekyll` permite publicar os arquivos estáticos diretamente, sem
processamento pelo Jekyll.
