# MENTIRA! — Acamp Edition V3

Jogo web de blefe para 3 a 10 jogadores, com modo de visualização individual para o anfitrião. Não requer instalar dependências do npm.

## Executar no Windows
1. Encerre a versão anterior no terminal (Ctrl+C).
2. Extraia o ZIP completo. Abra a pasta `jogo`, onde estão `package.json` e `server.js`.
3. Na barra de endereço do Explorador digite `cmd` e pressione Enter.
4. Execute `npm start` (Node.js 20 ou posterior).
5. Abra http://localhost:3000. Para conferir a mesa, crie uma sala, escolha seu avatar e clique em **Testar a mesa sozinho**. O teste distribui 13 cartas e não simula adversários. Use Voltar ao lobby para retornar à sala normal.

## Multiplayer
- Crie uma sala e compartilhe o link por meio do botão Convidar. O convidado recebe uma tela exclusiva com o nome e botão de entrar; o código é extraído do link.
- Todos escolhem um dos 12 avatares e clicam em Pronto. O anfitrião inicia quando houver pelo menos três jogadores e todos estiverem prontos. A revanche mantém as escolhas anteriores. Voltar ao lobby limpa os estados de pronto.
- A regra continua sendo a mesma da V2: um valor por rodada, até quatro cartas por jogada, acusação da última jogada e 30 segundos para contestar a última mão.
- Para acessar a mesma partida por computadores diferentes, publique o servidor (ou use o IP de um computador na rede local, se o firewall permitir). Não compartilhe localhost com amigos que não estão no seu computador.

## Identidade e áudio
- Fundo e logos derivados dos arquivos enviados; o verso/monte usa a arte do Illustrator. As frentes das cartas foram completadas em CSS, com símbolos e nomes em português. Os 12 avatares aprovados foram separados em PNG.
- Os títulos fixos usam imagens geradas a partir da tipografia Glitz fornecida. A interface usa Sora via Google Fonts, quando disponível, com fonte do sistema como fallback. Não há arquivos de fontes redistribuídos no ZIP.
- Botão Áudio abre os volumes e silenciamento. Os sons e a música opcional são sintetizados no navegador; música começa desligada. O primeiro clique libera o áudio. Vozes personalizadas e arquivos de áudio não foram fornecidos, portanto não estão incluídos.

## Hospedar
Envie o conteúdo da pasta `jogo` para um repositório no GitHub. Crie um Web Service Node no Render, usando `npm start` como comando de execução. O arquivo render.yaml também está incluído. As salas ficam em memória: reiniciar o servidor elimina as salas. Não há banco de dados.

## Testes
Execute `npm test` para verificar regras, privacidade das cartas, eventos multiplayer, avatares, pronto, teste individual, acusações e vitória. O teste visual ponta a ponta não pôde ser concluído porque o navegador deste ambiente bloqueia o servidor local; confira a interface real no seu computador.
