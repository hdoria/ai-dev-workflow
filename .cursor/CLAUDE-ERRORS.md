# Problem Details - Catálogo de Erros

Base URL: `https://api.popcode.com.br/errors/`

## 📋 Índice
- [Validação (4xx)](#validação-4xx)
- [Autenticação/Autorização (401/403)](#autenticaçãoautorização-401403)
- [Recurso (404)](#recurso-404)
- [Rate Limiting (429)](#rate-limiting-429)
- [Negócio (422)](#negócio-422)
- [Sistema (5xx)](#sistema-5xx)

---

## Validação (4xx)

### validation-failed
```json
{
  "type": "https://api.popcode.com.br/errors/validation-failed",
  "title": "Erro de validação",
  "status": 400,
  "detail": "Um ou mais campos são inválidos.",
  "instance": "/users"
}
```

**Quando usar**: Campos inválidos na requisição  
**Extension Members obrigatórios**: 
- `errors[]` (array de objetos com `field`, `message`, `value`)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/validation-failed",
  "title": "Erro de validação",
  "status": 400,
  "detail": "Um ou mais campos são inválidos.",
  "instance": "/users",
  "errors": [
    {
      "field": "email",
      "message": "Formato de email inválido",
      "value": "usuarioexample.com"
    },
    {
      "field": "password",
      "message": "Senha deve ter no mínimo 8 caracteres",
      "value": "***"
    }
  ]
}
```

---

### invalid-cpf
```json
{
  "type": "https://api.popcode.com.br/errors/invalid-cpf",
  "title": "CPF inválido",
  "status": 400,
  "detail": "CPF possui formato ou dígitos verificadores inválidos.",
  "instance": "/users/123/documents"
}
```

**Quando usar**: CPF com formato ou dígitos verificadores inválidos  
**Extension Members opcionais**: 
- `value` (CPF fornecido, mascarado)
- `reason` (motivo específico: "invalid_format", "invalid_checksum")

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/invalid-cpf",
  "title": "CPF inválido",
  "status": 400,
  "detail": "CPF 123.456.789-00 possui dígitos verificadores inválidos.",
  "instance": "/users/123/documents",
  "value": "***.456.789-**",
  "reason": "invalid_checksum"
}
```

---

### invalid-cnpj
```json
{
  "type": "https://api.popcode.com.br/errors/invalid-cnpj",
  "title": "CNPJ inválido",
  "status": 400,
  "detail": "CNPJ possui formato ou dígitos verificadores inválidos.",
  "instance": "/companies"
}
```

**Quando usar**: CNPJ com formato ou dígitos verificadores inválidos  
**Extension Members opcionais**: 
- `value` (CNPJ fornecido, mascarado)
- `reason` (motivo específico: "invalid_format", "invalid_checksum")

---

### duplicate-entry
```json
{
  "type": "https://api.popcode.com.br/errors/duplicate-entry",
  "title": "Entrada duplicada",
  "status": 409,
  "detail": "Já existe um recurso com este valor.",
  "instance": "/users"
}
```

**Quando usar**: Recurso já existe (violação de constraint UNIQUE)  
**Extension Members obrigatórios**: 
- `field` (campo duplicado)
- `value` (valor duplicado, mascarado se sensível)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/duplicate-entry",
  "title": "Entrada duplicada",
  "status": 409,
  "detail": "Já existe um usuário com este email.",
  "instance": "/users",
  "field": "email",
  "value": "hugo@popcode.com.br"
}
```

---

## Autenticação/Autorização (401/403)

### unauthorized
```json
{
  "type": "https://api.popcode.com.br/errors/unauthorized",
  "title": "Credenciais inválidas",
  "status": 401,
  "detail": "Token expirado ou inválido.",
  "instance": "/auth/profile"
}
```

**Quando usar**: Token inválido/expirado ou credenciais incorretas  
**Extension Members opcionais**: 
- `expiredAt` (timestamp de expiração do token)
- `reason` ("invalid_token", "expired_token", "missing_token", "invalid_credentials")

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/unauthorized",
  "title": "Token expirado",
  "status": 401,
  "detail": "Seu token de acesso expirou. Faça login novamente.",
  "instance": "/auth/profile",
  "expiredAt": "2026-01-18T14:00:00Z",
  "reason": "expired_token"
}
```

---

### forbidden
```json
{
  "type": "https://api.popcode.com.br/errors/forbidden",
  "title": "Acesso negado",
  "status": 403,
  "detail": "Você não possui permissão para acessar este recurso.",
  "instance": "/admin/users"
}
```

**Quando usar**: Usuário autenticado mas sem permissão para o recurso  
**Extension Members opcionais**: 
- `requiredRole` (role necessária)
- `currentRole` (role atual do usuário)
- `requiredPermission` (permissão necessária)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/forbidden",
  "title": "Acesso negado",
  "status": 403,
  "detail": "Você precisa ser administrador para acessar esta área.",
  "instance": "/admin/users",
  "requiredRole": "ADMIN",
  "currentRole": "USER"
}
```

---

## Recurso (404)

### not-found
```json
{
  "type": "https://api.popcode.com.br/errors/not-found",
  "title": "Recurso não encontrado",
  "status": 404,
  "detail": "O recurso solicitado não existe.",
  "instance": "/users/99999"
}
```

**Quando usar**: Recurso não existe no sistema  
**Extension Members opcionais**: 
- `resourceType` (tipo do recurso: "User", "Product", etc.)
- `resourceId` (ID do recurso buscado)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/not-found",
  "title": "Usuário não encontrado",
  "status": 404,
  "detail": "Usuário com ID 99999 não existe.",
  "instance": "/users/99999",
  "resourceType": "User",
  "resourceId": "99999"
}
```

---

## Rate Limiting (429)

### rate-limit-exceeded
```json
{
  "type": "https://api.popcode.com.br/errors/rate-limit-exceeded",
  "title": "Limite de requisições excedido",
  "status": 429,
  "detail": "Você excedeu o limite de requisições permitidas.",
  "instance": "/api/v1/products"
}
```

**Quando usar**: Muitas requisições em curto período  
**Extension Members obrigatórios**: 
- `retryAfter` (segundos até poder tentar novamente)
- `limit` (limite de requisições por janela)
- `remaining` (requisições restantes - geralmente 0)
- `resetAt` (timestamp quando o contador reseta)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/rate-limit-exceeded",
  "title": "Limite de requisições excedido",
  "status": 429,
  "detail": "Você excedeu o limite de 100 requisições por minuto.",
  "instance": "/api/v1/products",
  "retryAfter": 45,
  "limit": 100,
  "remaining": 0,
  "resetAt": "2026-01-18T15:30:00Z"
}
```

---

## Negócio (422)

### insufficient-balance
```json
{
  "type": "https://api.popcode.com.br/errors/insufficient-balance",
  "title": "Saldo insuficiente",
  "status": 422,
  "detail": "Sua conta não possui saldo suficiente para esta operação.",
  "instance": "/accounts/12345/transactions"
}
```

**Quando usar**: Saldo insuficiente para completar operação financeira  
**Extension Members obrigatórios**: 
- `balance` (saldo atual)
- `cost` (custo da operação)

**Extension Members opcionais**: 
- `currency` (moeda: "BRL", "USD", etc.)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/insufficient-balance",
  "title": "Saldo insuficiente",
  "status": 422,
  "detail": "Sua conta possui R$ 30,00 mas esta operação custa R$ 50,00.",
  "instance": "/accounts/12345/transactions/67890",
  "balance": 30.00,
  "cost": 50.00,
  "currency": "BRL"
}
```

---

### business-rule-violation
```json
{
  "type": "https://api.popcode.com.br/errors/business-rule-violation",
  "title": "Violação de regra de negócio",
  "status": 422,
  "detail": "A operação viola uma regra de negócio.",
  "instance": "/orders"
}
```

**Quando usar**: Operação válida tecnicamente mas viola regra de negócio  
**Extension Members opcionais**: 
- `rule` (identificador da regra violada)
- `reason` (explicação adicional)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/business-rule-violation",
  "title": "Pedido inválido",
  "status": 422,
  "detail": "Não é possível comprar mais de 10 unidades deste produto por pedido.",
  "instance": "/orders",
  "rule": "MAX_QUANTITY_PER_ORDER",
  "requestedQuantity": 15,
  "maxQuantity": 10
}
```

---

## Sistema (5xx)

### internal-server-error
```json
{
  "type": "https://api.popcode.com.br/errors/internal-server-error",
  "title": "Erro interno do servidor",
  "status": 500,
  "detail": "Ocorreu um erro inesperado. Tente novamente mais tarde.",
  "instance": "/orders/123/checkout"
}
```

**Quando usar**: Erro não tratado ou exceção inesperada  
**Extension Members obrigatórios**: 
- `traceId` (ID para rastreamento em logs)

**Extension Members opcionais**: 
- `timestamp` (quando o erro ocorreu)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/internal-server-error",
  "title": "Erro interno do servidor",
  "status": 500,
  "detail": "Ocorreu um erro inesperado. Nossa equipe foi notificada.",
  "instance": "/orders/123/checkout",
  "traceId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "timestamp": "2026-01-18T15:42:13Z"
}
```

---

### service-unavailable
```json
{
  "type": "https://api.popcode.com.br/errors/service-unavailable",
  "title": "Serviço temporariamente indisponível",
  "status": 503,
  "detail": "O serviço está temporariamente indisponível.",
  "instance": "/api/v1/products"
}
```

**Quando usar**: Serviço em manutenção ou sobrecarga temporária  
**Extension Members obrigatórios**: 
- `retryAfter` (segundos até o serviço estar disponível)

**Extension Members opcionais**: 
- `reason` ("maintenance", "overload", "dependency_failure")
- `estimatedRecoveryTime` (timestamp estimado de recuperação)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/service-unavailable",
  "title": "Manutenção programada",
  "status": 503,
  "detail": "O sistema está em manutenção. Voltaremos em breve.",
  "instance": "/api/v1/products",
  "retryAfter": 1800,
  "reason": "maintenance",
  "estimatedRecoveryTime": "2026-01-18T16:00:00Z"
}
```

---

### gateway-timeout
```json
{
  "type": "https://api.popcode.com.br/errors/gateway-timeout",
  "title": "Timeout de gateway",
  "status": 504,
  "detail": "O serviço upstream não respondeu a tempo.",
  "instance": "/payments/process"
}
```

**Quando usar**: Serviço externo/upstream não responde  
**Extension Members opcionais**: 
- `upstreamService` (serviço que não respondeu)
- `timeout` (timeout em segundos)

**Exemplo completo**:
```json
{
  "type": "https://api.popcode.com.br/errors/gateway-timeout",
  "title": "Timeout no processamento",
  "status": 504,
  "detail": "O gateway de pagamento não respondeu a tempo. Tente novamente.",
  "instance": "/payments/process",
  "upstreamService": "payment-gateway",
  "timeout": 30
}
```

---

## 🔧 Guia de Uso

### Como escolher o tipo certo?

1. **Erro de validação de entrada?** → `validation-failed`
2. **Documento brasileiro (CPF/CNPJ)?** → `invalid-cpf` ou `invalid-cnpj`
3. **Recurso duplicado?** → `duplicate-entry`
4. **Não autenticado?** → `unauthorized`
5. **Sem permissão?** → `forbidden`
6. **Recurso não existe?** → `not-found`
7. **Muitas requisições?** → `rate-limit-exceeded`
8. **Regra de negócio violada?** → `business-rule-violation` ou erro customizado
9. **Erro interno?** → `internal-server-error`
10. **Serviço fora?** → `service-unavailable` ou `gateway-timeout`

### Criando novos tipos

Ao criar novos tipos de erro:

1. ✅ Use URL real que documente o erro
2. ✅ Siga o padrão: `https://api.popcode.com.br/errors/{slug-kebab-case}`
3. ✅ Title em português, claro e conciso
4. ✅ Detail específico para a instância do erro
5. ✅ Adicione extension members relevantes
6. ✅ Documente neste arquivo

**Template**:
```json
{
  "type": "https://api.popcode.com.br/errors/novo-tipo-erro",
  "title": "Título Legível",
  "status": 4XX ou 5XX,
  "detail": "Explicação específica desta instância do erro.",
  "instance": "/caminho/que/gerou/erro",
  "campoCustomizado": "valor relevante"
}
```

---

## 📚 Referências

- [RFC 7807 - Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc7807)
- [RFC 9457 - Problem Details (atualização)](https://www.rfc-editor.org/rfc/rfc9457)
- [Spring Boot ProblemDetail](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ProblemDetail.html)
- [ASP.NET Core ProblemDetails](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.problemdetails)

---

**Versão**: 1.0  
**Última atualização**: Janeiro 2026  
**Mantenedor**: Hugo @ Popcode Software House
