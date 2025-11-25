# Keycloak com Docker - Material de Estudo

> 📚 Material educacional sobre implementação de autenticação centralizada com Keycloak usando Docker e MariaDB.

Sistema de autenticação e autorização (SSO - Single Sign-On) usando Keycloak, preparado para rodar em produção com proxy reverso SSL e banco de dados externo.

## 📖 Sobre este Projeto

Este repositório foi criado como material de estudo para demonstrar uma implementação real e production-ready do Keycloak. Ideal para:

- Aprender sobre autenticação centralizada (SSO)
- Entender configuração do Keycloak em containers
- Implementar segurança com proxy reverso
- Gerenciar variáveis de ambiente sensíveis
- Arquitetura de microsserviços com autenticação

## 🎯 O que é Keycloak?

**Keycloak** é uma solução open-source de gerenciamento de identidade e acesso (IAM) que fornece:

- **Single Sign-On (SSO)**: Login único para múltiplas aplicações
- **Identity Brokering**: Integração com provedores externos (Google, GitHub, etc.)
- **User Federation**: Sincronização com LDAP/Active Directory
- **Padrões modernos**: OAuth 2.0, OpenID Connect, SAML 2.0
- **Interface administrativa**: Gerenciamento completo de usuários, roles e permissões

## 📋 Pré-requisitos

Antes de começar, você precisa ter instalado:

