# 📖 Guia de Setup - TestSprite MCP

Este documento detalha o processo completo de configuração e execução dos testes automatizados usando TestSprite MCP.

## 📋 Índice

1. [Pré-requisitos](#pré-requisitos)
2. [Instalação do Projeto](#instalação-do-projeto)
3. [Configuração do TestSprite MCP](#configuração-do-testsprite-mcp)
4. [Executando os Testes](#executando-os-testes)
5. [Troubleshooting](#troubleshooting)

---

## 1. Pré-requisitos

### Software Necessário

```bash
# Node.js 18 ou superior
node --version  # v18.0.0+

# NPM 9 ou superior
npm --version   # v9.0.0+

# Git
git --version
```

### Ferramentas Recomendadas

- **VS Code** ou outro editor de código
- **Antigravity AI** (para acesso ao TestSprite MCP)
- **Navegador moderno** (Chrome, Firefox, Edge)

---

## 2. Instalação do Projeto

### Clone o Repositório

```bash
# Clone o projeto Vrumi
git clone https://github.com/felipemsilva93/vrumi.git
cd vrumi

# Ou se estiver testando outro projeto
cd seu-projeto
```

### Instale as Dependências

```bash
# Usando NPM
npm install

# Ou usando Yarn
yarn install

# Ou usando PNPM
pnpm install
```

### Configure as Variáveis de Ambiente

```bash
# Copie o arquivo de exemplo
cp .env.example .env

# Edite o arquivo .env com suas credenciais
```

**Variáveis necessárias para o Vrumi:**

```env
# Supabase
VITE_SUPABASE_URL=sua-url-supabase
VITE_SUPABASE_ANON_KEY=sua-chave-anonima

# Stripe (opcional para testes básicos)
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...

# Google Gemini (opcional)
VITE_GEMINI_API_KEY=sua-chave-gemini
```

---

## 3. Configuração do TestSprite MCP

### Acesso via Antigravity AI

O TestSprite MCP está disponível através do Antigravity AI. Certifique-se de que o servidor MCP está configurado.

**Arquivo de configuração** (`mcp_config.json`):

```json
{
  "mcpServers": {
    "TestSprite": {
      "command": "npx",
      "args": ["-y", "@testsprite/testsprite-mcp@latest"],
      "env": {}
    }
  }
}
```

### Verificar Instalação

```bash
# Verifique se o TestSprite MCP está disponível
# Através do Antigravity AI, você deve ver as tools disponíveis:
# - testsprite_bootstrap
# - testsprite_generate_frontend_test_plan
# - testsprite_generate_code_and_execute
# - testsprite_rerun_tests
```

---

## 4. Executando os Testes

### Passo 1: Iniciar o Servidor de Desenvolvimento

```bash
# Inicie o servidor local
npm run dev

# O servidor deve iniciar na porta configurada
# Para o Vrumi: http://localhost:8080
```

**Importante**: O servidor deve estar rodando para que os testes possam ser executados!

### Passo 2: Bootstrap do TestSprite

Use o tool `mcp_TestSprite_testsprite_bootstrap`:

```typescript
mcp_TestSprite_testsprite_bootstrap({
  projectPath: "c:\\Users\\felipe\\Vrumi-dev\\roadwiz-guide-64894",
  type: "frontend",           // ou "backend"
  localPort: 8080,             // porta do seu servidor
  pathname: "/",               // rota inicial
  testScope: "codebase"        // ou "diff"
})
```

**O que esse comando faz:**
- Conecta ao seu servidor local
- Cria um túnel seguro TestSprite
- Analisa automaticamente seu código
- Prepara o ambiente para testes

### Passo 3: Gerar Resumo do Código

O TestSprite solicitará que você gere um resumo do código:

```typescript
mcp_TestSprite_testsprite_generate_code_summary({
  projectRootPath: "c:\\Users\\felipe\\Vrumi-dev\\roadwiz-guide-64894"
})
```

**Ou manualmente**:

Crie o arquivo `testsprite_tests/tmp/code_summary.json`:

```json
{
  "tech_stack": [
    "TypeScript",
    "React 18",
    "Vite",
    "Supabase"
  ],
  "features": [
    {
      "name": "Authentication System",
      "description": "Complete auth with email/password and OAuth",
      "files": ["src/pages/Auth.tsx", "src/hooks/useAuth.ts"]
    }
    // ... mais features
  ]
}
```

### Passo 4: Gerar Plano de Testes

```typescript
mcp_TestSprite_testsprite_generate_frontend_test_plan({
  projectPath: "c:\\Users\\felipe\\Vrumi-dev\\roadwiz-guide-64894",
  needLogin: false  // false para testes de UI pública
})
```

**Output**: `testsprite_tests/testsprite_frontend_test_plan.json`

### Passo 5: Executar os Testes

```typescript
mcp_TestSprite_testsprite_generate_code_and_execute({
  projectPath: "c:\\Users\\felipe\\Vrumi-dev\\roadwiz-guide-64894",
  projectName: "vrumi",
  testIds: [],  // vazio = executar todos
  additionalInstruction: "Focus on UI testing without authentication"
})
```

**O que acontece:**
1. TestSprite cria um túnel proxy
2. Executa os testes em navegador real
3. Gera relatório em `testsprite_tests/tmp/`
4. Processo pode levar 10-15 minutos

### Passo 6: Revisar Resultados

Os resultados estarão em:
- `testsprite_tests/tmp/test_results.json` - Resultados brutos
- `testsprite_tests/testsprite-mcp-test-report.md` - Relatório formatado

---

## 5. Troubleshooting

### 🔴 Problema: "The project is not running on port XXXX"

**Solução**:
```bash
# Verifique se o servidor está rodando
npm run dev

# Verifique a porta no navegador
# http://localhost:8080 (ou sua porta)

# Se necessário, mate processos na porta
# Windows:
netstat -ano | findstr :8080
taskkill /PID <PID> /F

# Linux/Mac:
lsof -ti:8080 | xargs kill
```

### 🔴 Problema: "Test execution timed out"

**Causas comuns**:
1. Teste requer login mas usuário não existe
2. Dados necessários não estão no banco
3. Serviços externos (Stripe, OAuth) não configurados

**Soluções**:
- Configure `needLogin: false` para testes públicos
- Crie dados seed no banco
- Use chaves de teste para APIs externas

### 🔴 Problema: "Cannot find module '@testsprite/testsprite-mcp'"

**Solução**:
```bash
# Instale o TestSprite MCP globalmente
npm install -g @testsprite/testsprite-mcp

# Ou via npx (recomendado)
npx -y @testsprite/testsprite-mcp@latest
```

### 🔴 Problema: Testes muito lentos

**Otimizações**:
1. Reduza o número de testes usando `testIds: ["TC001", "TC002"]`
2. Use `testScope: "diff"` para testar apenas mudanças
3. Configure timeout personalizado

### 🔴 Problema: Erro ao gerar code_summary.json

**Solução manual**:
```bash
# Crie o diretório se não existir
mkdir -p testsprite_tests/tmp

# Crie o arquivo com estrutura mínima
cat > testsprite_tests/tmp/code_summary.json << EOF
{
  "tech_stack": ["React", "TypeScript", "Vite"],
  "features": [
    {
      "name": "Landing Page",
      "description": "Public landing page",
      "files": ["src/pages/Index.tsx"]
    }
  ]
}
EOF
```

---

## 📚 Recursos Adicionais

- [TestSprite Documentation](https://testsprite.com/docs)
- [TestSprite MCP Server](https://github.com/testsprite/testsprite-mcp)
- [Playwright Documentation](https://playwright.dev)
- [Supabase Testing Guide](https://supabase.com/docs/guides/testing)

---

## ✅ Checklist de Verificação

Antes de executar os testes, confirme:

- [ ] Node.js 18+ instalado
- [ ] Dependências do projeto instaladas (`npm install`)
- [ ] Servidor de desenvolvimento rodando (`npm run dev`)
- [ ] Servidor acessível no navegador (http://localhost:8080)
- [ ] TestSprite MCP configurado no Antigravity
- [ ] Arquivo `.env` configurado (se necessário)
- [ ] Diretório `testsprite_tests/tmp/` existe

---

**Última atualização**: Janeiro 2026  
**Autor**: Felipe Silva
