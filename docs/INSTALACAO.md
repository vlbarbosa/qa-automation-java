# Como instalar e rodar o que eu construí

Este é o guia que escrevi para quem quiser rodar meu projeto no **Visual Studio Code** (Windows). Não é preciso instalar o Maven separado: a extensão de Java do VS Code já baixa as bibliotecas e roda os testes sozinha — foi assim que configurei para ficar simples de reproduzir o ambiente.

## 1. Programas que você vai precisar

| Programa | Onde baixar | Observação |
| --- | --- | --- |
| Java JDK 25 LTS | [adoptium.net](https://adoptium.net) (Temurin 25) | Na instalação, marque **Set JAVA_HOME variable** |
| Visual Studio Code | [code.visualstudio.com](https://code.visualstudio.com) | O azul, não o "Visual Studio" roxo |
| Git | [git-scm.com](https://git-scm.com) | Instalação padrão |
| Google Chrome | [google.com/chrome](https://www.google.com/chrome) | Necessário para os testes Web que escrevi |

Depois de instalar tudo, reinicie o computador — economiza um bom tempo de troubleshooting depois.

## 2. Extensão do VS Code que uso

1. Abra o VS Code e aperte `Ctrl+Shift+X`.
2. Instale o **Extension Pack for Java** (Microsoft) — é a extensão que uso para rodar tudo sem precisar do Maven na linha de comando.

## 3. Como eu abro o projeto

1. **File → Open Folder** e escolha a pasta `qa-automation-java`.
2. Confirme "Yes, I trust the authors".
3. Aguarde a importação no rodapé (no meu caso levou de 2 a 5 minutos na primeira vez) até aparecer **Java: Ready**.

## 4. Como eu rodo os testes

1. Clico no ícone **Testing** (béquer) na barra lateral.
2. Rodo **PostsApiTest** (API) e **LoginWebTest** (Web) clicando no ▶.
3. Não rodo o **LoginMobileTest** nem "Run All" sem o ambiente Appium configurado — ele vai falhar, porque depende de um emulador ativo (expliquei isso melhor na seção 6).

## 5. Como publiquei no GitHub

1. No terminal (**Terminal → New Terminal**), configurei uma vez só:
   ```bash
   git config --global user.name "Seu Nome"
   git config --global user.email "seu-email@exemplo.com"
   ```
2. Usei o ícone **Source Control** → **Publish to GitHub** → entrei na minha conta pelo navegador.
3. Escolhi **public repository**, porque esse projeto é meu portfólio — faz sentido estar visível.
4. Depois, abri o repositório e conferi a aba **Actions**, para confirmar que o pipeline de CI estava rodando.

## 6. Ambiente mobile (opcional, só se quiser rodar o teste Android)

Deixei essa parte como opcional porque exige mais configuração do que as camadas de API e Web — é a parte mais "cara" de manter, como expliquei em [CONCEITOS.md](CONCEITOS.md).

1. Instalei o [Node.js LTS](https://nodejs.org)
2. Instalei o [Android Studio](https://developer.android.com/studio) e criei um emulador no Device Manager
3. No terminal, rodei:
   ```bash
   npm i -g appium
   appium driver install uiautomator2
   appium
   ```
4. Usei o [Appium Inspector](https://github.com/appium/appium-inspector/releases) para mapear os elementos da tela antes de escrever o Page Object
5. Baixei o `.apk` do app de exemplo (instruções em [`apps/LEIA-ME.md`](../apps/LEIA-ME.md)) e rodei o `LoginMobileTest`

## Problemas que já enfrentei e como resolvi

| Problema | O que fiz para resolver |
| --- | --- |
| Java não encontrado | Reiniciei o PC e confirmei que o JDK 25 tinha sido instalado com JAVA_HOME configurado |
| Nenhum teste aparece no béquer | Esperei o "Java: Importing" terminar; quando travou, usei `Ctrl+Shift+P` → **Java: Clean Java Language Server Workspace** |
| Erro de driver no teste Web | Atualizei o Chrome — o Selenium Manager baixa o driver certo automaticamente, mas precisa de um Chrome atualizado |
| Linhas vermelhas no código | Somem sozinhas quando a importação do projeto termina — não precisei fazer nada além de esperar |
