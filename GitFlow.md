GitFlow é um modelo de ramificação para Git, que utilizamos no SpotMusic. Ele define um conjunto estrito de regras para criação, nomeação e merge de branches, que ajudam no gerenciamento de projetos de software, especialmente quando envolve um cronograma de lançamentos.

## Branches Principais

O GitFlow utiliza duas branches principais que existem durante todo o ciclo de vida do projeto:

- `main`: Contém o histórico de lançamento. Cada commit na branch `main` é uma nova versão de produção.
- `develop`: Serve como uma branch de integração para features. É a base para o desenvolvimento de novas funcionalidades.

## Branches de Suporte

Além das branches principais, o GitFlow utiliza vários tipos de branches de suporte:

- `feature`: Branches usadas para desenvolver novas funcionalidades. São criadas a partir da `develop` e devem ser mergeadas de volta para a `develop`.

```
git checkout -b feature/nova-funcionalidade develop
```

- `release`: Branches que preparam um novo lançamento de produção. Elas permitem ajustes finais e preparação para o lançamento. São criadas a partir da `develop` e mergeadas na `main` e `develop`. Quando uma `release` branch é criada, uma tag correspondente à versão do lançamento também é criada.

```
git checkout -b release/1.0.0 develop
```

Após finalizar os ajustes e testes na branch de release

```
git tag -a 1.0.0 -m "Release 1.0.0"
```

- `hotfix`: Branches usadas para correções rápidas em produção. São criadas a partir da `main` e devem ser mergeadas na `main` e `develop`.

```
git checkout -b hotfix/correcao-urgente main
```

## Fluxo de Trabalho

1. **Desenvolvimento de Funcionalidades**: Inicie uma `feature` branch a partir da `develop` e faça o merge de volta na `develop` quando a funcionalidade estiver completa.

2. **Preparação de Lançamento**: Quando as funcionalidades para a próxima versão estiverem prontas na `develop`, crie uma `release` branch. Faça ajustes de última hora nesta branch. Crie uma tag para marcar a versão do lançamento.

3. **Lançamento**: Quando a `release` branch estiver pronta para se tornar uma versão de produção, faça o merge na `main` e marque com uma tag de versão. Também faça o merge de volta na `develop` para incluir quaisquer ajustes feitos.

4. **Correção de Produção**: Se um problema crítico for encontrado na `main`, crie uma `hotfix` branch para corrigi-lo, faça o merge na `main`, atualize a versão e crie uma tag. Faça o merge de volta na `develop` também.

## Vantagens do GitFlow

- Estrutura clara e definida para o gerenciamento de branches.
- Suporte para desenvolvimento paralelo de funcionalidades.
- Facilita o gerenciamento de lançamentos com a criação de tags para cada versão.
- Isola correções de emergência em produção.

## Atenção

- Requer disciplina e entendimento do modelo por parte da equipe.
