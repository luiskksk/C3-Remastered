# C3 Remastered

Nova experiência digital do C3 Bar & Lounge.

## O que foi remasterizado
- Nova identidade visual, tipografia, paleta e textos.
- Scroll narrativo com seções sticky que se encaixam, animações de entrada, órbitas, brilho e movimento.
- Layout responsivo para desktop e celular.
- Cardápio completo com os 8 itens e preços do projeto original.
- C3 Collection com os 19 produtos e preços do projeto original.
- Carrinho e envio de pedidos ao Firestore.
- Firebase Auth: login, cadastro, Google e recuperação de senha.
- Minha conta: edição de nome, histórico de compras e reservas.
- Reservas e formulário de contato integrados ao Firestore.
- Painel administrativo para visualizar reservas, pedidos e mensagens e atualizar status.

## Publicar no GitHub Pages
1. Abra **Settings → Pages** neste repositório.
2. Em **Build and deployment → Source**, selecione **GitHub Actions**.
3. Abra **Actions** e execute novamente o workflow **Publicar C3 Remastered no GitHub Pages**.

Depois da publicação, o site ficará em:
https://luiskksk.github.io/C3-Remastered/

## Firebase
O projeto usa o Firebase já configurado no C3 original. Em **Firebase Console → Authentication → Settings → Authorized domains**, confira se `luiskksk.github.io` está autorizado. O login e as gravações no Firestore dependem das regras e dos provedores já habilitados no projeto.

O painel administrativo só aparece para usuários cujo documento `usuarios/{uid}` tenha `admin: true`.

## Observações
- O repositório original não foi alterado.
- As imagens existentes são carregadas do repositório original por URLs públicas, sem duplicar os arquivos pesados.
- O JavaScript passa por validação de sintaxe no workflow de publicação.
