# MENTIRA! — Acamp Edition · V4.3.2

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

- Sair remove o jogador da sala, inclusive durante partidas. Fechar/atualizar a aba tenta enviar uma saída imediatamente; caso a conexão seja interrompida sem aviso, a vaga é removida 8 segundos depois que o servidor detecta a desconexão (30 segundos de tolerância para uma entrada ainda sem conexão SSE).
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

## V4.4 — ranking, regras e voz experimental

- Ranking acumulado por sala, preservado ao retornar ao lobby; o histórico de participantes que saíram também permanece. Um novo ingresso cria nova identidade (mesmo nome não autentica a identidade anterior). A sala e o ranking continuam em memória: reinício do Render encerra a sessão.
- Na revanche e no lobby com ranking, cada participante ativo mostra Pronto/Aguardando. Ex-participantes não contam para iniciar.
- Conquistas por partida, empate compartilhado, e estatísticas acumuladas de vitórias, blefes bem-sucedidos, acertos e erros. Blefe bem-sucedido é aquele que deixou de poder ser contestado sem ser desmascarado. Destaques sem vencedor elegível são omitidos.
- Host: botão Regras no lobby/revanche; escolha primeira jogada, tempo normal, janela final, 1/2 baralhos (máximo 4 cartas por jogada), passar a vez, chat, reações e voz. Padrões anteriores preservados. O botão de compartilhar resultado gera PNG; no desktop pode baixar para envio manual.
- Chat/reações: nomes de elementos da interface alterados para reduzir falsos positivos de bloqueadores. Não há garantia de compatibilidade com toda lista de filtros; se necessário, autorize o site no uBlock.
- Voz: clique em Voz > Entrar no canal; ouvir primeiro, microfone desligado. Ative o microfone explicitamente e autorize o navegador. Controles de volume, silêncio global das vozes e por jogador. Sem vídeo e sem gravação. Conexão WebRTC direta via STUN público (Google/Cloudflare), sinalização privada pelo servidor; sem TURN, algumas redes não conectam. Requer HTTPS ou localhost. Voz experimental: teste dois jogadores antes de salas grandes; pode falhar em redes restritivas e em certos navegadores móveis. Não há serviço de retransmissão contratado. A conexão P2P pode expor informações de rede aos outros pares do canal.
- Teste: `npm test`; executar: `npm start`. Atualizar todos os arquivos do diretório jogo no repositório existente. Render publica via Auto-Deploy; evite publicar durante partidas.

## V4.4.1 — tentativa de correção de voz no iPhone

- Faixa de envio WebRTC estável desde a entrada no canal, associada a um MediaStream. Começa em silêncio, sem pedir acesso ao microfone; o microfone só é capturado ao clicar em Ativar microfone. Desativar interrompe a captura real, sem remover a faixa negociada.
- Botão Ativar áudio das vozes: retoma o AudioContext e tenta reproduzir as faixas remotas. Modo alternativo Web Audio disponível caso o modo padrão falhe. A saída alternativa também respeita o volume e o silenciamento.
- Teste de saída (bip) é exclusivamente local, não enviado à sala. Medidor de microfone e estado de conexão por jogador. Contadores de pacotes RTP, quando disponíveis, mostram tráfego inclusive silêncio; não garantem que a voz é audível.
- Se o problema persistir: teste PC e iPhone com microfone ativo e Voz > Ativar áudio das vozes; confira os contadores de pacotes enviados/recebidos e teste o modo alternativo no iPhone. Envie prints dos dois painéis. Use fones para evitar realimentação.
- Validação desta versão: suíte do servidor passou; sintaxe JS verificada; controles Ativar áudio, Testar saída e modo alternativo exercitados no Chromium com estado simulado. Teste de transmissão real não concluído no ambiente; ainda não validado em iOS. Sem novos serviços, TURN ou custos contratados.
