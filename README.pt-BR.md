# 🤖 Qwen Code OAuth Plugin para OpenCode

![npm version](https://img.shields.io/npm/v/opencode-qwencode-auth)
![License](https://img.shields.io/github/license/gustavodiasdev/opencode-qwencode-auth)
![GitHub stars](https://img.shields.io/github/stars/gustavodiasdev/opencode-qwencode-auth)

<p align="center">
  <img src="assets/screenshot.png" alt="OpenCode com Qwen Code" width="800">
</p>

**Autentique o OpenCode CLI com sua conta qwen.ai.** Este plugin permite usar o modelo `coder-model` — powered by Qwen 3.6 Plus com suporte a vídeo e visão — via Qwen OAuth, sem API key.

> [!WARNING]
> **O plano gratuito do Qwen OAuth foi descontinuado em 15/04/2026.** A [documentação de autenticação](https://github.com/QwenLM/qwen-code/blob/main/docs/users/configuration/auth.md) do Qwen Code agora descreve o Qwen OAuth como login para contas com **assinatura Plus ou Pro** ativa em [chat.qwen.ai](https://chat.qwen.ai). Sem assinatura, a autenticação ou as requisições feitas por este plugin devem falhar. O plugin ainda não foi revalidado com contas assinantes — se você tem uma, relate o resultado nas [issues](https://github.com/gustavodiasdev/opencode-qwencode-auth/issues). Caso contrário, use um provedor com API key (Alibaba Cloud ModelStudio, OpenRouter etc.) configurado diretamente no OpenCode.

[🇺🇸 Read in English](./README.md) | [📜 Changelog](./CHANGELOG.md)

## ✨ Funcionalidades

- 🔐 **OAuth Device Flow** - Autenticação segura via navegador (RFC 8628)
- 🧠 **1M de contexto** - Suporte a contextos massivos para grandes projetos
- 🔄 **Auto-refresh** - Tokens renovados automaticamente antes de expirarem
- ⏱️ **Confiabilidade** - Throttling de requisições e retry automático para erros temporários
- 🔗 **Compatível com qwen-code** - Reutiliza credenciais de `~/.qwen/oauth_creds.json`

## 🚀 Instalação

Edite `~/.config/opencode/opencode.json`:

```json
{
  "plugin": ["opencode-qwencode-auth"]
}
```

**É isso!** O OpenCode instalará o plugin automaticamente ao iniciar.

### Métodos alternativos de instalação

#### Via npm (versão explícita)
```json
{
  "plugin": ["opencode-qwencode-auth@latest"]
}
```

#### Via repositório Git
```json
{
  "plugin": ["opencode-qwencode-auth@git+https://github.com/gustavodiasdev/opencode-qwencode-auth.git#main"]
}
```

#### Versão específica
```json
{
  "plugin": ["opencode-qwencode-auth@1.5.0"]
}
```

## ⚠️ Limites e Quotas

O antigo plano gratuito (1.000 requisições/dia, 60 requisições/minuto) não existe mais. Os limites agora dependem do seu plano de assinatura Qwen e são definidos pela Qwen, não por este plugin.

> **Nota:** Para uso profissional, considere usar uma [API Key do DashScope](https://dashscope.aliyun.com).

## 🔑 Uso

### 1. Login

Execute o comando abaixo para iniciar o fluxo OAuth:

```bash
opencode auth login
```

### 2. Selecione o Provider

Escolha **"Qwen Code"** na lista de provedores. Se não aparecer, escolha **"Other"** e digite `qwen-code`.

> Se o OpenCode pedir uma **API key** em vez de abrir o navegador, o plugin não foi carregado — veja [Solução de Problemas](#-solução-de-problemas).

### 3. Autentique

Selecione **"Qwen Code (qwen.ai OAuth)"**.

- Uma janela do navegador abrirá para você autorizar.
- O plugin detecta automaticamente quando você completa a autorização.
- **Não precisa copiar/colar códigos ou pressionar Enter!**

## 🎯 Modelos Disponíveis

### Modelo de Código

| Modelo | Contexto | Max Output | Recursos |
|--------|----------|------------|----------|
| `coder-model` | 1M tokens | Até 64K tokens | Qwen 3.6 Plus — suporte a vídeo e visão |

> **Nota:** Este plugin está alinhado com o cliente oficial `qwen-code`. O alias `coder-model` mapeia para o Qwen 3.6 Plus com raciocínio híbrido, visão e suporte a entrada de vídeo.

### Usando o modelo

```bash
opencode --provider qwen-code --model coder-model
```

## 🔧 Solução de Problemas

### OpenCode pede uma API key / provedor "Qwen Code" não aparece

Isso significa que o OpenCode não carregou o plugin. As versões até a 1.3.0 publicavam o código-fonte TypeScript, que as versões recentes do OpenCode não conseguem carregar (`ENOENT ... src/constants.js`, `failed to load plugin`).

1.  Confirme que o plugin está listado em `~/.config/opencode/opencode.json` (não no antigo `~/.opencode/opencode.jsonc`).
2.  Use a versão **1.5.0 ou superior**, que publica JavaScript compilado.
3.  Reinicie o OpenCode para ele reinstalar o plugin e procure por `failed to load plugin` nos logs.

### "Invalid access token" ou "Token expired"

O plugin geralmente gerencia a renovação automaticamente. Se você vir este erro imediatamente:

1.  **Re-autentique:** Execute `opencode auth login` novamente.
2.  **Limpe o cache:** Delete o arquivo de credenciais e faça login de novo:
    ```bash
    rm ~/.qwen/oauth_creds.json
    opencode auth login
    ```

### Limite de requisições excedido (erros 429)

O plugin repete automaticamente respostas 429 com backoff. Se persistirem:
- Aguarde alguns minutos antes de tentar novamente
- Verifique a cota do seu plano de assinatura Qwen
- Considere usar uma [API Key do DashScope](https://dashscope.aliyun.com) para uso profissional com quotas maiores

### Habilite Logs de Debug

Se algo não estiver funcionando, você pode ver logs detalhados configurando a variável de ambiente:

```bash
OPENCODE_QWEN_DEBUG=1 opencode
```

## 🛠️ Desenvolvimento

```bash
# Clone o repositório
git clone https://github.com/gustavodiasdev/opencode-qwencode-auth.git
cd opencode-qwencode-auth

# Instale dependências
bun install

# Gere o build do plugin (saída em dist/)
bun run build

# Rode os testes unitários
bun test
```

### Estrutura do Projeto

```
src/
├── qwen/               # Implementação OAuth
├── plugin/             # Gestão de token & cache
├── utils/              # Utilitários de retry, lock e logs
├── constants.ts        # Modelos e endpoints
└── index.ts            # Entry point do plugin
```

## 📄 Licença

MIT

---

<p align="center">
  Feito com ❤️ para a comunidade OpenCode
</p>
