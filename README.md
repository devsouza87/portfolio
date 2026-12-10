<div align="center">

# Portfólio — Cesar Augusto

**Desenvolvedor Full Stack | React · Next.js · TypeScript · Node.js**

Um espaço para apresentar meus projetos, compartilhar minha evolução como desenvolvedor e facilitar o contato profissional.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=20232A)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

</div>

---

## Sobre o projeto

Este repositório contém o código-fonte do meu portfólio pessoal. O site foi desenvolvido para reunir, em um único lugar, uma apresentação sobre mim, minhas principais habilidades e os projetos que venho construindo.

A proposta é manter uma vitrine profissional simples e objetiva, que permita conhecer um pouco do meu trabalho e acessar as aplicações e seus respectivos repositórios.

## Funcionalidades

- **Apresentação:** seção com informações sobre minha trajetória e atuação na área de desenvolvimento.
- **Habilidades:** tecnologias e ferramentas com as quais trabalho ou venho aprofundando meus conhecimentos.
- **Projetos:** cards com descrição, imagem e links para a aplicação e seu repositório.
- **Contato:** formulário para envio de mensagens por e-mail.
- **Layout responsivo:** interface adaptada para diferentes tamanhos de tela.
- **Navegação por seções:** acesso rápido às áreas principais do portfólio.

## Tecnologias utilizadas

| Tecnologia | Utilização |
| --- | --- |
| [Next.js](https://nextjs.org/) | Framework React e estrutura da aplicação |
| [React](https://react.dev/) | Construção da interface |
| [TypeScript](https://www.typescriptlang.org/) | Tipagem estática |
| [Tailwind CSS](https://tailwindcss.com/) | Estilização |
| [shadcn/ui](https://ui.shadcn.com/) | Base para componentes de interface |
| [Base UI](https://base-ui.com/) | Primitivos acessíveis para componentes |
| [React Hook Form](https://react-hook-form.com/) | Gerenciamento do formulário de contato |
| [Zod](https://zod.dev/) | Validação dos dados do formulário |
| [Resend](https://resend.com/) | Envio das mensagens de contato |
| [Lucide React](https://lucide.dev/) e [React Icons](https://react-icons.github.io/react-icons/) | Ícones |

## Como executar localmente

### Pré-requisitos

- Node.js e npm instalados.
- Uma chave de API do [Resend](https://resend.com/) para testar o envio do formulário de contato.

### 1. Clone o repositório

```bash
git clone https://github.com/devsouza87/portfolio-main.git
```

### 2. Acesse a pasta do projeto

```bash
cd portfolio-main
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Configure as variáveis de ambiente

Crie um arquivo `.env.local` na raiz do projeto e adicione sua chave do Resend:

```env
RESEND_API_KEY=sua_chave_api
```

> **Importante:** não compartilhe sua chave de API nem envie o arquivo `.env.local` para o GitHub. Mantenha as credenciais em variáveis de ambiente.

### 5. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no navegador.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o ambiente de desenvolvimento |
| `npm run build` | Gera a versão de produção |
| `npm run start` | Inicia a aplicação em modo de produção |
| `npm run lint` | Executa a análise estática com ESLint |

## Estrutura do projeto

```text
src/
├── app/
│   ├── actions/
│   │   └── send-email.ts      # Server Action para envio de e-mails
│   ├── globals.css            # Estilos globais e tema
│   ├── layout.tsx             # Layout raiz e metadados
│   └── page.tsx               # Página principal
├── components/
│   ├── ui/                    # Componentes reutilizáveis de interface
│   ├── AboutSection.tsx       # Apresentação e habilidades
│   ├── ContactSection.tsx     # Formulário e canais de contato
│   ├── NavBar.tsx             # Navegação principal
│   └── ProjectsSection.tsx    # Exibição dos projetos
├── lib/
│   └── utils.ts               # Utilitários
└── schemas/
    └── contact.ts             # Schema de validação do contato
```

## Projetos em destaque

Os projetos são apresentados diretamente na seção **Projetos** do site. Entre eles está o **Web Carros**, uma plataforma para compra, venda e exibição de veículos.

- **Web Carros:** [Acessar aplicação](https://webcarros.cesaraugusto.dev/) · [Repositório no GitHub](https://github.com/devsouza87/web-carros)

Novos projetos serão adicionados conforme forem concluídos.

## Contato

Estou aberto a conversas, oportunidades e colaborações.

- **E-mail:** [contato@cesaraugusto.dev](mailto:contato@cesaraugusto.dev)
- **LinkedIn:** [linkedin.com/in/ocesaraugusto87](https://www.linkedin.com/in/ocesaraugusto87/)
- **WhatsApp:** [+55 27 9 9748-9072](https://wa.me/5527997489072)

---

<div align="center">

Desenvolvido por **Cesar Augusto**.

</div>
