# Pasta apps

Aqui é onde eu coloco o arquivo `.apk` do aplicativo que uso no teste mobile.

Usei o **My Demo App** da Sauce Labs como app de exemplo, disponível na página de releases do repositório [saucelabs/my-demo-app-android](https://github.com/saucelabs/my-demo-app-android/releases) — escolhi ele porque é mantido oficialmente pela Sauce Labs para prática de automação, então não corro o risco de testar contra um app instável ou fora do ar.

Salvo como `apps/mda-android.apk`, ou informo outro caminho na hora de rodar:

```bash
mvn test -Dgroups=mobile -Dapp=C:/caminho/para/app.apk
```

Deixei os arquivos `.apk` e `.ipa` no `.gitignore` de propósito, para não subirem ao GitHub — são arquivos grandes e não fazem sentido versionados junto com o código.
