# 🤝 Contribuindo

Gostaria de compartilhar um template de chatbot? Adoraríamos ter mais contribuições!

## 📝 Adicionando um novo template

### Estrutura

```
vendas/seu-template/
├── workflow.json           # Workflow n8n exportado
├── README.md              # Documentação
├── payload.example.json   # Payload de teste
└── credentials.env        # Variáveis obrigatórias
```

### Documentação (README.md)

```markdown
# Seu Template

## Caso de Uso
[Descreva para quem e por quê]

## Fluxo
- Usuário envia: X
- Bot responde: Y
- Sistema faz: Z

## Credenciais
- Evolution API URL
- n8n Instance URL
- Supabase (se aplicável)

## Setup
1. [Passo 1]
2. [Passo 2]
3. [Passo 3]

## Payload de teste
[JSON com mensagem de teste]

## Produção
[O que verificar antes de ir para prod]
```

### Padrões de Qualidade

✅ **Obrigatório:**
- Sem credenciais hardcoded
- Retry automático em caso de erro
- Validação de entrada
- Logs estruturados
- Documentação completa

❌ **Não aceitamos:**
- Workflows quebrados
- Sem testes
- Credenciais expostas
- Documentação vaga

### Processo

1. Fork
2. Crie branch: `git checkout -b add/seu-template`
3. Adicione arquivos
4. Commit: `git commit -m "feat: adiciona template de onboarding"`
5. PR

## 🧪 Testing

Todo template deve ter um payload de teste funcionando. Nós vamos testar localmente!

## ❓ Dúvidas?

Abra uma discussion!