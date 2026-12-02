# Conceitos que apliquei no projeto

Este documento reúne a teoria que embasou cada parte do código que escrevi. Fiz questão de deixar isso registrado porque, para mim, automação de qualidade não é só "fazer o teste passar" — é entender por que cada técnica existe e quando ela se aplica. Cada seção indica em qual arquivo o conceito aparece na prática.

---

## 1. Por que priorizei testes de API sobre testes de tela

```
        /\        UI (Web e Mobile)  → poucos: lentos e frágeis
       /  \
      /----\      API / Integração   → quantidade média
     /      \
    /--------\    Unitários          → muitos: rápidos e baratos
```

Segui a lógica da pirâmide de testes: quanto mais alto, mais lento e mais caro o teste fica de manter. Por isso concentrei a maior parte dos meus testes na camada de API: é ali que validei as regras de negócio, com execução rápida e resultado estável. Deixei a interface (Web e Mobile) só para os fluxos que realmente importam de ponta a ponta, como login — e isso não foi acaso, foi decisão consciente de estratégia de testes.

---

## 2. Testes de API — como estruturei `api/PostsApiTest.java`

### Métodos HTTP que usei

| Método | Para quê | Idempotente? |
| --- | --- | --- |
| GET | Consultar | Sim |
| POST | Criar | Não |
| PUT | Substituir o registro inteiro | Sim |
| PATCH | Alterar parte do registro | Não necessariamente |
| DELETE | Excluir | Sim |

**Idempotente**, no sentido que usei aqui: chamar uma ou várias vezes produz o mesmo resultado — é um conceito que considero essencial para saber o que esperar ao repetir uma chamada, por exemplo depois de um timeout.

### Status codes que validei

| Código | Significado |
| --- | --- |
| 200 | OK |
| 201 | Criado |
| 204 | Sucesso sem corpo |
| 400 | Requisição inválida |
| 401 | Não autenticado ("não sei quem você é") |
| 403 | Sem permissão ("sei quem é, mas não pode") |
| 404 | Não encontrado |
| 422 | Regra de negócio violada |
| 500 | Erro interno do servidor |

### O padrão que usei em todo teste: given / when / then

```java
given()   // DADO: preparo (headers, body, parâmetros)
.when()   // QUANDO: a chamada HTTP
.then()   // ENTÃO: as validações
```

Adotei essa estrutura porque ela deixa qualquer teste legível para quem for ler depois de mim — inclusive eu, meses depois.

### O que decidi validar em cada chamada de API

1. Status code
2. Corpo da resposta (campos e valores)
3. Contrato (formato e tipos) — implementei em `schemas/post-schema.json`
4. Tempo de resposta
5. Cenários negativos (dados inválidos, recurso inexistente)
6. Autenticação e permissão
7. Persistência (quando criei algo, consultei de novo para confirmar que realmente foi salvo)

### Por que incluí teste de contrato

O JSON Schema que escrevi define quais campos são obrigatórios e de que tipo. Fiz isso porque, se o back-end mudar o formato da resposta sem avisar, quem consome a API (um app, um site, outro sistema) pode quebrar silenciosamente. Meu teste de contrato detecta essa mudança antes que ela vire incidente em produção — é a mesma lógica de controle que já aplico ao validar conformidade documental no meu trabalho, só que em formato de dados.

---

## 3. Testes Web — como organizei a pasta `web/`

### Como o Selenium WebDriver funciona (e por que confiei nele)

```
Teste Java → WebDriver → ChromeDriver → Google Chrome
```

O Selenium controla o navegador pelo protocolo **W3C WebDriver**. Usei o **Selenium Manager** (disponível desde a versão 4.6), que baixa o ChromeDriver automaticamente — não precisei gerenciar essa dependência manualmente.

### Como escolhi meus locators

| Locator | Exemplo | Por que usei (ou evitei) |
| --- | --- | --- |
| id | `By.id("login-button")` | Minha primeira escolha sempre — mais rápido e estável |
| name | `By.name("email")` | Uso quando não existe id |
| cssSelector | `By.cssSelector("[data-test='error']")` | Flexível e rápido, minha segunda opção preferida |
| xpath | `By.xpath("//button[text()='Entrar']")` | Só uso quando não há alternativa — é poderoso, mas frágil e lento |

Evitei xpath absoluto (`/html/body/div[2]/...`) de propósito: qualquer mudança de layout quebraria meu teste.

### Como tratei as esperas

| Tipo | Como funciona | Usei? |
| --- | --- | --- |
| Implícita | Vale para todo `findElement` | Evitei misturar com explícita |
| **Explícita** (`WebDriverWait`) | Espera uma condição específica num elemento | **Sim, foi minha escolha padrão** |
| Fluent | Explícita com intervalo de checagem configurável | Reservei para casos específicos |
| `Thread.sleep` | Pausa fixa | **Não usei em nenhum teste** |

Implementei isso em `BasePage.java`, nos métodos `esperarVisivel` e `clicar`.

### Por que apliquei o Page Object Model (POM)

Decidi que cada tela da aplicação viraria uma classe própria, com seus locators privados e ações públicas.

