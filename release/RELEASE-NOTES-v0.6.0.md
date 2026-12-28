# Pomodoro Japão v0.6.0

Porte para Rust/Tauri sem perder nada: mesma jornada, mesmo progresso, bem menos RAM que o Electron. Hover dos botões sem estalo, locutora com menos reverb e cauda suave, texto da tela não selecionável, volume da voz separado dos efeitos e a estação entrando pelo cenário quando a sessão termina ou para, como se o trem já fosse parar ali.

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
- SHA-256 do setup: `ec00a8324cf549cfe12dffd11971a1e2f744828eefac402f032180b78a9a5ae3`
