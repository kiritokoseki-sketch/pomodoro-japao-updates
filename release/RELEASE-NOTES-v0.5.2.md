# Pomodoro Japão v0.5.2

- Updater redesenhado: **sem GitHub Release e sem workflow**. O app lê
  `release/update.json` neste repositório, baixa as partes `.b64` do zip em
  `release/parts/`, junta na ordem e confere tamanho e SHA-256 de cada parte
  e do zip inteiro antes de gravar em Downloads. Nada é executado sozinho.
- Cartões-postais colecionáveis da v0.5.1 (1600×1000, cena por cidade).
- Sem sistema de bloqueio.

## Arquivos

- `release/update.json` (manifesto schema 2)
- `release/parts/` — 17 partes `.b64` de até 6 MiB binários
- `release/Pomodoro-Japao-0.5.2-win.zip.sha256`

Zip final: `Pomodoro-Japao-0.5.2-win.zip` (104204210 bytes)
SHA-256: `3eb2f0d8ac09b70b0c37842f163d06611aeeb8880053d07d3494bd11f17276f7`

Instalação: pelo botão **Verificar atualização** nas Configurações do app, ou
extraindo o zip e rodando `Pomodoro Japao.exe`. O progresso fica no AppData e
não é apagado ao trocar de versão.
