# Versionamento de Microserviços e Aplicações Móveis

O versionamento é uma prática essencial no desenvolvimento de software para gerenciar diferentes versões de um produto ao longo do tempo. No caso de microserviços e aplicações móveis para Android e iOS, o versionamento permite acompanhar as mudanças, gerenciar dependências e facilitar a compatibilidade entre diferentes partes do sistema.

## Versionamento de Microserviços

Microserviços são os componentes independentes dentro de nossa arquitetura de aplicação distribuída. Cada microserviço é versionado de forma independente para permitir atualizações e melhorias contínuas sem afetar outros serviços.

### Estratégias Comuns:

- **Semantic Versioning (SemVer)**: Utiliza um esquema de versão `MAJOR.MINOR.PATCH`, onde:
  - `MAJOR` aumenta quando há mudanças incompatíveis na API (break change),
  - `MINOR` aumenta quando há adição de funcionalidades de forma compatível com versões anteriores,
  - `PATCH` aumenta quando há correções de bugs compatíveis com versões anteriores.

- **Git Tags**: Cada versão de um microserviço é marcada com uma tag no repositório Git para referência fácil.

- **Changelog**: Um registro de todas as mudanças significativas para cada versão é mantido para informar os usuários e desenvolvedores.

### Exemplo de Versionamento dos Microsserviços:

### Microserviço de Playlists:

Versão 2.0.0: Introdução de novos endpoints para controle de playlists.
Versão 1.1.0: Adicionado suporte para adição em massa de musicas.
Versão 1.0.1: Correção de bug no mecanismo de renovação de token.

## Versionamento do App Android

Para a aplicação Android, o versionamento é gerenciado no arquivo `build.gradle` com dois campos principais:

- `versionCode`: Um número inteiro usado pelo Google Play para determinar a versão da aplicação. Deve ser incrementado a cada lançamento.
- `versionName`: Uma string que representa a versão visível ao usuário, seguindo o esquema SemVer.
- A CI/CD já esta prepara para utilizar a keystore correta para gerar a versão de acordo com o ambiente

### Exemplo de Versionamento no `build.gradle`:

```gradle
android {
    ...
    defaultConfig {
        ...
        versionCode 3
        versionName "1.0.2"
        ...
    }
    ...
}
```

## Versionamento do App iOS
No desenvolvimento iOS, o versionamento é definido no arquivo Info.plist com duas chaves principais:

CFBundleVersion (Build Number): Um número que representa a iteração da compilação da aplicação. Incrementado a cada build.
CFBundleShortVersionString (Version): A versão da aplicação que segue o esquema SemVer e é exibida na App Store.
- A CI/CD já esta prepara para utilizar o certificado correto para gerar a versão de acordo com o ambiente de Produção e TestFlight

```
<key>CFBundleVersion</key>
<string>5</string>
<key>CFBundleShortVersionString</key>
<string>1.2.0</string>
```

### Boas Práticas
Mantenha a consistência no versionamento entre microserviços e aplicações móveis para facilitar o rastreamento.
Documente todas as mudanças de versão de forma clara para desenvolvedores e usuários.
Automatize o processo de incremento de versão sempre que possível para reduzir erros humanos.

