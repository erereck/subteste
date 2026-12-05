# Publicar "SUB TESTE()"

Esta pasta é um **site estático completo** gerado pelo VNbobo (player + `game/`). Ela
funciona em qualquer hospedagem de arquivos estáticos, na raiz ou numa subpasta (todos os caminhos
são relativos). PWA, tela cheia e "Adicionar à tela inicial" exigem **HTTPS** (todas as opções
abaixo dão HTTPS de graça).

## Sem programar (pelo editor do VNbobo)

Não precisa de terminal nem de Git:

1. No editor, **Jogo › Publicar ▾ › GitHub Pages, Cloudflare ou Vercel**. Na 1ª vez o VNbobo pede a conta
   (Contas de publicação) e mostra um resumo; o envio só acontece quando você clica em **Publicar agora**.
2. O VNbobo lembra o endereço do site: a prévia do link no WhatsApp/Discord já sai **com imagem**, e
   publicar de novo envia só o que mudou.
3. Sem conta em nenhuma dessas: arraste ESTA PASTA (descompactada) para o Netlify ("Deploy manually") ou para o
   Cloudflare Pages ("Upload assets"). Para o itch.io, use **Jogo › Publicar ▾ › Pacote para o itch.io**.
4. Abra o link no celular e jogue um pouco antes de mandar para os outros.

O arquivo `LICENSES.txt` (licenças do player do VNbobo e dos componentes dele) vai junto com o site — deixe-o lá.

O resto deste arquivo é para quem publica pelo **terminal** (Git, npm).

## Pelo terminal: conferir antes

Antes de publicar, confira localmente: `npm run vnbobo -- preview subteste` (prévia) ou sirva
esta pasta com qualquer servidor estático (ex. `py -m http.server -d <esta pasta> --bind 127.0.0.1`)
e abra no Edge/Chrome. O `--bind 127.0.0.1` deixa o site só NESTE computador: sem ele, o Python abre
a pasta para a rede local inteira (e o Firewall do Windows pergunta).

## Prévia de link (WhatsApp, Discord, Facebook)

Esses apps só mostram a imagem da prévia com o endereço COMPLETO (`og:image` absoluto, `og:url`).
Gere o site com o endereço final, terminado em `/`:

- em qualquer terminal: `npm run vnbobo -- build subteste --site-url https://<usuário>.github.io/<repositório>/`
- ou pela variável `VNBOBO_SITE_URL` — PowerShell: `$env:VNBOBO_SITE_URL = "https://<usuário>.github.io/<repositório>/"; npm run vnbobo -- build subteste`
- bash: `VNBOBO_SITE_URL=https://<usuário>.github.io/<repositório>/ npm run vnbobo -- build subteste`
- ou LEMBRADO no `publish.json` da pasta do projeto (o Publicar do editor grava; o build usa o `siteUrl` do alvo
  `default`): `{ "version": 1, "default": "gh", "targets": [{ "id": "gh", …, "siteUrl": "https://<usuário>.github.io/<repositório>/" }] }`

Vercel: `https://<projeto>.vercel.app/`; Cloudflare Pages: `https://<projeto>.pages.dev/`; domínio
próprio: `https://<domínio>/` (com um arquivo `CNAME` nesta pasta o build já usa o domínio dele).
Jogo numa subpasta do repositório: inclua a subpasta (`…/<repositório>/<jogo>/`). Este build usou `https://erereck.github.io/subteste/` como endereço final (prévia de link com imagem).

## Buscadores (Google)

Este build está **escondido dos buscadores** (padrão): `<meta name="robots" content="noindex,nofollow">` no `index.html` e `X-Robots-Tag` no `_headers`/`vercel.json` (no GitHub Pages só a meta vale). Quem tem o link joga igual. Para mostrar no Google: `"hideFromSearch": false` no `publish.json` do projeto (ou desligue "Esconder dos buscadores" no Publicar do editor).

## GitHub Pages pelo Git (o padrão)

1. Envie o **conteúdo** desta pasta para um repositório (branch `main`): o fluxo
   `.github/workflows/deploy.yml` (já incluído) fica na raiz do repositório, como o GitHub exige.
2. Settings → Pages → Source: **GitHub Actions**. Cada push publica de novo. Se o 1º push foi
   ANTES deste passo, o fluxo "Publicar no GitHub Pages" falhou: em Actions, abra-o › **Run workflow**.
3. Endereço: `https://<usuário>.github.io/<repositório>/`. Domínio próprio: arquivo `CNAME`
   nesta pasta (o build não o apaga).

**Vários jogos num repositório:** o GitHub só roda fluxos de `.github/workflows/` na RAIZ do
repositório — o `.github/` dentro da pasta de cada jogo é ignorado. Copie o `deploy.yml` para a
raiz e escolha `SITE_DIR` nele: `.` com uma pasta por jogo (`subteste/`, `salve/`…) publica
todos, cada um em `https://<usuário>.github.io/<repositório>/<jogo>/`; `SITE_DIR: <jogo>`
publica só aquele jogo, em `https://<usuário>.github.io/<repositório>/`.

Limites do GitHub Pages: site até 1 GB; arquivo até 100 MB. Pages em repositório **privado** exige
plano pago — para repositório privado grátis, use Vercel ou Cloudflare Pages e DESLIGUE o fluxo do
Pages, que falharia a cada push: Actions › "Publicar no GitHub Pages" › … › **Disable workflow**.

## Vercel (site estático genérico, repositório privado ok)

- Pela linha de comando: `npx vercel deploy <esta pasta> --prod` (primeira vez: escolha "Other"
  como framework; **sem** comando de build; diretório de saída = a própria pasta).
- Pelo site: importe o repositório, Framework Preset **Other**, Build Command vazio, Output
  Directory = pasta do site (`.` se o repositório for só esta pasta).
- `vercel.json` (incluído) só define cabeçalhos: cache (arquivos com hash no nome são imutáveis) e,
  escondido dos buscadores, o `X-Robots-Tag`.

## Cloudflare Pages / Netlify

- Cloudflare Pages: "Upload assets" (arraste esta pasta) ou conecte o repositório sem comando de
  build, com o diretório de saída = esta pasta. Netlify: "Deploy manually" (arraste a pasta).
- `_headers` (incluído) define o mesmo cache (e o `X-Robots-Tag`).

## Atualizar

Rode `vnbobo build` de novo na MESMA pasta: o site novo é montado à parte e só substitui o velho
no fim (um build que falha não estraga o publicado); `.git`, `CNAME`, `.vercel` e o kit de
publicação ficam.

**Republicar sem misturar versões.** Imagens, áudio, vídeo, a capa, o código do player e os pedaços
das seções (`game/chapters/<capítulo>/<seção>.<n>.<hash>.json`) têm o conteúdo no nome: versões
diferentes nunca se confundem. Só `index.html`, `game/project.json`, `game/build.json` e
`game/retained.json` têm nome FIXO. Quem estiver com o jogo ABERTO durante a troca continua com o
`build.json` velho na memória e pede os pedaços VELHOS pelo nome: o build mantém nesta pasta os
pedaços da última versão PUBLICADA pelo VNbobo (lista em `game/retained.json`), então eles continuam
no ar; sem esse registro (outro PC, 1ª publicação), o player relê a versão nova e segue no mesmo slide.
O GitHub Pages ainda deixa o navegador guardar cada arquivo por até 10 minutos (esse cabeçalho não pode
ser mudado). Se alguém estranhar algo logo depois de republicar, peça para **recarregar a página** (o
save continua valendo: os slides têm ID estável e o que foi apagado é redirecionado ao carregar).
