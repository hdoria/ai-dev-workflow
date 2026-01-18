# Cursor Rules - Popcode Software House

Project rules para padronização de desenvolvimento na Popcode usando Cursor IDE.

## 📁 Estrutura

```
.cursor/rules/
├── README.md                    # Este arquivo
├── core-principles.mdc          # Princípios fundamentais (ALWAYS APPLY)
├── platform-preflight.mdc       # Detecção de plataforma (ALWAYS APPLY)
├── conventional-commits.mdc     # Padrão de commits (Apply to git files)
├── problem-details.mdc          # RFC 7807 para APIs (Apply to API files)
├── security-privacy.mdc         # Segurança e LGPD (ALWAYS APPLY)
├── definition-of-done.mdc       # Checklist de conclusão (Manual)
└── anti-patterns.mdc            # O que evitar (Manual)
```

## 🎯 Tipos de Regras

### Always Apply (Aplicadas automaticamente)
- ✅ `core-principles.mdc` - Comunicação, diagnóstico, planejamento
- ✅ `platform-preflight.mdc` - Detecção de plataforma antes de comandos
- ✅ `security-privacy.mdc` - Segurança, LGPD, secrets

### Apply Intelligently (AI decide quando aplicar)
- 🤖 `conventional-commits.mdc` - Quando trabalhando com commits/PRs
- 🤖 `problem-details.mdc` - Quando trabalhando com APIs/erros
- 🤖 `definition-of-done.mdc` - Ao finalizar tarefas
- 🤖 `anti-patterns.mdc` - Quando detectar padrões problemáticos

### Apply to Specific Files (Baseado em globs)
- 📁 `conventional-commits.mdc` - Ativa em `**/.git/**`
- 📁 `problem-details.mdc` - Ativa em `**/api/**`, `**/controllers/**`, etc.

## 🚀 Como Usar

### Configuração Inicial

1. **Copie a pasta para seu projeto**:
```bash
cp -r .cursor /seu-projeto/
```

2. **Commit as regras**:
```bash
cd /seu-projeto
git add .cursor/
git commit -m "docs: adiciona Cursor rules Popcode v3.0"
```

3. **Cursor detectará automaticamente** as regras ao abrir o projeto

### Uso no Dia a Dia

#### Regras Automáticas (Always Apply)
Cursor aplica automaticamente:
- Detecta plataforma antes de executar comandos
- Valida princípios de comunicação
- Verifica segurança em código

#### Regras Inteligentes (Apply Intelligently)
Cursor decide quando aplicar baseado no contexto:
- Trabalhando em API? → Aplica Problem Details
- Fazendo commit? → Aplica Conventional Commits
- Finalizando tarefa? → Sugere Definition of Done

#### Regras Manuais (@-mention)
Use `@nome-da-regra` no chat:
```
@definition-of-done Estou pronto para finalizar esta task, pode validar?
@anti-patterns Este código está OK ou tem anti-patterns?
```

## 📚 Conteúdo das Regras

### core-principles.mdc
**Sempre aplicada**

Princípios fundamentais:
- Comunicação clara (pergunte antes de assumir)
- Diagnóstico estruturado (5-7 hipóteses → 2 → teste → fix)
- Planejamento antes de execução
- Thresholds de aprovação (>5 arquivos, >100 LOC, etc.)
- Hierarquia de pesquisa (Context7 → Docs oficiais → GitHub → SO)

### platform-preflight.mdc
**Sempre aplicada**

Detecta plataforma do projeto antes de executar comandos:
- iOS, Android, Web, React Native, Flutter, Backend
- PARA se comando não corresponder à plataforma
- Evita erros como "pod install em projeto Android"

### conventional-commits.mdc
**Aplicada a arquivos git**

Padrão obrigatório de commits:
```
<type>(<scope>): <subject>
```
- Types: feat, fix, refactor, perf, test, docs, chore, build, ci
- Regras: imperativo, 50 chars, minúsculo
- Proibições: WIP, "Cursor", "AI", commits genéricos

