## Convenções de Commit para SpotMusic

As convenções de commit são essenciais para manter um histórico de código claro e compreensível. Elas facilitam a leitura do log de commits e a identificação de mudanças específicas. A seguir, apresentamos as convenções de commit adotadas pela equipe SpotMusic.

## Estrutura do Commit

Cada mensagem de commit deve ser clara e seguir a seguinte estrutura:

```
<tipo>(<escopo>): <assunto>

<corpo>

<rodapé>
```

### Tipo

O tipo indica o tipo de mudança que você está submetendo. Tipos comuns incluem:

- `feat`: Uma nova funcionalidade.
- `fix`: Uma correção de bug.
- `docs`: Alterações na documentação.
- `style`: Mudanças que não afetam o significado do código (espaços, formatação, etc.).
- `refactor`: Uma alteração de código que não corrige um bug nem adiciona uma funcionalidade.
- `test`: Adicionando ou corrigindo testes.
- `chore`: Atualizações de tarefas e arquivos de configuração, não relacionadas a produção ou testes.

### Escopo

O escopo é opcional e refere-se ao contexto da mudança, como o nome do módulo ou componente.

### Assunto

O assunto contém uma descrição sucinta da mudança:

- Use o imperativo presente: "change" e não "changed" nem "changes".
- Não capitalize a primeira letra.
- Não adicione ponto final no final.
- Escreva as mensagens em inglês (Principalmente por conta da documentação oficial das linguagens de programação, bibliotecas e frameworks utilizadas são escritas em inglês. Manter os commits nesse idioma ajuda a alinhar o código e a documentação associada, facilitando a referência e o suporte)

### Corpo

O corpo é opcional e fornece uma descrição mais detalhada das mudanças. Use-o para explicar o "porquê" das mudanças, contrastando com o "o que" no assunto.

### Rodapé

O rodapé é opcional e é usado para referenciar IDs de issues que este commit fecha.

## Exemplos

```
feat(player): add shuffle functionality

- Users can now shuffle their playlists with a single click.
- Shuffle state is preserved between sessions.

Closes #123
```

```
fix(api): resolve memory leak in music upload

The memory leak was caused by not properly releasing the file handle after an upload was completed.

Refs #456
```

## Boas Práticas

- Faça commits pequenos e focados para facilitar a revisão e potenciais reverts.
- Escreva mensagens de commit que sejam autoexplicativas para qualquer membro da equipe entender o contexto e a razão da mudança.
- Evite mensagens genéricas como "fix bug" ou "make changes". Seja específico.

Seguindo estas convenções, ajudamos a manter nosso repositório organizado e nosso histórico de commits valioso para todos os colaboradores.
