# Riftbound Tournament Manager — v3 Nexus

Aplicação web/PWA para organizar torneios presenciais de **Riftbound TCG** na loja, em desktop, celular ou tablet. Visual inspirado no cliente de League of Legends (azul-marinho, dourado Hextech, lado azul × lado vermelho) com a identidade do Riftbound: cristal do Nexus, os seis domínios e a Legend de cada jogador.

Roda **100% offline no aparelho do organizador**, sem servidor e sem login. Publicado no GitHub Pages, depois do primeiro acesso o service worker mantém tudo em cache.

## Recursos

- Cadastro de jogadores com **Legend e domínios**, com a **foto da Legend como avatar nas mesas** e os **símbolos das runas de domínio** no lugar dos losangos (todas as 58 Legends / 57 campeões atuais; imagens oficiais embutidas no app para funcionar offline) (Fury, Calm, Mind, Body, Chaos, Order), individual ou em lote no formato `Nome; Legend`.
- **Check-in** antes da primeira rodada, **drop** durante o torneio (a mesa atual vira W.O.) e **entrada tardia** a partir da próxima rodada.
- Pareamento suíço por faixa de pontos, evitando revanche sempre que possível e avisando quando ela for inevitável.
- **BYE** para o jogador de menor classificação que ainda não recebeu folga, valendo vitória (3 pontos).
- Resultado **MD3** por mesa: 2–0, 2–1, empate, W.O. e correção de resultado.
- Pontuação **3/1/0** e desempates **winrate de carreira → OMW% → GW% → OGW%**, com piso de 33% nos percentuais de adversários. O winrate soma o torneio atual, os eventos arquivados e as partidas passadas importadas — é ele que ordena o pódio quando vários jogadores fecham com o mesmo placar (ex.: quatro 2/1).
- **Importação de partidas passadas** (aba Histórico): resultados de torneios sem o app, um a um ou em lote (`Nome A 2-1 Nome B`), incluindo placar agregado antigo (`Nome 12/5`), para alimentar o winrate de carreira.
- **Arte do pódio** gerada no aparelho (1080×1350): campeão em destaque e classificação completa com a **foto da Legend de cada jogador**, pontos, placar e winrate — baixar em PNG ou compartilhar direto para o grupo.
- **Top 4 ou Top 8** opcional após o suíço, com chave visual e seeding pela classificação.
- Cronômetro de rodada (60 min por padrão) com alertas sonoros aos 10, 5 e 0 minutos, tempo extra por mesa e **modo projetor** em tela cheia para a TV da loja.
- Classificação ao vivo, meta de domínios do salão e cópia de confrontos/ranking para WhatsApp.
- Histórico de eventos arquivados neste aparelho, com **exclusão de evento individual, apagar todo o histórico e apagar os registros de partidas passadas** (tudo com confirmação; o que é excluído sai do winrate de carreira).
- **Backup e restauração por arquivo JSON**: exporte ao encerrar o evento e carregue depois, em qualquer dispositivo. Backups das versões anteriores continuam importáveis.
- PWA instalável, com cache para uso offline.

## Tecnologias e armazenamento

Frontend estático em HTML, CSS e JavaScript, sem dependências externas e sem backend. Os dados ficam no navegador do organizador (IndexedDB, com alternativa em armazenamento local).

Exporte backups JSON periodicamente, principalmente antes de trocar de aparelho, limpar os dados do navegador ou reinstalar o navegador.

## Executar localmente

Como o service worker exige HTTP/HTTPS, use um servidor local:

~~~bash
python -m http.server 8080
~~~

Acesse http://localhost:8080. Para ver uma demonstração com dados de exemplo (sem salvar nada), abra `http://localhost:8080/?demo=1`.

## Publicar no GitHub Pages

1. Mantenha `index.html`, `manifest.webmanifest`, `sw.js` e a pasta `assets/` na raiz do repositório.
2. Abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch `main` e a pasta `/(root)`.
5. Salve e aguarde o deploy.

Endereço esperado: https://profhohnny.github.io/riftboundtournament/

## Observação competitiva

O pareamento e os desempates seguem a convenção dos eventos de Riftbound (MD3, 3/1/0, OMW%/GW%/OGW%), mas esta é uma ferramenta comunitária auxiliar e não declara conformidade integral com o regulamento oficial. Confira as regras do evento antes de divulgar uma classificação definitiva.

Ferramenta comunitária independente. League of Legends e Riftbound são marcas da Riot Games.

---

<p align="center"><img src="https://media1.tenor.com/m/nuzSF2TFK2MAAAAd/cowboy-bebop-spike-death.gif" width="620" alt="Spike Spiegel com a arma apontada, em GIF de Cowboy Bebop"></p>
<p align="center"><sub>See you, space cowboy. · <em>Cowboy Bebop</em></sub></p>
