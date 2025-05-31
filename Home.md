# Wiki - Projeto de Hackatona de Engenharia de Software

## Visão Geral

Aplicação Facilitadora de Feedbacks com uso de Inteligência Artificial (IA) para mediação da conversa entre liderado e líder.

Funcionalidades principais:
- Transcrição de áudio e conversão de texto para áudio com IA.
- Integração com a API da OpenAI (GPT-4).
- Bot de mensagens no Slack para interação.
- Sistema web para gerenciamento e visualização de feedbacks.

![Insira aqui uma imagem do fluxo geral do sistema](./imagens/fluxo-geral.png)

---

## Tecnologias Utilizadas

### Frontend
- **Linguagem:** TypeScript
- **Frameworks:** Next.js, React
- **Responsabilidades:**
  - Interface amigável para usuários.
  - Branding visual e experiência do usuário.

![Insira aqui um print da interface ou do protótipo](./imagens/frontend.png)

---

### Backend
- **Linguagem:** TypeScript
- **Framework:** NestJS
- **Responsabilidades:**
  - Lógica de negócio.
  - Integração com APIs externas.
  - Comunicação com o banco de dados.

![Insira aqui um diagrama da arquitetura do backend](./imagens/backend-arquitetura.png)

---

### Banco de Dados
- **PostgreSQL** rodando em **container Docker**.
- Responsável pelo armazenamento de dados estruturados da aplicação.

![Insira aqui um diagrama de entidades (MER)](./imagens/mer.png)

---

### Integrações Externas
- **API da OpenAI**: Utilização do modelo **GPT-4** para suporte à mediação inteligente das conversas.
- **Bot no Slack**: Facilita a comunicação e coleta de feedbacks diretamente na plataforma de mensagens.

![Insira aqui um diagrama de integração](./imagens/integracoes.png)

---

## Funcionalidades de IA

- **Mediação de conversas** com análise e sugestões baseadas em IA.
- **Transcrição automática** de áudio.
- **Conversão de texto para fala** para acessibilidade e personalização da comunicação.

![Insira aqui um exemplo de transcrição ou resposta da IA](./imagens/exemplo-ia.png)

---

## Estrutura do Projeto

