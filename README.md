# Riftbound Tournament Manager — v2.1 Hextech

Aplicativo web para organização de torneios presenciais de Riftbound TCG. Interface responsiva para desktop, celular e tablet, com suporte a instalação como PWA.

## Recursos
- Cadastro individual e em lote de participantes.
- Pareamentos suíços heurísticos, priorizando pontuações próximas e evitando confrontos repetidos quando possível.
- BYE para número ímpar de jogadores, com distribuição equilibrada.
- Registro e correção de resultados.
- Classificação da sessão, histórico de eventos e cronômetro de rodada.
- Texto pronto para copiar e compartilhar no WhatsApp.
- Backup e restauração dos dados em JSON.
- Persistência local no navegador via IndexedDB e modo offline após o primeiro acesso.

## Publicação no GitHub Pages
1. Envie os arquivos do projeto para a raiz da branch `main`.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha `main` e `/(root)`, e salve.
5. Aguarde a publicação e acesse o endereço indicado pelo GitHub Pages.

## Dados e privacidade
Os dados do torneio são armazenados localmente no navegador/dispositivo. O GitHub Pages hospeda apenas os arquivos do aplicativo; não existe sincronização automática entre dispositivos ou armazenamento em nuvem. Use o backup JSON para transferir ou preservar eventos.

## Limitações competitivas
O pareamento e os critérios auxiliares de classificação são heurísticos e não constituem certificação de conformidade integral com o regulamento oficial. Para eventos sancionados ou competitivos, confira as regras e os critérios oficiais vigentes.

## Identidade visual
Tema escuro Hextech com fundo `#080B12`, superfícies `#111724`, texto `#F0E6D2`, ouro `#C89B3C` e ciano `#0AC8B9`.

Ferramenta comunitária independente para organização de torneios.
