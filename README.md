# Jo Ken Po ✊✋✌️

Jogo de pedra, papel e tesoura contra o computador, feito em **React Native** com **Expo**. Você escolhe a sua jogada, o celular sorteia a dele e o placar vai somando. Quem chegar a 5 pontos primeiro vence.

![Capa](./docs/capa.jpg)

## 🎮 Como jogar

1. Toque em **pedra**, **papel** ou **tesoura** na parte de baixo da tela.
2. O computador sorteia a jogada dele, e as duas aparecem lado a lado, com o **VS** no meio.
3. Quem vencer a rodada ganha 1 ponto. No empate, ninguém pontua.
4. Ao chegar a 5 pontos, aparece o aviso **"Você Ganhou!!!!"** ou **"Você perdeu!!!!"**, com o botão **Jogar novamente**.
5. O botão **NOVA PARTIDA** pergunta se você quer reiniciar e zera o placar.

![Como funciona](./docs/regras.jpg)

## 📸 Telas

| Início | Rodada | Placar | Nova partida | Vitória |
|---|---|---|---|---|
| ![](./docs/1-inicio.jpg) | ![](./docs/2-jogada-vitoria.jpg) | ![](./docs/3-placar.jpg) | ![](./docs/4-nova-partida.jpg) | ![](./docs/5-voce-ganhou.jpg) |

## 🛠️ Tecnologias

- React Native 0.73
- Expo SDK 50
- React Hooks (`useState`, `useEffect`)
- Componentes `Modal`, `Pressable`, `ImageBackground` e `Image`

## ▶️ Como rodar

    npm install
    npx expo start

Depois, abra no app **Expo Go** pelo QR Code ou pressione `w` para abrir no navegador.

## 💬 Sobre o projeto

Esse foi um dos meus primeiros apps em React Native: o bom e velho jokenpô, só que contra o celular. Na parte de baixo da tela ficam as três mãos (pedra, papel e tesoura). Você toca numa delas, o app sorteia a jogada do computador e mostra as duas lado a lado, com um "VS" no meio, tipo jogo de luta.

O placar fica no meio da tela e vai subindo a cada rodada. Quem fizer 5 pontos primeiro ganha, e aí aparece uma janelinha dizendo se você ganhou ou perdeu, com um botão para jogar de novo. Também coloquei um botão de "Nova partida" que pergunta antes se você quer mesmo reiniciar, para ninguém zerar o placar sem querer.

Fiz questão de deixar o visual com cara de jogo: o título desenhado, as mãos em estilo cartoon e um fundo colorido em degradê. Foi aqui que eu entendi de verdade como o estado funciona no React. Cada toque muda o placar, e a tela se atualiza sozinha.

### Tecnologias que usei

- **React Native:** o framework do app. A tela é montada com componentes como `View`, `Text` e `Image`, e todo o código fica num único arquivo, o `App.js`.

- **Expo (SDK 50):** usei para criar e rodar o projeto sem precisar configurar Android Studio ou Xcode. Com o `npx expo start`, dá para testar no celular pelo Expo Go ou no navegador.

- **useState:** guarda tudo o que muda durante o jogo: a jogada do jogador, a do computador, os dois placares e se cada modal está aberto ou fechado.

- **useEffect:** fica observando o placar. Quando um dos lados chega a 5, ele abre o modal de fim de jogo.

- **Math.random:** o computador escolhe a jogada com `Math.floor(Math.random() * 3) + 1`, que sorteia um número de 1 a 3 (pedra, papel ou tesoura).

- **Pressable:** as três mãos e os botões são `Pressable`, que chamam a função `jogar()` com o valor da jogada ou abrem e fecham os modais.

- **Modal:** usei dois modais transparentes com animação `fade`: um para o resultado final ("Você Ganhou!!!!" / "Você perdeu!!!!") e outro para confirmar a nova partida, com os botões Não e Sim.

- **ImageBackground e Image:** o fundo em degradê é uma imagem aplicada com `ImageBackground`. O título, as mãos, o "VS" e a caixinha de interrogação (que aparece antes da primeira jogada) são imagens da pasta `assets`, trocadas de acordo com a jogada.

- **StyleSheet:** os estilos ficam num `StyleSheet.create`, com flexbox para alinhar o placar, as jogadas e os botões.
