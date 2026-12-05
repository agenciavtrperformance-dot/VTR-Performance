# Brincar Sozinho — landing page

Página de vendas do **Brincar Sozinho** (planos de R$ 19,90 e R$ 29,90, checkout na Cakto).

- **Projeto no Cloudflare Pages:** `brincar-sozinho` (upload direto, igual ao `kit-vtr-site`)
- **Domínio:** `brincar.vtrperformance.com.br` (CNAME `brincar` no Registro.br apontando para o endereço `.pages.dev` do projeto)

> **Atenção ao criar projetos novos na Cloudflare:** crie como **Pages** (aba Pages → Upload assets), não como **Worker**. O destino do CNAME precisa terminar em `.pages.dev`. Um Worker (`...workers.dev`) não funciona com o DNS no Registro.br.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página inteira (HTML e CSS num arquivo só) |
| `img/` | Mockup do topo, imagens de cada material e dos bônus (feitas com as páginas reais do PDF) e a imagem de compartilhamento |
| `_headers` | Cabeçalhos de segurança usados pela Cloudflare |

### Estrutura da página

Título, subtítulo, mockup, botão → O que você vai receber (4 materiais) → Bônus (2) → Card com os 2 planos e garantia → Perguntas frequentes → Chamada final. No celular, uma barra fixa com "a partir de R$ 19,90" aparece depois do botão do topo.

**Depoimentos:** a seção está pronta e comentada no `index.html`. Coloque só depoimentos reais, com autorização de quem escreveu.

## Publicar ou atualizar

Compacte `index.html`, `_headers` e a pasta `img/` num `.zip`, com tudo na raiz do arquivo. Na Cloudflare, abra o projeto `brincar-sozinho` → **Deployments** → **Create new deployment** e envie o zip.

## Meta Pixel (`1512055977691996`)

| Evento | Quando dispara |
|---|---|
| `PageView` | Ao abrir a página (código padrão da Meta no `<head>`) |
| `ViewContent` | Ao rolar até a metade da página |
| `InitiateCheckout` | No clique em "Quero o Brincar Sozinho" (valor R$ 19,90) ou "Quero as Férias Completas" (valor R$ 29,90) |

A compra (`Purchase`) é registrada pela Cakto: configure o mesmo pixel nos dois produtos de lá.

## Repasse de UTM para o checkout

Os parâmetros da URL da página (`utm_source`, `utm_medium`, `utm_campaign`, `fbclid` etc.) vão junto para os dois links da Cakto. Exemplo: quem chega em `brincar.vtrperformance.com.br/?utm_source=instagram&utm_medium=reels` cai em `pay.cakto.com.br/ybpum9b_1379817?utm_source=instagram&utm_medium=reels`. Assim a Cakto mostra de onde veio cada venda.
