# Como publicar o site do Craque (GitHub Pages, grátis)

Este pacote é a versão do Craque que vira app no celular. Ele tem ícone, abre em tela cheia, funciona sem internet e se atualiza sozinho sempre que você publica uma versão nova.

## Primeira publicação (uns 10 minutos)

1. **Crie uma conta grátis** em https://github.com (se ainda não tiver).
2. **Crie um repositório:** toque em **New repository**.
   - Nome: `craque` (ou o que preferir; ele aparece no endereço do site).
   - Deixe como **Public**.
   - Toque em **Create repository**.
3. **Envie os arquivos:** na página do repositório, toque em **uploading an existing file**.
   - Descompacte o `craque-site.zip` no computador.
   - Arraste **o conteúdo** da pasta (index.html, sw.js, manifest.webmanifest, og-image.png, .nojekyll e a pasta icons), não a pasta em si.
   - Toque em **Commit changes**.
4. **Ligue o site:** vá em **Settings › Pages**.
   - Em *Source*, escolha **Deploy from a branch**.
   - Em *Branch*, escolha **main** e **/ (root)** e toque em **Save**.
5. Em 1 ou 2 minutos, o site fica no ar em:
   `https://SEU-USUARIO.github.io/craque/`

Esse é o link para mandar aos amigos.

## Como as pessoas instalam

- **Android (Chrome):** o próprio site mostra o botão **Instalar app**. Também dá para usar o menu ⋮ › *Instalar app*.
- **iPhone (Safari):** botão **Compartilhar** › **Adicionar à Tela de Início**. O site mostra esse passo a passo.

## Como atualizar depois

**Opção A: o Claude publica por você (recomendado).** Conecte o GitHub ao Claude (em claude.ai, nas configurações de conectores). Depois é só pedir a atualização na conversa e o Claude envia os arquivos novos direto para o repositório.

**Opção B: manual.** Peça ao Claude o pacote novo, entre no repositório, toque em **Add file › Upload files**, arraste os arquivos novos por cima dos antigos e toque em **Commit changes**.

Nos dois casos, quem já instalou recebe a versão nova automaticamente da próxima vez que abrir o app com internet. Ninguém precisa reinstalar.

## Bom saber

- O **ranking online** e o **salvar na nuvem** funcionam só na versão do jogo dentro do Claude. No app, as carreiras ficam salvas no aparelho, e o **código de salvamento** leva o progresso para outro celular.
- Para a prévia do link no WhatsApp mostrar a imagem do jogo, peça ao Claude para gerar o pacote com o endereço final do site. A imagem de prévia precisa do endereço completo.
