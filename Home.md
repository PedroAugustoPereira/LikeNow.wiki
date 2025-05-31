# Wiki - Projeto de Hackatona de Engenharia de Software

### Desafio: Como TI pode tornar o feedback para equipes atrativo?

## Visão Geral

Aplicação Facilitadora de Feedbacks com uso de Inteligência Artificial (IA) para mediação da conversa entre liderado e líder.

Funcionalidades principais:
- Transcrição de áudio e conversão de texto para áudio com IA.
- Integração com a API da OpenAI (GPT-4).
- Bot de mensagens no Slack para interação.
- Sistema web para gerenciamento e visualização de feedbacks.

![](https://raw.githubusercontent.com/PedroAugustoPereira/LikeNow/refs/heads/main/wikiImages/1.jpeg)

---

## Tecnologias Utilizadas

### Front-end
- **Linguagem:** TypeScript
- **Frameworks:** Next.js, React
- **Responsabilidades:**
  - Interface amigável para usuários.
  - Branding visual e experiência do usuário.

![](https://raw.githubusercontent.com/PedroAugustoPereira/LikeNow/refs/heads/main/wikiImages/2.jpeg)

---

### Back-end
- **Linguagem:** TypeScript
- **Framework:** NestJS
- **Responsabilidades:**
  - Lógica de negócio.
  - Integração com APIs externas.
  - Comunicação com o banco de dados.

![](https://raw.githubusercontent.com/PedroAugustoPereira/LikeNow/refs/heads/main/wikiImages/5.jpg)

---

### Banco de Dados
- **PostgreSQL** rodando em **container Docker**.
- Responsável pelo armazenamento de dados estruturados da aplicação.

![](https://raw.githubusercontent.com/PedroAugustoPereira/LikeNow/refs/heads/main/wikiImages/3.jpeg)

---

### Integrações Externas
- **API da OpenAI**: Utilização do modelo **GPT-4** para suporte à mediação inteligente das conversas.
- **Bot no Slack**: Facilita a comunicação e coleta de feedbacks diretamente na plataforma de mensagens.

---

## Funcionalidades de IA

- **Mediação de conversas** com análise e sugestões baseadas em IA.
- **Transcrição automática** de áudio.
- **Conversão de texto para fala** para acessibilidade e personalização da comunicação.

![](https://raw.githubusercontent.com/PedroAugustoPereira/LikeNow/refs/heads/main/wikiImages/4.jpeg)

---

## Estrutura do Projeto

/Front-end
/Back-end
/docker
/docs

> Estrutura modular para facilitar o desenvolvimento paralelo entre as equipes de Front-end, Back-end e infraestrutura.

---

## Como Executar o Projeto

> ⚠️ **Instruções detalhadas serão adicionadas posteriormente.**

### Pré-requisitos
- Node.js
- Docker e Docker Compose
- Chaves de API da OpenAI
- Conta no Slack com permissões para criar um Bot

### Passos Básicos

1. Clone o repositório.
2. Configure as variáveis de ambiente (.ENV).
    - Back-end: DATABASE_URL=<coloque aqui o endereço do seu Banco de Dados> OPENAI_API_KEY=<coloque sua openAI key> PROMPT=<coloque aqui o prompt final a ser enviado junto da transcrição resumida> SLACK_BOT_TOKEN=<coloque aqui o token de conexão com o BOT do Slack>
    - Front-end: NEXT_PUBLIC_OPENAI_API_KEY=<coloque sua openAI key> NEXT_PUBLIC_API_URL=<coloque aqui o endereço do servidor de Back-end>
3. Suba o banco de dados com Docker.
    - Vá com o terminal à pasta raiz do Back-end do projeto
    - Exeutar <docker-compose up>
4. Instale as dependências do Front-end e Back-end.
    - Execute em cada uma das pastas raízes do Front-end e Back-end o comando: <npm install>
5. Execute o Back-end.
    - Vá com o terminal à parta raiz do Back-end do projeto
    - Execute <npx prisma migrate dev>
    - Execute <npm run start:dev>
6. Execute o Front-end.
    - Vá com o terminal à parta raiz do Front-end do projeto
    - Execute <npm run dev>
7. Configure e execute o Bot no Slack.

---

## Time de Desenvolvimento

| Nome                     | Função |
| ------------------------ | ------------------------------------------------------------ |
| **Matheus Kur**          | Suporte no desenvolvimento do Back-end e planejamento do projeto |
| **Pedro Augusto Pereira**| Desenvolvimento do Back-end, comunicação com APIs, contêiner Docker e planejamento do projeto |
| **Gabriel Teiga**        | Desenvolvimento da integração com Slack, liderança do grupo no planejamento do projeto |
| **Igor Marcel**          | Planejamento e desenvolvimento do Front-end e branding visual do projeto |
| **Francisco Rotilli**    | Suporte no desenvolvimento do Front-end e planejamento do projeto |
| **Lucas Pinheiro**       | Desenvolvimento da integração da API com a OpenAI e suporte no planejamento do projeto |

---
