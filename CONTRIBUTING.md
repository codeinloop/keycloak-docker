# Guia de Contribuição

Obrigado por considerar contribuir com este projeto!

## Como Contribuir

### 1. Reportar Bugs

Se encontrou um bug, por favor abra uma issue com:

- **Título claro**: Descreva o problema em poucas palavras
- **Descrição detalhada**: O que aconteceu vs o que deveria acontecer
- **Passos para reproduzir**: Como replicar o erro
- **Ambiente**: Versões do Docker, OS, etc.
- **Logs**: Se possível, inclua logs relevantes

Exemplo:
```
Título: Keycloak não conecta ao MariaDB 10.11

Descrição: Ao seguir o Quick Start, o container falha ao conectar no banco

Passos:
1. Configurei stack.env conforme documentação
2. Criei o banco com os comandos SQL fornecidos
3. Executei docker compose up -d
4. Container para com erro de conexão

Ambiente:
- Docker: 24.0.5
- MariaDB: 10.11
- OS: Ubuntu 22.04

Logs:
[container output aqui]
```

### 2. Sugerir Melhorias

Tem uma ideia para melhorar o projeto? Abra uma issue com:

- **Contexto**: Por que esta melhoria é importante?
- **Solução proposta**: Como você imagina isso funcionando?
- **Alternativas**: Já considerou outras abordagens?
- **Exemplos**: Outros projetos que fazem algo similar?

### 3. Contribuir com Código

#### Processo

1. **Fork** o repositório
2. **Clone** seu fork:
   ```bash
   git clone git@gitlab.com:seu-usuario/keycloak-docker.git
   cd keycloak-docker
   ```

3. **Crie uma branch** descritiva:
   ```bash
   git checkout -b feature/adicionar-suporte-postgres
   # ou
   git checkout -b fix/corrigir-erro-conexao
   # ou
   git checkout -b docs/melhorar-troubleshooting
   ```

4. **Faça suas alterações**
   - Mantenha commits pequenos e focados
   - Use mensagens de commit claras

5. **Teste suas mudanças**
   ```bash
   # Teste se sobe corretamente
   docker compose up -d
   
   # Verifique logs
   docker compose logs -f
   
   # Teste funcionalidades afetadas
   ```

6. **Commit com mensagem descritiva**
   ```bash
   git add .
   git commit -m "feat: adiciona suporte para PostgreSQL"
   ```

7. **Push para seu fork**
   ```bash
   git push origin feature/adicionar-suporte-postgres
   ```

8. **Abra um merge request**
   - Descreva o que mudou e por quê
   - Referencie issues relacionadas
   - Adicione screenshots se relevante

#### Padrão de Commits

Seguimos o padrão [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Apenas documentação
- `style:` Formatação, sem mudança de código
- `refactor:` Refatoração sem adicionar features
- `test:` Adicionar ou corrigir testes
- `chore:` Tarefas de manutenção

Exemplos:
```
feat: adiciona suporte para PostgreSQL
fix: corrige timeout de conexão com banco
docs: melhora seção de troubleshooting
chore: atualiza versão do Keycloak para 27.0.0
```

### 4. Melhorar Documentação

Documentação é tão importante quanto código! Você pode:

- Corrigir erros de digitação
- Clarificar instruções confusas
- Adicionar exemplos
- Traduzir para outros idiomas
- Melhorar formatação

Para mudanças na documentação:
```bash
git checkout -b docs/clarificar-configuracao-ssl
# Edite README.md ou outros docs
git commit -m "docs: clarifica configuração de SSL no Nginx"
git push origin docs/clarificar-configuracao-ssl
```

### 5. Compartilhar Casos de Uso

Usou este projeto de forma interessante? Compartilhe!

- Abra uma issue "Show and Tell"
- Descreva seu caso de uso
- Compartilhe aprendizados
- Ajude outros com problemas similares

## Diretrizes de Código

### Docker Compose

- Use formatação YAML consistente (2 espaços)
- Comente configurações não óbvias
- Mantenha compatibilidade com Docker Compose 2.0+

### Documentação

- Use Markdown corretamente
- Inclua exemplos práticos
- Seja claro e conciso
- Considere iniciantes

### Variáveis de Ambiente

- Sempre documente novas variáveis
- Use valores de exemplo seguros
- Atualize `stack.env.example`
- Adicione à tabela de variáveis no README

## Revisão de merge requests

Ao revisar merge requests, consideramos:

1. **Funcionalidade**: Resolve o problema proposto?
2. **Qualidade**: Código limpo e bem documentado?
3. **Testes**: Foi testado adequadamente?
4. **Documentação**: README atualizado se necessário?
5. **Compatibilidade**: Não quebra funcionalidades existentes?

## Código de Conduta

### Nossos Valores

- **Respeito**: Trate todos com cortesia
- **Colaboração**: Trabalhamos juntos
- **Inclusão**: Todos são bem-vindos
- **Aprendizado**: Errar faz parte do processo

### Comportamento Esperado

- Seja respeitoso e profissional
- Dê e receba feedback construtivo
- Foque no problema, não na pessoa
- Ajude novatos e compartilhe conhecimento
- Aceite diferentes pontos de vista

### Comportamento Inaceitável

- Linguagem ofensiva ou discriminatória
- Assédio de qualquer tipo
- Ataques pessoais
- Divulgação de informação privada
- Conduta não profissional

## Dúvidas?

- E-mail: [contato@codeinloop.com.br](mailto:contato@codeinloop.com.br)
- Abra uma issue com o label `question`
- Blog: [codeinloop.com.br](https://codeinloop.com.br)

## Reconhecimento

Contribuidores serão creditados em:
- Lista de contribuidores no GitLab
- Seção de agradecimentos em releases
- Menções em artigos relacionados

---

Obrigado por contribuir! Cada contribuição, por menor que seja, faz diferença.
