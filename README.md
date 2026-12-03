# TRUCO AI — base Android (0.1-alpha)

Projeto inicial Android em Kotlin. Inclui:
- Estrutura Gradle de aplicativo Android.
- Tela inicial simples.
- Pedido explícito de autorização Android para captura de tela.
- Serviço em primeiro plano associado à captura autorizada.
- Workflow do GitHub Actions para tentar gerar um APK de depuração.

## Estado real desta versão
**Ainda não reconhece cartas, naipes, vira ou jogadas.** O serviço apenas recebe a autorização de captura e contém o ponto de extensão para implementar a leitura de quadros. Também não foi compilado nem testado neste dispositivo.

## Como gerar o APK pelo GitHub
Depois de enviar o conteúdo desta pasta para a raiz do repositório, abra a aba **Ações** e execute **Build Android APK**. Se o build terminar com sucesso, baixe o artefato `truco-ai-debug-apk`.

Use apenas em partidas e serviços cujas regras permitam ferramentas auxiliares. A captura de tela depende de autorização explícita do usuário e pode ser encerrada pelo sistema ou pelo próprio usuário.
