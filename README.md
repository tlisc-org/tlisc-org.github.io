# TLISC 2027 — GitHub Pages

Site trilíngue (espanhol, português e inglês) do TLISC 2027.

Site público: <https://tlisc-org.github.io/>

Repositório: <https://github.com/tlisc-org/tlisc-org.github.io>

## Arquivos

- `index.html` — site completo
- `assets/` — fotos dos Chairs

## Seletor de idioma

A barra de navegação e todas as seções exibem apenas o idioma selecionado
(ES, PT ou EN). O idioma escolhido fica salvo no navegador e também pode ser
definido pela URL com `?lang=es`, `?lang=pt` ou `?lang=en`.

Os links para as edições anteriores (TLISC 2024, 2025 e 2026) aparecem nos
três idiomas.

## Publicação

O GitHub Pages publica automaticamente a raiz da branch `main`.

Para atualizar o site, envie as alterações para a branch `main`:

```sh
git add index.html assets/ README.md
git commit -m "Atualiza o site TLISC"
git push origin main
```

O arquivo `.nojekyll` permite publicar os arquivos estáticos diretamente, sem
processamento pelo Jekyll.
