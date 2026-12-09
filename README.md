# Riftbound Tournament Manager — v2.1 Hextech

Aplicação web/PWA para organizar torneios presenciais de **Riftbound TCG** em desktop, celular ou tablet. Interface competitiva em dark mode, com persistência local e suporte a uso offline após o primeiro acesso.

## Recursos

- Cadastro individual e em lote de participantes.
- Pareamentos suíços aproximados, com tentativa de evitar confrontos repetidos.
- Distribuição equilibrada de BYEs.
- Registro e correção de resultados.
- Classificação do evento, vitórias, derrotas e força dos adversários.
- Rodadas automáticas ou definidas manualmente.
- Cronômetro de rodada.
- Cópia de pareamentos e classificação para WhatsApp.
- Histórico de eventos.
- Backup e restauração por arquivo JSON.
- PWA com service worker e cache para uso offline.

## Tecnologias e armazenamento

O projeto é um frontend estático em HTML, CSS e JavaScript, sem backend obrigatório. Os dados ficam no navegador do organizador (IndexedDB, com alternativa de armazenamento local). Não há login nem sincronização em nuvem nesta versão.

Exporte backups JSON periodicamente, principalmente antes de trocar de aparelho, limpar os dados do navegador ou reinstalar o navegador.

## Executar localmente

Como o service worker e alguns recursos do navegador exigem HTTP/HTTPS, use um servidor local. Por exemplo:

~~~bash
python -m http.server 8080
~~~

Acesse http://localhost:8080.

## Publicar no GitHub Pages

1. Mantenha index.html, manifest.webmanifest, sw.js e a pasta assets/ na raiz do repositório.
2. Abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch main e a pasta /(root).
5. Salve e aguarde a conclusão do deploy.

Endereço esperado: https://profhohnny.github.io/riftboundtournament/

## Observação competitiva

O pareamento suíço e os critérios de classificação são heurísticos e auxiliares. Esta ferramenta não declara conformidade integral com o regulamento oficial de Riftbound. Confira as regras e os critérios oficiais do evento antes de divulgar uma classificação definitiva.

## Identidade visual

Direção visual Hextech com fundo #080B12, superfícies #111724, texto branco-pergaminho #F0E6D2, detalhes dourados #C89B3C e acentos ciano #0AC8B9. As cores dos domínios são usadas em etiquetas discretas.

Ferramenta comunitária independente para organização de torneios.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/ProfHohnny/portifolio/main/assets/spike-idle.gif" width="360" alt="Spike Spiegel em pixel art animada, de Cowboy Bebop">
</p>
<p align="center"><sub>See you, space cowboy. — uma homenagem a <em>Cowboy Bebop</em>.</sub></p>
