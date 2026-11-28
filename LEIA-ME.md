# MENTIRA! — Acamp Edition · V4.4.2

## Testar localmente
Node.js 20 ou superior. Na pasta `jogo`, execute `npm start`. Abra http://localhost:3000. Não há dependências externas do servidor. Para testes automatizados, `npm test`.

## Atualizar o jogo já publicado
Extraia o ZIP. No repositório GitHub já conectado ao Render, envie **o conteúdo de `jogo`** (não a pasta `jogo` nem o ZIP), preservando `public/` e `public/assets/`. Substitua os arquivos existentes. Faça commit. O Auto-Deploy do Render publicará a versão. A atualização reinicia o servidor e encerra as salas em memória; evite atualizar durante partidas.

## V4.3.2
- Painéis sociais independentes da mesa, na camada superior do navegador quando disponível.
- Abertura por clique, fechamento por botão ou Esc e ajuste de posição.

## V4.3.1

- No desktop, Chat e Reações ficam no cabeçalho da sala. No celular, continuam fixos no canto inferior. Atualização da versão dos arquivos de interface para evitar cache antigo.

## V4.3

- Sair remove o jogador da sala, inclusive durante partidas. Desde a V4.4.2, atualizar/minimizar a aba não envia uma saída. A vaga fica reservada por até 3 minutos no lobby/resultados, ou 1 minuto durante a partida, a partir da detecção de desconexão pelo servidor.
- Se o anfitrião sair sem fechar a sala, o próximo humano assume. Se não restar humano, a sala é encerrada. O botão **Fechar sala**, exclusivo do anfitrião, exige confirmação e encerra partida, ranking e chat para todos.
- Durante uma saída, as cartas da mão de quem saiu são descartadas sem revelar; se sair o iniciador ou o autor da jogada contestável, uma nova rodada pode começar, descartando o monte. Se sair o jogador da vez, o turno avança. Com menos de dois participantes, a partida volta ao lobby. Não há vitória automática por abandono.
- Chat recolhível, disponível no lobby, partida e resultados, com indicador de mensagens não lidas. Até 60 mensagens por sala, 240 caracteres por mensagem, intervalo de 700 ms entre envios. Texto exibido sem interpretar HTML.
- Oito stickers ilustrados aprovados: Mentira, Duvido, KKKKK, Boa, Tô de olho, Tomou, Meu Deus e Confiei. Reações animadas por 2,6 segundos junto ao avatar de quem enviou, com intervalo de 3 segundos entre envios. Sem revelar cartas ou afetar turnos.
- Testes V4.3: chat e isolamento de salas, limites e validação, reações, saída durante turno, conservação das cartas, transferência de host após desconexão SSE, permissão de fechar sala, evento de encerramento para convidados. Layout renderizado com dados simulados em Chromium (desktop 1366 × 768 e mobile 390 × 844); navegação direta no servidor bloqueada pelo ambiente. Teste multiplayer pelo navegador real ainda recomendado.

## V4.2

- Mesa e painel de ações/mão lado a lado em desktop, empilhados em telas menores; cronômetro junto dos botões. Mão compacta e rolável quando necessário.
- Novo seletor de valor com indicação explícita e seta, sem valor pré-selecionado.
- Passar a vez é permitido a partir da segunda jogada, incluindo bots. Preserva a última jogada para acusação e não altera a mão. A primeira jogada é obrigatória.
- Turnos no sentido horário. Ao completar uma volta sem acusação, depois dos 5 segundos e do descarte, o iniciador da nova rodada é o jogador anterior ao iniciador da rodada anterior (anti-horário).

## V4.1

- Jogadas comuns animadas no centro da mesa, sem modal.
- Cronômetro ampliado, com alerta nos cinco segundos finais.
- Revelação mais lenta; o servidor aguarda a animação antes de liberar a próxima jogada e a contagem de encerramento.

