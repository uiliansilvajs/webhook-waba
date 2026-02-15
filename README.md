# WhatsApp Business API Webhook

Webhook para receber notificações do WhatsApp Business API.

## Configuração

### Variáveis de Ambiente

Configure as seguintes variáveis de ambiente na Digital Ocean:

- `PORT` - Porta do servidor (padrão: 3000)
- `VERIFY_TOKEN` - Token de verificação para o webhook do WhatsApp

### Deploy na Digital Ocean

1. Conecte seu repositório Git à Digital Ocean App Platform
2. Configure as variáveis de ambiente no painel da Digital Ocean
3. A aplicação será automaticamente detectada como Node.js
4. O comando de start será executado automaticamente: `npm start`

### Instalação Local

```bash
npm install
```

### Execução Local

```bash
export VERIFY_TOKEN="seu_token_aqui"
npm start
```

## Endpoints

- `GET /` - Verificação do webhook (usado pelo WhatsApp)
- `POST /` - Recebe eventos do WhatsApp

## Como Configurar no WhatsApp Business API

1. Acesse o painel do Meta for Developers
2. Configure o webhook URL: `https://seu-app.ondigitalocean.app/`
3. Use o mesmo `VERIFY_TOKEN` configurado na aplicação
4. Inscreva-se nos eventos desejados (messages, status, etc.)
