# MENTIRA! — Acamp Edition · V4.2

## Testar localmente
Node.js 20 ou superior. Na pasta `jogo`, execute `npm start`. Abra http://localhost:3000. Não há dependências externas do servidor. Para testes automatizados, `npm test`.

## Atualizar o jogo já publicado
Extraia o ZIP. No repositório GitHub já conectado ao Render, envie **o conteúdo de `jogo`** (não a pasta `jogo` nem o ZIP), preservando `public/` e `public/assets/`. Substitua os arquivos existentes. Faça commit. O Auto-Deploy do Render publicará a versão. A atualização reinicia o servidor e encerra as salas em memória; evite atualizar durante partidas.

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