- **Docker** 20.10+ ([Instalar Docker](https://docs.docker.com/get-docker/))
- **Docker Compose** 2.0+ ([Instalar Compose](https://docs.docker.com/compose/install/))
- **MariaDB ou MySQL** 8.0+ (pode ser em outro servidor)
- **Proxy reverso com SSL** (Nginx, Traefik, Caddy, etc.)

### Por que cada tecnologia?

- **Docker**: Facilita deployment e garante consistência entre ambientes
- **Docker Compose**: Simplifica orquestração de containers
- **MariaDB/MySQL**: Persistência de dados (usuários, sessões, configurações)
- **Proxy SSL**: Segurança com HTTPS e isolamento do Keycloak

## 🚀 Quick Start

### 1. Clone o Repositório

```bash
git clone git@gitlab.com:codeinloop/keycloak-docker.git
cd keycloak-docker
```

### 2. Configure as Variáveis de Ambiente

Copie o arquivo de exemplo:

```bash
cp stack.env.example stack.env
```

Edite `stack.env` com suas configurações reais:

```bash
# Admin do Keycloak - use credenciais fortes!
KC_BOOTSTRAP_ADMIN_USERNAME=admin
KC_BOOTSTRAP_ADMIN_PASSWORD=SuaSenhaSegura123!@#

# Configuração do Banco de Dados
KC_DB_USERNAME=keycloak_user
KC_DB_PASSWORD=SenhaDoBanco456!@#
KC_DB_URL_HOST=192.168.1.100  # IP do servidor MariaDB
KC_DB_DATABASE=keycloak_db

# Hostname público (com HTTPS)
KC_HOSTNAME=https://sso.seudominio.com
```

### 3. Prepare o Banco de Dados

No seu servidor MariaDB/MySQL, execute:

```sql
-- Criar o banco de dados com encoding correto
CREATE DATABASE keycloak_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Criar usuário e conceder permissões
CREATE USER 'keycloak_user'@'%' IDENTIFIED BY 'SenhaDoBanco456!@#';
GRANT ALL PRIVILEGES ON keycloak_db.* TO 'keycloak_user'@'%';
FLUSH PRIVILEGES;
```

**💡 Dica**: O charset `utf8mb4` é importante para suportar todos os caracteres Unicode, incluindo emojis.

### 4. Configure seu Proxy SSL

O Keycloak roda na porta `7070` (HTTP) e **deve** ficar atrás de um proxy com SSL.

#### Exemplo com Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name sso.seudominio.com;

    # Certificados SSL (use Let's Encrypt)
    ssl_certificate /etc/letsencrypt/live/seudominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/seudominio.com/privkey.pem;

    # Configurações SSL recomendadas
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://localhost:7070;
        
        # Headers essenciais para o Keycloak
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        
        # Timeouts para sessões longas
        proxy_connect_timeout 300s;
        proxy_send_timeout 300s;
        proxy_read_timeout 300s;
    }
}
```

#### Exemplo com Traefik (labels no docker-compose)

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.keycloak.rule=Host(`sso.seudominio.com`)"
  - "traefik.http.routers.keycloak.entrypoints=websecure"
  - "traefik.http.routers.keycloak.tls.certresolver=letsencrypt"
  - "traefik.http.services.keycloak.loadbalancer.server.port=7070"
```

### 5. Inicie o Keycloak

```bash
# Subir o container em background
docker compose up -d

# Verificar se iniciou corretamente
docker compose ps

# Acompanhar os logs
docker compose logs -f keycloak
```

**Aguarde cerca de 30-60 segundos** para o Keycloak inicializar completamente.

### 6. Acesse o Console Administrativo

Abra seu navegador em: `https://sso.seudominio.com`

- **Usuário**: Valor de `KC_BOOTSTRAP_ADMIN_USERNAME`
- **Senha**: Valor de `KC_BOOTSTRAP_ADMIN_PASSWORD`

## ⚙️ Configuração Detalhada

### Estrutura de Arquivos

```
keycloak-docker/
├── docker-compose.yaml    # Orquestração do container
├── stack.env             # Variáveis de ambiente (NUNCA commitar!)
├── stack.env.example     # Template de configuração
├── .gitignore           # Ignora arquivos sensíveis
└── README.md            # Esta documentação
```

### Variáveis de Ambiente Explicadas

| Variável | Descrição | Valor Padrão | Obrigatório |
|----------|-----------|--------------|-------------|
| `KC_BOOTSTRAP_ADMIN_USERNAME` | Usuário administrador inicial | `admin` | ✅ |
| `KC_BOOTSTRAP_ADMIN_PASSWORD` | Senha do admin (use senha forte!) | - | ✅ |
| `KC_DB` | Tipo do banco de dados | `mariadb` | ✅ |
| `KC_DB_USERNAME` | Usuário do banco | - | ✅ |
| `KC_DB_PASSWORD` | Senha do banco | - | ✅ |
| `KC_DB_URL_HOST` | Host/IP do banco | - | ✅ |
| `KC_DB_URL_PORT` | Porta do banco | `3306` | ❌ |
| `KC_DB_DATABASE` | Nome do banco | - | ✅ |
| `KC_PROXY_HEADERS` | Headers do proxy | `xforwarded` | ✅ |
| `KC_HOSTNAME` | URL pública (com HTTPS) | - | ✅ |
| `KC_CACHE` | Tipo de cache | `local` | ❌ |

### Comandos Docker do Keycloak

O Keycloak inicia com estas configurações:

```yaml
command:
  - start                          # Inicia em modo produção
  - --cache=local                  # Cache local (sem clustering)
  - --http-enabled=true            # Habilita HTTP (proxy faz SSL)
  - --proxy-headers=xforwarded     # Lê headers do proxy
  - --spi-theme-cache-themes=true  # Cache de temas
  - --spi-theme-cache-templates=true # Cache de templates
```

**Por que HTTP se queremos HTTPS?**
- O proxy reverso faz a terminação SSL
- Keycloak roda HTTP internamente (mais rápido)
- Usuários acessam via HTTPS no proxy

## 🔧 Comandos Úteis

### Gerenciamento do Container

```bash
# Iniciar
docker compose up -d

# Parar (mantém dados)
docker compose stop

# Parar e remover (mantém dados no banco)
docker compose down

# Reiniciar
docker compose restart keycloak

# Ver logs em tempo real
docker compose logs -f keycloak

# Ver últimas 100 linhas de log
docker compose logs --tail=100 keycloak

# Ver status
docker compose ps

# Entrar no container (debug)
docker compose exec keycloak bash
```

### Atualização do Keycloak

```bash
# Baixar nova versão
docker compose pull keycloak

# Recriar container
docker compose up -d --force-recreate keycloak
```

### Backup e Restore

```bash
# Backup do banco de dados
mysqldump -u keycloak_user -p keycloak_db > backup_$(date +%Y%m%d_%H%M%S).sql

# Restaurar backup
mysql -u keycloak_user -p keycloak_db < backup_20241125_140000.sql
```

**⚠️ Importante**: Faça backups regulares antes de atualizações!

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────┐
│           Internet/Usuários             │
└──────────────────┬──────────────────────┘
                   │ HTTPS (443)
                   ▼
┌─────────────────────────────────────────┐
│         Proxy Reverso (Nginx)           │
│   - Terminação SSL/TLS                  │
│   - Headers X-Forwarded-*               │
└──────────────────┬──────────────────────┘
                   │ HTTP (7070)
                   ▼
┌─────────────────────────────────────────┐
│      Container Keycloak (Docker)        │
│   - Porta interna: 8080                 │
│   - Porta exposta: 7070                 │
│   - Modo: production                    │
└──────────────────┬──────────────────────┘
                   │ TCP (3306)
                   ▼
┌─────────────────────────────────────────┐
│      MariaDB/MySQL (Externo)            │
│   - Persistência de dados               │
│   - Usuários, sessões, configs          │
└─────────────────────────────────────────┘
```

### Por que esta Arquitetura?

1. **Proxy reverso separado**: Permite SSL, balanceamento, rate limiting
2. **Container isolado**: Facilita updates e rollbacks
3. **Banco externo**: Permite backups, replicação e clustering
4. **Cache local**: Suficiente para instâncias únicas

## 🔐 Segurança

### ✅ Boas Práticas Implementadas

- **SSL/TLS obrigatório** via proxy reverso
- **Credenciais em arquivo não versionado** (`stack.env` no `.gitignore`)
- **Cache local** (sem exposição de portas de clustering)
- **Banco de dados externo** com autenticação
- **Restart automático** do container

### ⚠️ Checklist de Segurança

Antes de usar em produção:

- [ ] Alterar `KC_BOOTSTRAP_ADMIN_PASSWORD` para senha forte (mín. 16 chars)
- [ ] Alterar `KC_DB_PASSWORD` para senha forte
- [ ] Configurar SSL com certificado válido (Let's Encrypt)
- [ ] Configurar firewall (permitir apenas 443 e 7070 localhost)
- [ ] Habilitar autenticação de dois fatores (2FA) para admins
- [ ] Configurar backup automatizado do banco
- [ ] Revisar políticas de senha no Keycloak
- [ ] Configurar rate limiting no proxy
- [ ] Monitorar logs de acesso
- [ ] Atualizar Keycloak regularmente

## 🐛 Troubleshooting

### Keycloak não inicia

**Sintomas**: Container para logo após iniciar

```bash
# Ver logs detalhados
docker compose logs keycloak

# Verificar se há erro de conexão com banco
docker compose logs keycloak | grep -i error
```

**Soluções comuns**:
1. Verificar se MariaDB está acessível: `telnet DB_HOST 3306`
2. Validar credenciais do banco no `stack.env`
3. Verificar se o banco foi criado corretamente
4. Conferir se há espaço em disco

### Erro de conexão ao banco

```bash
# Testar conexão manualmente do container
docker run --rm -it mariadb:latest mysql \
  -h SEU_DB_HOST \
  -u keycloak_user \
  -p \
  keycloak_db
```

### Erro "Invalid redirect URI"

**Causa**: Cliente OAuth/OIDC configurado com URL errada

**Solução**:
1. Acesse Admin Console → Clients
2. Selecione o cliente
3. Adicione a URL correta em "Valid Redirect URIs"
4. Formato: `https://seuapp.com/*`

### Página não carrega (timeout)

**Possíveis causas**:
1. Proxy não está redirecionando corretamente
2. Headers `X-Forwarded-*` não estão sendo enviados
3. `KC_HOSTNAME` está incorreto

**Debug**:
```bash
# Testar acesso direto ao Keycloak
curl http://localhost:7070

# Ver headers que o proxy está enviando
docker compose logs keycloak | grep -i forward
```

### Limpar dados e recomeçar

```sql
-- No servidor MariaDB
DROP DATABASE keycloak_db;
CREATE DATABASE keycloak_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

```bash
# Reiniciar container
docker compose down
docker compose up -d
```

## 📚 Primeiros Passos no Keycloak

### 1. Criar um Realm

Realms são "espaços" isolados no Keycloak. Crie um para sua aplicação:

1. Admin Console → Dropdown (Master) → Create Realm
2. Nome: `minha-aplicacao`
3. Enabled: ON
4. Save

### 2. Criar um Cliente (Aplicação)

1. Realm → Clients → Create client
2. Client ID: `meu-app`
3. Client Protocol: `openid-connect`
4. Next → Configurar:
   - Client authentication: ON (para apps backend)
   - Valid redirect URIs: `https://meuapp.com/*`
5. Save

### 3. Criar um Usuário

1. Realm → Users → Add user
2. Username: `teste@email.com`
3. Email: `teste@email.com`
4. First name / Last name
5. Save → Credentials tab
6. Set password → Temporary: OFF
7. Save

### 4. Testar Autenticação

Você pode usar ferramentas como:
- [Keycloak Admin CLI](https://www.keycloak.org/docs/latest/server_admin/#admin-cli)
- [Postman](https://www.postman.com/)
- Bibliotecas: `keycloak-js`, `passport-keycloak`, etc.

Endpoint de autorização:
```
https://sso.seudominio.com/realms/minha-aplicacao/protocol/openid-connect/auth
```

## 🤝 Como Contribuir

Este é um projeto educacional e contribuições são bem-vindas!

### Formas de Contribuir

1. **Reportar bugs**: Abra uma issue descrevendo o problema
2. **Sugerir melhorias**: Compartilhe ideias de features ou documentação
3. **Corrigir erros**: Envie PRs com correções
4. **Melhorar docs**: Ajude a deixar a documentação mais clara
5. **Compartilhar casos de uso**: Conte como você está usando

### Processo de Contribuição

1. Fork este repositório
2. Crie uma branch: `git checkout -b feature/minha-contribuicao`
3. Faça suas alterações
4. Commit: `git commit -m "Descrição clara da mudança"`
5. Push: `git push origin feature/minha-contribuicao`
6. Abra um Pull Request explicando suas mudanças

### Diretrizes

- Mantenha o código simples e bem documentado
- Teste suas alterações antes de enviar
- Siga o estilo de código existente
- Atualize a documentação se necessário
- Uma mudança por PR (facilita review)

## 📖 Recursos para Aprendizado

### Documentação Oficial

- [Keycloak Documentation](https://www.keycloak.org/documentation)
- [Server Configuration](https://www.keycloak.org/server/configuration)
- [Database Guide](https://www.keycloak.org/server/db)
- [Containers Guide](https://www.keycloak.org/server/containers)

### Tutoriais Recomendados

- [Getting Started Guide](https://www.keycloak.org/guides#getting-started)
- [Securing Applications](https://www.keycloak.org/guides#securing-apps)
- [Server Administration](https://www.keycloak.org/guides#server)

### Conceitos Importantes

- **OAuth 2.0**: Protocolo de autorização
- **OpenID Connect**: Camada de identidade sobre OAuth 2.0
- **JWT**: JSON Web Tokens para autenticação stateless
- **SAML**: Protocolo alternativo (legacy)
- **Identity Provider (IdP)**: Provedor de identidade (Keycloak é um IdP)
- **Service Provider (SP)**: Sua aplicação que confia no IdP

## 📝 Versões e Compatibilidade

- **Keycloak**: 26.4.5 (latest no momento da criação)
- **MariaDB**: 10.x ou MySQL 8.x
- **Docker**: 20.10+
- **Docker Compose**: 2.0+

## 📄 Licença

Este projeto é de código aberto e está disponível sob a licença MIT.

```
MIT License

Copyright (c) 2025 CodeInLoop

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

## 🎓 Sobre o CodeInLoop

Este material foi criado pelo **CodeInLoop**, uma iniciativa educacional focada em compartilhar conhecimento sobre desenvolvimento de software, DevOps e boas práticas.

### Links Úteis

- 🌐 Website: [codeinloop.com](https://codeinloop.com)
- 📧 Email: contato@codeinloop.com
- 💬 Discord: [Comunidade CodeInLoop](#)

---

## ❓ FAQ

### Posso usar em produção?

Sim! Esta configuração é production-ready, mas:
- Configure senhas fortes
- Use SSL com certificado válido
- Configure backups automáticos
- Monitore logs e métricas

### Preciso de clustering?

Para a maioria dos casos, uma instância é suficiente. Considere clustering se:
- Tem mais de 10.000 usuários ativos
- Precisa de alta disponibilidade (99.99%+)
- Tem picos de acesso muito grandes

### Quanto de recurso preciso?

Mínimo recomendado:
- **CPU**: 2 cores
- **RAM**: 2GB (Keycloak) + 1GB (MariaDB)
- **Disco**: 10GB

Para produção média:
- **CPU**: 4 cores
- **RAM**: 4GB (Keycloak) + 2GB (MariaDB)
- **Disco**: 50GB

### Como migrar usuários existentes?

Opções:
1. **Import de arquivo**: Export JSON de outro sistema
2. **User Federation**: LDAP/Active Directory
3. **API REST**: Script para importar via API
4. **Database**: Import direto no banco (não recomendado)

---

**Última Atualização**: Novembro 2025  
**Maintainer**: CodeInLoop Team  
**Status**: ✅ Ativo e mantido

Se este material foi útil, considere dar uma ⭐ no repositório!