## V4
- Botões jogar e acusar lado a lado abaixo da mão. Bots podem ser adicionados/removidos no lobby pelo anfitrião (limite total 10); mínimo de 3 participantes para jogo real. Modo solo de pré-visualização preservado.
- A primeira jogada tem 30 segundos e as seguintes 20. Quando o tempo acaba, o servidor escolhe uma carta aleatória; se for início de rodada, anuncia o valor sorteado. Ao fechar uma volta, 5 segundos para contestar a última jogada. Se ninguém acusa, o monte é descartado e o jogador imediatamente anterior ao primeiro da rodada anterior inicia a nova rodada. Se alguém fica sem cartas, a janela final de vitória de 5 segundos tem prioridade.
- Avatar ativo ampliado, brilho, indicador e cronômetro. Overlays para jogada, confronto e resultado; somente cartas contestadas são reveladas. O brilho de cartas recebidas aparece apenas na mão do destinatário e desaparece automaticamente.
- Vencedor mostrado para todos, com um único áudio de encerramento. Ranking por vitórias, depois acertos e menos erros, acumulado por sala; todos os humanos confirmam Pronto para iniciar outra partida. Sem conta ou banco de dados; reinicializações apagam salas e ranking.
- Áudio: 22 efeitos/trechos fornecidos, convertidos para MP3 e cortados para eventos curtos; dois loops instrumentais originais sintetizados provisórios para menu e partida. Pronto e desmarcar reutilizam efeitos existentes. Os controles de volume/silenciar ficam no ícone de áudio; navegadores podem exigir interação antes de tocar. Confira as licenças Envato para uso em jogo web antes de publicar assets acessíveis. 

## Validação
Testes automatizados do servidor: distribuição/privacidade, SSE, acusações, vitória, ranking, bots, descarte temporizado e jogada automática. Na V4.2, os testes incluem passar a vez, preservação da última jogada, rotação do iniciador e descarte temporizado. Interface verificada com estado simulado no Chromium em 1366 × 768 (3 e 10 jogadores) e 390 × 844 (10 jogadores), com seleção de valor e disponibilidade dos botões. O acesso direto do navegador ao servidor local permanece bloqueado; confirmar integração visual e áudio em uma partida real.

## V4.4.2 — fluidez e acesso à mesa

- Chat de voz experimental e toda a sinalização WebRTC removidos. Música, efeitos, chat de texto e stickers preservados.
- Cards de conquistas retirados da tela de vitória e da imagem compartilhável. Ranking acumulado permanece ao voltar ao lobby, adicionar jogadores ou iniciar revanche. Uma nova entrada após sair/expirar cria nova identidade; o histórico da anterior permanece. Reconexão dentro do prazo mantém identidade, avatar, cartas e estatísticas. Reinício do servidor encerra salas e ranking (armazenamento em memória).
- Em telas baixas na horizontal, mesa à esquerda e mão/ações à direita. A mão pode rolar internamente. Modo vertical preservado. Animações de acusação e revelação ficam dentro da mesa, sem modal de bloqueio; chat, reações e áudio pessoal continuam disponíveis. Regras da sala só podem mudar no lobby/resultados.
- **Gerenciar jogadores**: anfitrião pode expulsar jogadores (e espectadores) mediante confirmação, inclusive com partida em andamento. Cartas descartadas em segredo, turnos reorganizados. Se houver menos de dois jogadores, a partida retorna ao lobby.
- Entrada no meio de partida ou sala cheia: modo espectador, sem cartas privadas ou ações de jogo, com chat, reações e ranking. Limite adotado: 10 jogadores ativos e 10 espectadores por sala. A fila de espectadores é promovida automaticamente em ordem de chegada quando a partida termina ou o anfitrião volta ao lobby, se houver vaga. Escolha avatar e confirme Pronto. Se não houver vaga, continue assistindo. A expulsão não constitui banimento permanente do código.
- Ausências: não há saída imediata ao minimizar ou recarregar. O prazo começa quando o servidor detecta que a conexão caiu; 180 segundos no lobby/resultados/espectador e 60 segundos durante jogo. A partida e as jogadas automáticas continuam. O botão Sair e expulsões são imediatos. O navegador/OS pode suspender a conexão antes que o servidor perceba.
- Validação: `npm test` passou incluindo regras anteriores, ranking após lobby, privacidade do espectador, promoção, expulsão, reconexão com mesma mão e duração dos temporizadores (verificada por inspeção e disparo controlado, sem esperar 3 minutos). Sintaxe JS verificada. A navegação direta Chromium → servidor local foi bloqueada por política do ambiente; teste no celular real recomendado. Em Chromium com estado simulado, layout e controles verificados em 1366 × 768, 844 × 390 e 390 × 844: duas colunas na horizontal, chat/reações/áudio durante animação, menu de expulsão e modo espectador.
