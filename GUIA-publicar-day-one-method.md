# Como publicar o Day One Method como site e como app

Com estes ficheiros, o Day One Method passa a ser um site normal e uma app instalável (PWA) ao mesmo tempo, grátis, sem lojas de aplicações.

## O que tens

| Ficheiro | Para que serve |
|---|---|
| `index.html` | O site completo |
| `manifest.webmanifest` | Diz ao telemóvel e ao computador que isto pode ser instalado como app |
| `sw.js` | Guarda uma cópia no dispositivo para funcionar sem internet |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Ícones da app |
| `404.html` | Página mostrada se o endereço estiver errado |
| `_headers` | Ajuda no Netlify e no Cloudflare Pages (o GitHub Pages ignora-o) |

## Passo 1: conta e repositório no GitHub

1. Cria uma conta gratuita em github.com. Escolhe um nome de utilizador que não revele nada que não queiras mostrar.
2. Cria um repositório novo chamado `day-one-method` e marca-o como **Public**.

## Passo 2: enviar os ficheiros

1. Descompacta o ficheiro zip no computador.
2. No repositório, escolhe **Add file** e depois **Upload files**.
3. Arrasta **os ficheiros** (não a pasta) e confirma com **Commit changes**. O `index.html` e o `sw.js` têm de ficar na raiz do repositório.

## Passo 3: ligar o GitHub Pages

1. Vai a **Settings** e depois a **Pages**.
2. Em **Source**, escolhe **Deploy from a branch**, com a branch `main` e a pasta `/ (root)`. Grava.
3. Espera 1 a 3 minutos. O endereço será `https://O-TEU-UTILIZADOR.github.io/day-one-method/`.

Os nomes dos menus podem mudar com o tempo, mas a ideia é esta.

## Passo 4: instalar

- **iPhone e iPad:** abre o endereço no **Safari**, toca em partilhar e escolhe «Adicionar ao ecrã principal».
- **Android:** no Chrome, abre o menu dos três pontos e escolhe «Instalar app». Também aparece o botão «Instalar agora» na secção «Instalar a app» do site.
- **Computador:** no Chrome ou no Edge, clica no ícone de instalar na barra de endereço. No Safari do Mac, usa «Ficheiro» e «Adicionar ao Dock».

## Passo 5: fazer atualizações

1. No GitHub, abre o `index.html`, clica no lápis, altera o que quiseres e faz **Commit**. Ou então pede-me a alteração aqui e eu devolvo-te o ficheiro novo, que envias com **Add file** e **Upload files**.
2. Em 1 a 3 minutos fica online. Quem abrir o site ou a app passa a ver a versão nova, porque o `index.html` é pedido à internet primeiro e a cópia guardada só é usada sem ligação.
3. Se mudares o `sw.js`, o manifesto ou os ícones, muda também a linha `const VERSION = 'dom-v1'` no `sw.js` para `'dom-v2'` (e assim por diante).

## Endereço próprio (opcional)

- **Grátis:** o Netlify ou o Cloudflare Pages deixam-te arrastar a pasta e escolher um nome, por exemplo `dayonemethod.netlify.app`.
- **Domínio próprio:** tem um custo anual. Segue as instruções do GitHub em Settings, Pages, Custom domain.

## Partilhar

Manda o link por WhatsApp, põe-no num QR code (há geradores gratuitos) e, quando tiveres o Instagram, na bio. Se o endereço mudar, atualiza-o em todos os sítios.

## Lojas de aplicações (mais tarde, opcional)

A PWA pode ser empacotada para a Google Play e a Microsoft Store com ferramentas como o PWABuilder. A App Store da Apple é mais exigente. Cada loja tem regras e custos próprios, por isso confirma antes.

## Se algo correr mal

- **Não aparece o botão de instalar:** só aparece em Chrome e Edge e só em endereços com https. No iPhone a instalação é sempre manual e só pelo Safari.
- **Vejo a versão antiga:** recarrega a página. Se continuar, aumenta a `VERSION` no `sw.js`.
- **O ícone não mudou:** desinstala a app e instala de novo.
- **Erro 404:** os ficheiros ficaram dentro de uma pasta. Têm de estar na raiz do repositório.
- **Sem internet, a letra parece diferente:** é preciso abrir o site uma vez com internet para guardar os tipos de letra.

## Limitações a ter em conta

- Não testei em aparelhos reais, por isso faz a checklist abaixo.
- Os tipos de letra vêm do Google Fonts e não do próprio site. Mais tarde dá para os alojar no site, para ficar tudo independente.
- No iPhone, os dados do site (a checklist, por exemplo) podem ser apagados pelo sistema se não abrires o site durante muito tempo, sobretudo se não estiver instalado.
- O Firefox para computador não instala PWAs.
- O repositório é público: não ponhas lá dados pessoais.

## Checklist de testes

Em cada plataforma, confirma estes pontos:

1. A página abre e o menu de cima fica fixo e deixa-se deslizar.
2. A calculadora, a ferramenta do sono, a escada de passos, a janela de comer e os separadores de treino funcionam.
3. O cadeado fecha quando marcas os quatro hábitos, e a marca fica guardada se fechares e voltares a abrir.
4. O modo claro e o modo escuro estão legíveis.
5. A rotação do ecrã e o texto ampliado não partem nada.
6. Depois de instalar, a app abre em ecrã inteiro, com o ícone do cadeado.
7. Em modo avião, a app abre na mesma.

Plataformas: iPhone (Safari e instalada), Android (Chrome e instalada), computador (Chrome, Edge e Safari).
