# Site institucional da Connext Intelligence

Página única, estática, publicada em https://connextintelligence.com por Cloudflare Workers (static assets).

| Caminho | Conteúdo |
|---|---|
| `public/index.html` | O site inteiro: HTML, CSS e animações SVG em um arquivo |
| `public/404.html` | Página de endereço não encontrado |
| `wrangler.jsonc` | Configuração do Worker e do domínio |

## Publicação

Com o repositório conectado ao Worker `site-connext-intelligence` (Workers Builds), cada push na branch `main` publica sozinho.
Manualmente: `npx wrangler deploy`.

A plataforma fica em outro repositório e outro Worker: https://plataforma.connextintelligence.com
