# ptn-scoreboard-sim

Simulador para testar o [ptn-scoreboard](https://github.com/peladaptn/ptn-scoreboard). Ele faz o papel do app que vai controlar o placar: cada botão envia um sinal ao Firebase e mostra o que foi enviado.

## Como usar

1. Configure o Firebase seguindo o [passo a passo](https://github.com/peladaptn/ptn-scoreboard/blob/main/docs/firebase.md).
2. Cole a configuração em `config.js`, a mesma do telão.
3. Abra o telão em uma tela e o simulador em outra.
4. Entre com o usuário de operador e clique em **Preparar a noite**.

O formato dos sinais está na [especificação](https://github.com/peladaptn/ptn-scoreboard/blob/main/docs/integracao.md).

Os dois usam o mesmo banco do placar oficial: não use o simulador durante uma pelada.
