# Site do Processo Vivo (www.processovivo.com.br)

Página de vendas estática. Versão: **v1.4.10** (30/11/2026), com menos animação e mais acabamento, o favicon refeito a partir do símbolo do logo, o vídeo dos papéis voando no fundo do herói (toca uma vez), o chat do Evo CRM e o Pixel da Meta atrás da faixa de cookies. A versão aparece nos comentários do topo do `index.html`.

O sistema (app.processovivo.com.br) fica em outro repositório: `webmedula/processovivo`.

## Como funciona a publicação

Cada alteração enviada para a branch `main` publica o site sozinha, pelo GitHub Actions (`.github/workflows/deploy.yml`), que copia os arquivos para o `public_html` do servidor do CyberPanel por SSH. A publicação não apaga nada do servidor.

Veja o passo a passo em `COMO-ATUALIZAR.md`.

## O que fica aqui

| Arquivo | Para que serve |
|---|---|
| `index.html` | a página (planos e preços vêm do app, em `GET /v1/planos`) |
| `favicon.svg`, `favicon-32.png` | ícone da aba |
| `apple-touch-icon.png` | ícone ao salvar na tela do celular |
| `og-image.png` | imagem do link compartilhado |
| `img/processovivo-logo.svg`, `img/processovivo-logo-escuro.svg`, `img/processovivo-simbolo.svg` | logos oficiais (opcionais para o site) |
| `robots.txt`, `sitemap.xml` | indexação no Google |
| `privacidade.html`, `termos.html` | Política de Privacidade e Termos de Uso (v1.8, desde 30/11/2026) |
| `LEIA-ME.md` | notas da versão (não vai para o servidor) |

Desde a v1.4.5, os Termos (`termos.html`) e a Privacidade (`privacidade.html`) moram aqui e são publicados junto com o site. O Pixel da Meta só pode ficar no ar com uma Política que o cite (v1.7 ou posterior).

## Ajustes rápidos no `index.html`

- Dias de teste: bloco CONFIG no fim do arquivo, `DIAS_TESTE`.
- CNPJ no rodapé: procure por `CNPJ:`.
- Preços e planos: no /admin do app (o site lê sozinho).
