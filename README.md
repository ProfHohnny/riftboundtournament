# Riftbound Tournament Manager — v2.1 Hextech

Painel para organizar torneios presenciais de Riftbound TCG no navegador, em desktop, celular ou tablet.

## Recursos
- Cadastro individual e em lote de participantes.
- Pareamentos suíços aproximados e distribuição equilibrada de BYEs.
- Registro e correção de resultados.
- Classificação do evento e força dos adversários.
- Cronômetro de rodada.
- Cópia de confrontos e ranking para WhatsApp.
- Histórico local de eventos.
- Backup e restauração por arquivo JSON.
- PWA com cache para uso offline após o primeiro acesso.

## Publicação no GitHub Pages
1. Envie os arquivos do pacote para a raiz deste repositório, incluindo `index.html`, `manifest.webmanifest`, `sw.js` e a pasta `assets/`.
2. Abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch `main` e a pasta `/(root)`, depois salve.
5. Aguarde a publicação. O endereço esperado é https://profhohnny.github.io/riftboundtournament/.

## Dados e privacidade
Os dados dos torneios são salvos localmente no navegador (IndexedDB, com alternativa de armazenamento local). O GitHub Pages hospeda os arquivos do aplicativo, mas não recebe os resultados. Não há login nem sincronização em nuvem nesta versão. Exporte backups JSON periodicamente e antes de trocar de dispositivo ou limpar os dados do navegador.

## Observação competitiva
O pareamento suíço e os critérios de classificação são auxiliares/heurísticos; não representam certificação de conformidade integral com o regulamento oficial de Riftbound. Confira as regras e os critérios oficiais do evento antes de divulgar uma classificação definitiva.

## Identidade visual
Direção visual competitiva inspirada em painéis de TCG, com fundo escuro, superfícies azul-carvão, tipografia branco-pergaminho, detalhes dourados e acentos ciano.

Ferramenta comunitária independente para organização de torneios.
