# 💬 Synaptic HR - Agente Conversacional com RAG

Assistente Virtual Inteligente rodando no WhatsApp para atendimento a funcionários, integrado com LLMs (OpenAI) e arquitetura RAG (Retrieval-Augmented Generation).

## 🎯 Caso de Uso
Desenvolvido para ler o contexto da Convenção Coletiva de Trabalho (CCT) de Hospitais Filantrópicos de SP e auxiliar a equipe de Recursos Humanos no atendimento de dúvidas recorrentes operacionais (Uso Tático de IA para ganho de eficiência técnica).

## ⚙️ Tecnologias Utilizadas
- **Environment:** Node.js
- **Integração WhatsApp:** `whatsapp-web.js` + `qrcode-terminal`
- **Inteligência Artificial (GenAI):** API da OpenAI (Integração LLM configurada com System Prompts focados em processos de RH).
- **Gerenciamento de Processos:** PM2 garantindo operação ininterrupta (24/7) e inicialização automática.

## 🚀 Como funciona a lógica RAG Interna
1. Capta a dúvida do colaborador via evento do WhatsApp.
2. Faz o retrieval das diretrizes na base de conhecimento da CCT Paulista (Filantrópicos).
3. Injeta contexto via AI-Assisted prompt engineering.
4. Responde dinamicamente sem alucinações.
