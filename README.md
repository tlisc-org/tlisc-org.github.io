# TLISC 2027 — GitHub Pages

Versão leve do site, com os Chairs em destaque logo após o cabeçalho.

Site público: <https://tlisc-org.github.io/>

Repositório: <https://github.com/tlisc-org/tlisc-org.github.io>

## Publicação

O GitHub Pages publica automaticamente a raiz da branch `main`.

Os campos marcados como “Por definir” podem ser atualizados diretamente no `index.html`.

## Atualizar o site

Para atualizar o site, envie as alterações para a branch `main`:

```sh
git add index.html assets/ README.md
git commit -m "Atualiza o site TLISC"
git push origin main
```

O arquivo `.nojekyll` permite publicar os arquivos estáticos diretamente, sem
processamento pelo Jekyll.
