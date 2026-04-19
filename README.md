# WhatsApp Chatbot Templates 💬

Templates de chatbot WhatsApp prontos para produção usando **Evolution API + n8n**. Cada template inclui o workflow n8n, payload de teste e instruções de configuração.

## Pré-requisitos

- Evolution API >= 2.0 (self-hosted via Docker ou Railway)
- n8n >= 1.40
- Supabase (para templates com persistência)
- Node.js >= 20

## Estrutura

```
.
├── onboarding/       # Boas-vindas, coleta de dados, qualificação
├── suporte/          # FAQ, triagem, abertura de chamado
├── vendas/           # Qualificação de lead, agendamento, follow-up
├── notificacoes/     # Alertas de entrega, confirmação de pedido, lembrete
└── docs/             # Guias de setup Evolution API + n8n
```

## Templates disponíveis

| Template | Categoria | Descrição |
|---|---|---|
| `onboarding/novo-cliente.json` | Onboarding | Coleta nome, e-mail e empresa. Salva no Supabase. |
| `suporte/triagem-faq.json` | Suporte | Responde perguntas frequentes com IA. Escala para humano. |
| `vendas/qualificacao-lead.json` | Vendas | Score de lead por cargo + interesse. Alerta Slack se score > 70. |
| `notificacoes/status-pedido.json` | Notificações | Envia status de pedido ao cliente via template WhatsApp. |

## Configuração rápida

### 1. Evolution API

```bash
# Criar instância
curl -X POST https://seu-evolution.railway.app/instance/create \
  -H "apikey: SUA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"instanceName": "meu-chatbot", "integration": "WHATSAPP-BAILEYS"}'

# Conectar via QR
curl https://seu-evolution.railway.app/instance/connect/meu-chatbot \
  -H "apikey: SUA_API_KEY"
```

### 2. Webhook no n8n

Configure o webhook da Evolution API para apontar para o endpoint do n8n:
```
https://seu-n8n.railway.app/webhook/whatsapp
```

### 3. Importe o template

Abra o n8n → Import workflow → selecione o `.json` da pasta desejada.

## Padrões de produção incluídos

- Retry automático com backoff exponencial em falhas da Evolution API
- DLQ (Dead Letter Queue) após 3 tentativas falhas
- Validação de assinatura do webhook
- Rate limit: 1 msg/s, burst 10
- Log estruturado em Supabase

## Contribuindo

Templates devem incluir:
1. Arquivo `.json` do workflow n8n
2. `README.md` na pasta com credenciais necessárias e payload de teste
3. Sem tokens ou chaves hardcoded — usar variáveis de ambiente

## Autor

**Everton Ponciano** — Automation Engineer  
[LinkedIn](https://www.linkedin.com/in/automa%C3%A7%C3%B5esn8n/) · [GitHub](https://github.com/ConversaX)
