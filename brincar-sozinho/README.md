# Brincar Sozinho — landing page

Página de vendas do **Brincar Sozinho** (planos de R$ 19,90 e R$ 29,90, checkout na Cakto).

- **Projeto no Cloudflare Pages:** `brincar-sozinho` (upload direto, igual ao `kit-vtr-site`)
- **Domínio:** `brincar.vtrperformance.com.br` (CNAME `brincar` no Registro.br apontando para o endereço `.pages.dev` do projeto)

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página inteira (HTML, CSS e o desenho do topo num arquivo só) |
| `_headers` | Cabeçalhos de segurança usados pela Cloudflare |

## Publicar ou atualizar

Compacte `index.html` e `_headers` num `.zip`, com os dois na raiz do arquivo. Na Cloudflare, abra o projeto `brincar-sozinho` → **Deployments** → **Create new deployment** e envie o zip.

## Pendente

- **Meta Pixel:** o `index.html` ainda tem só o comentário `<!-- META PIXEL: ... -->`. Cole o código do pixel no lugar dele antes de anunciar.