### problem-details.mdc
**Aplicada a APIs**

RFC 7807 para TODOS os erros de API:
```json
{
  "type": "https://api.popcode.com.br/errors/validation-failed",
  "title": "Erro de validação",
  "status": 400,
  "detail": "Email possui formato inválido",
  "instance": "/users"
}
```
- Campos obrigatórios: type, title, status, detail, instance
- Extension members contextuais
- Catálogo completo em @CLAUDE-ERRORS.md

### security-privacy.mdc
**Sempre aplicada**

Segurança e LGPD:
- NUNCA commite secrets (chaves, tokens, senhas)
- NUNCA logue PII sem mascaramento
- Use environment variables
- RLS sempre habilitado no Supabase
- Validação de entrada, prevenção SQL injection

### definition-of-done.mdc
**Aplicada manualmente**

Checklist de conclusão:
- ✅ Requisitos atendidos
- ✅ Build OK, tests passando
- ✅ Conventional Commits
- ✅ Problem Details (se API)
- ✅ Sem secrets expostos
- ✅ Documentação atualizada
- ✅ Plano de rollback

### anti-patterns.mdc
**Aplicada manualmente**

Padrões a evitar:
- ❌ Implementar sem entender causa raiz
- ❌ Tentativas cegas sem pesquisa
- ❌ Erros genéricos sem Problem Details
- ❌ Commits não-convencionais
- ❌ Over-engineering
- ❌ Secrets hardcoded
- ❌ Feature creep

## 🔧 Customização

### Adicionar Nova Regra

1. **Crie arquivo .mdc**:
```bash
touch .cursor/rules/minha-regra.mdc
```

2. **Adicione frontmatter**:
```markdown
---
description: "Descrição clara do que a regra faz"
alwaysApply: false  # ou true
globs:              # opcional, para arquivos específicos
  - "**/tests/**"
  - "**/*.test.ts"
---

# Minha Regra

Conteúdo da regra aqui...
```

3. **Commit**:
```bash
git add .cursor/rules/minha-regra.mdc
git commit -m "docs(cursor): adiciona regra de testes"
```

### Desabilitar Regra Temporariamente

No chat do Cursor:
```
Ignore @nome-da-regra para esta conversa
```

Ou remova/renomeie o arquivo .mdc temporariamente.

### Organizar em Subpastas

Você pode organizar regras em pastas:
```
.cursor/rules/
├── README.md
├── core/
│   ├── principles.mdc
│   └── platform.mdc
├── git/
│   └── conventional-commits.mdc
└── api/
    └── problem-details.mdc
```

## 🤝 Contribuindo

Para propor melhorias nas regras:

1. Edite o arquivo .mdc relevante
2. Teste em projeto real
3. Commit seguindo Conventional Commits
4. Abra PR com justificativa

### Checklist de Contribuição
- [ ] Regra é focada (< 500 linhas)
- [ ] Exemplos concretos incluídos
- [ ] Frontmatter correto (description, globs, alwaysApply)
- [ ] Testado em projeto real
- [ ] README.md atualizado (se necessário)

## 📖 Referências

- [Cursor Rules Documentation](https://cursor.com/docs/context/rules)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [RFC 7807 - Problem Details](https://www.rfc-editor.org/rfc/rfc7807)
- [LGPD - Lei Geral de Proteção de Dados](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)

## 🎯 Quick Reference

### Conventional Commits
```bash
feat(scope): adiciona funcionalidade
fix(scope): corrige bug
refactor(scope): refatora código
```

### Problem Details
```json
{
  "type": "https://api.popcode.com.br/errors/[tipo]",
  "title": "Título",
  "status": 400,
  "detail": "Detalhes específicos",
  "instance": "/endpoint"
}
```

### DoD Checklist
- ✅ Build OK
- ✅ Tests pass
- ✅ Conventional Commits
- ✅ Problem Details
- ✅ No secrets
- ✅ Docs updated

---

**Versão**: 3.0  
**Última atualização**: Janeiro 2026  
**Mantenedor**: Hugo @ Popcode Software House
