# PDFs exportados

Os PDFs gerados pelo terminal são salvos aqui por padrão. O Git acompanha `resume-data.pdf` e `resume-data-en.pdf`, gerados a partir dos JSONs de mesmo nome em `public/resumes/`. Os demais PDFs ficam ignorados.

```bash
npm run resume:pdf -- resumes/meu-curriculo.json
```

Para escolher o destino e regenerar um PDF existente:

```bash
node scripts/export-resume-pdf.mjs --input "resumes/meu-curriculo.json" --output "output/resumes/meu curriculo final.pdf" --force
```

Também é possível informar entrada e saída como dois argumentos posicionais. Inclua o nome e a extensão `.pdf`; as pastas são criadas automaticamente. Consulte o [guia dos comandos](../../docs/cli.md) para caminhos absolutos, atalhos e uso no PowerShell.
