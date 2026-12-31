# ptn-scoreboard-sim

Simulador para testar o [ptn-scoreboard](https://github.com/peladaptn/ptn-scoreboard), o telão da Pelada Patronato. Ele faz o papel do app que vai controlar o placar: cada botão envia um sinal ao Firebase e mostra o que foi enviado.

- **Simulador:** https://ptn-scoreboard-sim.vercel.app
- **Telão:** https://ptn-scoreboard.vercel.app

## Como usar

1. Abra o telão em uma tela e o simulador em outra. O simulador funciona no celular.
2. Entre com um usuário de operador. Quem cria é o dono do projeto, no console do Firebase.
3. Clique em **Preparar a noite**, depois em **Jogo** e em **Iniciar a partida**.

O simulador usa o mesmo banco do placar oficial: **não use durante uma pelada**, porque **Aguardar sorteio** e **Preparar a noite** apagam os gols.

## O que cada parte faz

| Parte | Sinais |
|---|---|
| Aguardar sorteio | Limpa o placar e mostra a tela de espera |
| Preparar a noite | 3 ou 4 times (desmarque o que não joga), jogadores, quantidade de jogos e segundos por jogo |
| Mudar a tela | Abertura, jogo, tabela, próximo jogo, um jogo específico ou o fim da noite com o campeão escolhido |
| Relógio | Iniciar, pausar, zerar e pular para 0:35, para ver o fim do jogo |
| Gols | Marcar com autor e passe, gol contra (no fim da lista de autores), desfazer, e reenviar o último para conferir que não conta duas vezes |
| Sinais enviados | Método, caminho e conteúdo de cada envio, prontos para copiar |

Os confrontos seguem a ordem do todos contra todos e se repetem a partir do 7º jogo, ou do 4º com 3 times.

## Para quem faz o app oficial

O formato completo está na [especificação dos sinais](https://github.com/peladaptn/ptn-scoreboard/blob/main/docs/integracao.md). Se um envio aparecer como "Recusado", o usuário não é operador ou o dado está fora do formato.

## Código

- `index.html`: a página inteira. A função `envia` é o único lugar que escreve no Firebase.
- `config.js`: configuração do Firebase, a mesma do telão. Pode ser pública.

Cada push na `main` publica sozinho na Vercel. [Operação, custos e problemas comuns](https://github.com/peladaptn/ptn-scoreboard/blob/main/docs/operacao.md) estão no repositório do telão.