| Sem POM | Com POM (o que fiz) |
| --- | --- |
| Locators repetidos em vários testes | Locator definido uma única vez |
| Mudou a tela → corrige vários arquivos | Mudou a tela → corrijo uma classe só |
| Teste cheio de `findElement` | Teste legível: `loginPage.loginComSucesso(...)` |

### Como evitei testes "flaky" (instáveis)

Um teste flaky é aquele que passa e falha sem nenhuma mudança no código — e é a pior coisa que pode acontecer numa suíte de automação, porque destrói a confiança de quem olha o resultado. Foi assim que me precavi:

| Causa comum | O que fiz para evitar |
| --- | --- |
| Esperas mal feitas | Esperas explícitas centralizadas na `BasePage` |
| Testes dependentes entre si | Cada teste meu abre e fecha seu próprio navegador |
| Layout variando com o tamanho da tela | Fixei a janela em 1366x768 |
| Locators frágeis | Priorizei id e atributos `data-test` |

---

## 4. Como apliquei Orientação a Objetos no projeto

| Pilar | Onde apliquei |
| --- | --- |
| **Encapsulamento** | Deixei os locators `private` dentro das Page Objects |
| **Herança** | `LoginPage extends BasePage` |
| **Abstração** | Fiz `BasePage` como classe `abstract`; o teste chama `login()` sem precisar saber quais cliques acontecem por trás |
| **Polimorfismo** | `LoginScreen` recebe um `AppiumDriver`, que pode ser `AndroidDriver` ou `IOSDriver` — mesmo código, duas plataformas |

Fiz questão de aplicar os quatro pilares de forma intencional, não decorativa — cada um resolve um problema real que eu já tinha enfrentado antes, mesmo que em contexto manual.

---

## 5. Testes Mobile — o que construí em `mobile/`

### Como entendi a arquitetura do Appium antes de automatizar

```
Teste Java ──HTTP──> Servidor Appium ──> Driver ──> Celular / Emulador
(cliente)            (Node.js :4723)     UiAutomator2 (Android)
                                         XCUITest (iOS)
```

### O que precisei saber sobre o Appium 2

- Os drivers são instalados separadamente: usei `appium driver install uiautomator2`
- Capabilities que não são padrão usam o prefixo `appium:`
- A ferramenta tem um sistema de plugins, que ainda não explorei neste projeto

### Capabilities que configurei

| Capability | Para quê usei |
| --- | --- |
| platformName | Definir Android ou iOS |
| automationName | UiAutomator2 ou XCUITest |
| deviceName / udid | Apontar qual dispositivo rodar |
| app | Caminho do .apk / .ipa |
| appPackage + appActivity | Abrir um app que já estava instalado (Android) |
| noReset | Manter os dados do app entre sessões de teste |

### Os tipos de app que considerei

| Tipo | O que é |
| --- | --- |
| Nativo | Feito especificamente para a plataforma — foi o que testei |
| Web mobile | Site rodando no navegador do celular |
| Híbrido | App com WebView; exige troca de contexto com `driver.context(...)` |

### Desafios que já sabia que existiam nesse tipo de teste

Fragmentação de aparelhos e versões, permissões do sistema, interrupções (ligação, notificação), rede instável, rotação de tela, teclado cobrindo campos, app indo para segundo plano. Deixei isso documentado porque é exatamente esse tipo de risco que costumo mapear antes de validar qualquer processo — aqui, só troquei o processo administrativo por um app.

---

## 6. Anotações do JUnit 5 que usei

| Anotação | Função |
| --- | --- |
| `@Test` | Marca um método como teste |
| `@BeforeAll` | Roda uma vez antes de todos os testes (método precisa ser `static`) |
| `@BeforeEach` | Roda antes de cada teste individualmente |
| `@AfterEach` | Roda depois de cada teste |
| `@DisplayName` | Dá um nome legível ao teste no relatório |
| `@Tag` | Uso para agrupar testes (api, web, mobile) |
| `@ParameterizedTest` | Permite rodar o mesmo teste com vários conjuntos de dados |
| `@ValueSource` / `@CsvSource` | Fornecem os dados usados no teste parametrizado |

---

## 7. Técnicas de teste que apliquei de propósito

| Técnica | Onde usei |
| --- | --- |
| Partição de equivalência | No login inválido: escolhi um representante de cada tipo de erro, em vez de testar tudo |
| Cenários negativos | 404 na API; erros de login na Web |
| Data-driven | `@CsvSource` e `@ValueSource` |
| Teste de contrato | JSON Schema na API |
| Padrão AAA (Arrange, Act, Assert) | Estruturei assim os testes Web |

---

## 8. BDD e CI — o que já fiz e o que ainda vou conectar

- **BDD:** escrevi cenários em Gherkin (`features/login.feature`) descrevendo o comportamento em linguagem de negócio — a ideia é que qualquer pessoa, mesmo sem programar, consiga ler e validar se o cenário faz sentido. Ainda não conectei isso a um runner do Cucumber (está nos meus próximos passos, documentados no README).
- **CI:** configurei o GitHub Actions (`.github/workflows/tests.yml`) para rodar meus testes a cada push e guardar os relatórios — assim consigo garantir que o projeto funciona num ambiente limpo, não só na minha máquina.
