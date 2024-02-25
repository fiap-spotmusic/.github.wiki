Pull Requests (PRs) são uma parte fundamental do fluxo de trabalho de desenvolvimento colaborativo. Para garantir a qualidade e a consistência do código, todos os PRs devem atender aos seguintes requisitos:

### 1. Nome do Pull Request

O título do PR deve ser claro e refletir as mudanças que estão sendo propostas. Utilize o seguinte formato:

```
<tipo>(<escopo>): Breve descrição
```

### 2. Descrição Detalhada

Inclua uma descrição detalhada do que o PR pretende alcançar. Explique o contexto e a razão das mudanças. Se aplicável, inclua:

- O problema que está sendo resolvido.
- A solução proposta.
- Outras alternativas consideradas.

### 3. Referência a Issues

Se o PR estiver relacionado a uma issue existente, inclua uma referência a ela usando o número da issue. Por exemplo:

```
#123
```

### 4. Testes

Certifique-se de que todos os novos códigos ou alterações tenham testes correspondentes que verifiquem a funcionalidade e corrijam qualquer regressão.

### 5. Documentação

Atualize a documentação para refletir quaisquer novas funcionalidades ou mudanças na API. Se o PR incluir mudanças visíveis para o usuário, atualize os manuais ou guias do usuário conforme necessário.

### 6. Revisão de Código

Solicite revisões de código de pelo menos um membro da equipe. Não faça merge do seu próprio PR sem uma revisão aprovada.

### 7. Conflitos Resolvidos

Antes de solicitar a revisão, certifique-se de que o seu PR esteja atualizado com a branch base e que todos os conflitos tenham sido resolvidos.

### 8. CI Passing

Todos os PRs devem passar com sucesso por todas as verificações de integração contínua (CI) antes de serem considerados para merge.

### 9. Conformidade com as Convenções

As mudanças propostas devem estar em conformidade com as convenções de codificação e as diretrizes de estilo do projeto.

## Considerações

Ao seguir estes requisitos, você ajuda a manter a qualidade e a integridade do código da SpotMusic. PRs que não atendem a estes critérios podem ser solicitados para revisão e melhoria antes do merge.