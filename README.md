# QA Automation Java

Este é meu projeto de automação de testes em Java, cobrindo as três camadas que mais aparecem no dia a dia de QA: **API**, **Web** e **Mobile**.

Construí ele para aplicar, em código, o que já faço há mais de 10 anos como Analista de Quality Gate — validar regras de negócio, mapear cenários de exceção e documentar critérios de aceite — agora traduzido para automação técnica. Comentei todo o código em português, explicando o porquê de cada decisão, e documentei a teoria por trás de cada parte em [`docs`](docs), para deixar claro que entendo o que escrevi, não só copiei um padrão pronto.

## Por que montei o projeto assim

Dividi em três camadas (API, Web, Mobile) porque é assim que penso estratégia de testes na prática: a maior parte das regras de negócio eu valido na API, onde o teste é mais rápido e mais estável; a interface web eu reservo para os fluxos críticos, como login e carrinho, que são os que realmente importam para o usuário; e o mobile entra como prova de que sei estender a mesma lógica de Page Object para um contexto diferente (Appium), mesmo sendo a camada mais cara de manter. Essa priorização segue a pirâmide de testes — documentei o raciocínio completo em [`docs/CONCEITOS.md`](docs/CONCEITOS.md).

## Tecnologias

| Camada | Ferramentas |
| --- | --- |
| Linguagem e build | Java 25 LTS, Maven |
| Execução dos testes | JUnit 5 (tags, testes parametrizados) |
| API | RestAssured, JSON Schema Validator |
| Web | Selenium WebDriver 4, Page Object Model, esperas explícitas |
| Mobile | Appium 2 (java-client), UiAutomator2, Page Factory para Android e iOS |
| BDD | Cenários em Gherkin |
| CI | GitHub Actions |

## Estrutura do projeto

```
qa-automation-java
├── pom.xml                         → configuração do Maven e dependências
├── .github/workflows/tests.yml     → pipeline que roda meus testes no GitHub
├── apps/                           → onde fica o .apk do teste mobile
├── docs/
│   ├── CONCEITOS.md                → a teoria por trás de cada decisão que tomei
│   └── INSTALACAO.md               → como rodar o projeto, passo a passo
└── src/test
    ├── java/com/qa/automation
    │   ├── api/
    │   │   └── PostsApiTest.java   → GET, POST, PUT, DELETE, contrato, negativos
    │   ├── web/
    │   │   ├── LoginWebTest.java   → testes de login e carrinho
    │   │   └── pages/              → minhas Page Objects
    │   │       ├── BasePage.java
    │   │       ├── LoginPage.java
    │   │       └── ProductsPage.java
    │   └── mobile/
    │       ├── LoginMobileTest.java → teste Appium no Android
    │       └── pages/
    │           └── LoginScreen.java → Page Object multiplataforma (Android + iOS)
    └── resources
        ├── schemas/post-schema.json → contrato da API que eu validei
        └── features/login.feature   → cenários que escrevi em BDD
```

## Sistemas que testei

Usei sistemas públicos feitos para prática de QA, para poder focar na qualidade da automação sem depender de dados sigilosos de trabalho:

| Camada | Sistema | Por que escolhi |
| --- | --- | --- |
| API | [JSONPlaceholder](https://jsonplaceholder.typicode.com) | API pública gratuita, sem autenticação, ideal para validar CRUD completo e contrato |
| Web | [Sauce Demo](https://www.saucedemo.com) | Loja de demonstração feita para automação, já vem com usuário bloqueado de propósito para eu testar cenário de erro |
| Mobile | [My Demo App](https://github.com/saucelabs/my-demo-app-android) | App Android de demonstração da própria Sauce Labs |

## O que automatizei

**API (`PostsApiTest`)**

- Consulta de post por id, validando campos e tempo de resposta
- Validação do contrato da resposta com JSON Schema — se o back-end mudar o formato de resposta, meu teste pega isso antes de virar incidente em produção
- Listagem de todos os posts
- Filtro de posts por usuário (query param)
- Criação, atualização e exclusão de post (ciclo CRUD completo)
- Cenário negativo: busca de post inexistente retornando 404, como teste parametrizado
- Encadeamento de chamadas: busco um post e, com o id retornado, busco os comentários dele

**Web (`LoginWebTest`)**

- Login com sucesso levando à tela de produtos
- Adição de produto atualizando o contador do carrinho
- Login inválido em 4 situações diferentes (senha errada, usuário bloqueado, usuário vazio, senha vazia), como teste parametrizado — não quis testar só o caminho feliz

**Mobile (`LoginMobileTest`)**

- Login no app Android (estrutura pronta; para rodar de fato exige um ambiente Appium configurado)

## Como eu rodo isso

Pré-requisitos: Java 25+ e Chrome. Deixei o passo a passo completo em [docs/INSTALACAO.md](docs/INSTALACAO.md).

**Pelo VS Code:** abro a pasta do projeto, clico no ícone de Testing (béquer) e rodo a classe que eu quiser.

**Pelo terminal (com Maven instalado):**

```bash
# API + Web (padrão)
mvn test

# Somente API
mvn test -Dgroups=api

# Somente Web, vendo o navegador abrir
mvn test -Dgroups=web -Dheadless=false

# Mobile (precisa do Appium rodando + emulador aberto)
mvn test -Dgroups=mobile -Dapp=C:/caminho/app.apk
```

## Decisões técnicas que fiz questão de aplicar

- **Page Object Model**, com uma classe base e herança, para não repetir locators em vários testes
- **Esperas explícitas** (`WebDriverWait`) em vez de `Thread.sleep` — evito testes instáveis (flaky) por esperas mal calculadas
- **Testes independentes**: cada um abre e fecha a própria sessão, sem depender da ordem de execução
- **Caminho feliz e cenários negativos** sempre juntos, com testes parametrizados (data-driven) para não repetir lógica
- **Teste de contrato** da API com JSON Schema, não só validação de campo por campo
- **Tags** no JUnit, para eu poder rodar só a camada que preciso naquele momento
- **Pipeline de CI** no GitHub Actions, rodando os testes a cada push
- **Page Object mobile multiplataforma**: o mesmo código atende Android e iOS, usando polimorfismo

## O que pretendo evoluir

- Executar os cenários Gherkin de fato com Cucumber (hoje estão escritos, mas ainda não conectados a um runner)
- Relatórios visuais com Allure
- Execução paralela e em device farm (BrowserStack / Sauce Labs)
- Separar variáveis de ambiente (dev, homologação) em arquivo de configuração próprio
