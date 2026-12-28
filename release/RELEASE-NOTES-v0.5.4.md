# Pomodoro Japão v0.5.4

- Updater com feedback impossível de não ver: verificando, barra grande,
  percentual, MB baixados/total, parte atual/total, velocidade, cancelar,
  montando e conferindo SHA-256, chip no HUD principal.
- Setup NSIS one-click por usuário (sem admin): instala em
  `%LOCALAPPDATA%\Programs\Pomodoro Japao`, cria atalhos, fecha o app
  antigo, preserva progresso/configurações e relança no fim.
- Transição: quem está na v0.5.3 baixa este setup pelo updater e abre
  uma última vez; da v0.5.4 em diante baixa, confere e instala sozinho.
- Com sessão em andamento, a instalação espera confirmação ou o fim da
  pausa/sessão. Erro ou cancelamento apaga o parcial e oferece tentar de novo.
- Fechar o app encerra overlay/processos filhos sem órfão; setup e
  desinstalador encerram a árvore do app com espera/retry antes de mexer
  nos arquivos, sem deixar pasta travada.
- Memória otimizada: locutora sob demanda (sem decodificar 19 vozes no
  primeiro clique), caches limitados, postal/álbum fora do DOM quando
  fechados, cena pausada com janela oculta/minimizada, overlay mínimo
  sem reconstruir o bilhete e hardware acceleration desligada.
