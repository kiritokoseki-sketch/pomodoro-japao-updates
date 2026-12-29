# Pomodoro Japão v0.6.1

## Pomodoro Japão v0.6.1 — performance

A v0.6.0 puxou 419,5 MB de RAM e 16% de CPU no PC do Gabriel — pior
que o Electron. Esta versão corrige sem perder função nem visual:

- GPU do WebView2 desligada (era 288 MB sozinha); a cena 2D
  rasteriza por software, como no Electron otimizado.
- Fim das camadas gigantes promovidas (`will-change`) do parallax.
- Sem blur sobre a cena animada; sombra do bilhete mais barata.
- Cena com teto de 30 fps; frenagem suave intacta.
- Clima animado pausa com a janela oculta/minimizada.
- Ticket de 16 px não reconstrói o bilhete escondido.

- Setup NSIS por usuário (sem admin): instala em
  `%LOCALAPPDATA%\Pomodoro Japao` (pasta do Tauri; a do Electron era
  `%LOCALAPPDATA%\Programs\Pomodoro Japao`), cria atalhos no Desktop e
  no menu Iniciar e tem desinstalador próprio.
- Progresso e configurações NÃO são tocados: continuam em
  `%APPDATA%\Pomodoro Japao\pomodoro-japao-state.json`, o mesmo arquivo
  do Electron. Instalar por cima (ou voltar para o Electron) mantém a
  jornada, os carimbos, os tickets e as configurações.
- Requer o WebView2 da Microsoft (já vem no Windows 11 e na maioria dos
  Windows 10 atualizados; o setup baixa o instalador dele se faltar).
- Atualização pelo próprio app: baixa as partes de `release/parts/` do
  repo de updates, confere o SHA-256 de cada parte e do setup inteiro e
  só então instala. Com sessão em andamento, espera confirmação ou o
  fim da pausa/sessão.
- SHA-256 do setup: `36f912d2d9942a0f61da37c1c516f037b69b7ba34d910b0fb6587d6ea61b6967`
