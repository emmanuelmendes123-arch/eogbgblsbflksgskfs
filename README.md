# História com dados — Emendas parlamentares nos municípios do Piauí (2022–2025)

Trabalho final de Tópicos Especiais I — IFPI, Campus São Raimundo Nonato.

Site estático (HTML + CSS + SVG inline, sem servidor nem banco de dados) sobre a distribuição de R$ 3.002.801.781,53 em emendas entre 224 municípios.

## Estrutura

```
index.html        página do site
metodologia.md    método, fórmulas, limites e declaração de IA
analise_reproducao.ipynb  reprodução de conferência (NÃO é o notebook original)
dados/            CSVs dos quadros 2, 3 e 4 e de todos os municípios
.nojekyll         impede processamento pelo Jekyll
```

## Pendências antes de entregar

- [ ] Adicionar o notebook original **`analise.ipynb`** na raiz (não foi enviado).
- [ ] Preencher autoria, professor, fontes e data de acesso (campos amarelos no rodapé do `index.html` e `[PREENCHER]` na `metodologia.md`).
- [ ] Decidir se os CSVs brutos entram no repositório. A base de emendas traz nomes de favorecidos, inclusive pessoas físicas; por isso ela **não** foi incluída.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `historia-com-dados`).
2. Envie **o conteúdo** da pasta (o `index.html` deve ficar na raiz do repositório): `git init`, `git add .`, `git commit -m "Site"`, `git branch -M main`, `git remote add origin <URL>`, `git push -u origin main` — ou use *Add file → Upload files*.
3. Em **Settings → Pages**, em *Build and deployment*, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`, e salve.
4. Aguarde alguns minutos; o endereço será `https://SEU-USUARIO.github.io/historia-com-dados/`.

Observação: no site publicado, o link `metodologia.md` abre o arquivo em texto; o GitHub o exibe formatado na página do repositório.

## Testar localmente

Abra `index.html` no navegador, ou rode `python -m http.server` na pasta.
