# Ensaio da trava de merge

Repositório de teste das regras de merge do GitHub. Não tem código de produto.

O fluxo `ensaio.yml` só espera alguns segundos e passa ou falha conforme os arquivos da pasta `ensaio/`:

| Arquivo | Efeito |
|---|---|
| `ensaio/falha` | O teste "dois" falha sempre |
| `ensaio/falha-uma-vez` | O teste "dois" falha só na primeira tentativa |
| `ensaio/decidir-falha` | O job que decide o que rodar falha |
| `ensaio/verde-no-rascunho` | No rascunho os jobs terminam verdes com o nome de sempre, sem testar nada |
