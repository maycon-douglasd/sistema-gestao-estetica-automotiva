
# Sistema de Gestão — Estética Automotiva

Sistema web completo para gestão de estéticas automotivas, com controle de estoque, clientes, veículos, serviços, ordens de serviço, movimentações de produtos, despesas e faturamento com gráficos.

🔗 **Demo ao vivo:** [Acessar demonstração](https://estetica-automotiva-orpin.vercel.app)

> ⚠️ **Acesso à demonstração:** o ambiente é protegido por senha, pois utiliza dados reais de um cliente. Entre em contato comigo para solicitar acesso.

---

## Sobre o projeto

Este sistema foi desenvolvido para digitalizar e otimizar a rotina de uma estética automotiva, substituindo controles manuais, planilhas e anotações em papel por uma solução centralizada e acessível de qualquer dispositivo com conexão à internet.

A aplicação reúne funcionalidades administrativas e operacionais, permitindo gerenciar produtos, clientes, veículos, serviços, ordens de serviço, despesas e resultados financeiros em um único ambiente.

### Funcionalidades

- **Produtos:** cadastro de itens de estoque, com alerta automático de estoque baixo.
- **Movimentações de estoque:** registro de entradas e saídas de produtos, com atualização automática das quantidades.
- **Clientes:** cadastro e visualização dos veículos vinculados a cada cliente.
- **Veículos:** cadastro associado ao cliente, incluindo tipo, placa, modelo e cor.
- **Serviços:** catálogo dos serviços oferecidos, com seus respectivos preços.
- **Ordens de serviço:** abertura e fechamento de atendimentos, relacionando veículo, serviço e valor.
- **Despesas:** registro de gastos organizados por categoria, como produtos, funcionários e outros.
- **Faturamento:** acompanhamento do faturamento bruto, despesas e faturamento líquido, com gráficos por mês, semana e dia.
- **Uso de serviços:** acompanhamento da quantidade de serviços concluídos por veículo.

### Layout responsivo

A interface foi desenvolvida para se adaptar a diferentes tamanhos de tela, permitindo utilizar o sistema tanto em computadores quanto em dispositivos móveis.

---

## Capturas de tela

### Produtos e controle de estoque

![Produtos](screenshots/produtos.png)

### Clientes e veículos

![Clientes](screenshots/clientes.png)

### Ordem de Serviço

![Ordem de Serviço](screenshots/ordem-servico.png)

### Faturamento com gráficos

![Faturamento](screenshots/faturamento.png)

---

## Tecnologias utilizadas

**Frontend**
- React (Vite)
- Recharts (visualização de gráficos)
- CSS puro (variáveis CSS e media queries)

**Backend**
- Node.js
- Express
- PostgreSQL ([Neon](https://neon.tech))

**Deploy e infraestrutura**
- Backend: [Render](https://render.com)
- Frontend: [Vercel](https://vercel.com)
- Monitoramento de disponibilidade: [UptimeRobot](https://uptimerobot.com)

---

## Estrutura do projeto

```text
estetica-automotiva-jn/
├── backend/
│   ├── src/
│   │   ├── server.js          # Servidor Express e rotas da API
│   │   └── criarTabelas.js    # Script de criação das tabelas
│   └── package.json
└── frontend/
    ├── src/
    │   ├── Produtos.jsx
    │   ├── Clientes.jsx
    │   ├── Veiculos.jsx
    │   ├── Servicos.jsx
    │   ├── OrdemServico.jsx
    │   ├── Despesas.jsx
    │   ├── Faturamento.jsx
    │   ├── UsoServicos.jsx
    │   └── App.jsx
    └── package.json
```

---

## Rodando localmente

### Pré-requisitos

- Node.js (v18 ou superior)
- Uma instância PostgreSQL, local ou em um serviço na nuvem, como o Neon.

### Backend

Entre na pasta do backend e instale as dependências:

```bash
cd backend
npm install
```

Crie um arquivo `.env` dentro da pasta `backend` com a variável de conexão:

```env
DATABASE_URL=sua_connection_string_do_postgresql
```

Inicie o servidor:

```bash
node src/server.js
```

O backend ficará disponível em:

```text
http://localhost:3000
```

### Frontend

Em outro terminal, entre na pasta do frontend e instale as dependências:

```bash
cd frontend
npm install
```

Crie um arquivo `.env` dentro da pasta `frontend` com a URL da API:

```env
VITE_API_URL=http://localhost:3000
```

Inicie a aplicação:

```bash
npm run dev
```

O frontend ficará disponível em:

```text
http://localhost:5173
```

---

> **Observação:** este projeto foi desenvolvido para um cliente real. Por questões de privacidade, os dados utilizados no ambiente de demonstração não são disponibilizados publicamente.
