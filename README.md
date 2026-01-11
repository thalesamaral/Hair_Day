<div align="center">
  <h1>Hair Day</h1>
  <p>
    Aplicativo web para agendamento de horários em barbearias
  </p>

  <p>
    <a href="#️-tecnologias">Tecnologias</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
    <a href="#-projeto">Projeto</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
    <a href="#-estrutura">Estrutura</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
    <a href="#-api">API</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
    <a href="#️-configuração">Configuração</a>
  </p>

  <p>
    <img alt="Preview do projeto" src=".github/preview.png" width="75%">
  </p>
</div>

---

## 🛠️ Tecnologias

- HTML
- CSS
- JavaScript (ES Modules)
- Webpack
- Babel
- JSON Server
- Day.js

---

## 💡 Projeto

O **Hair Day** é uma aplicação web de agendamento de horários para uma barbearia.  
Ela permite que clientes escolham uma data, visualizem horários disponíveis e realizem agendamentos de forma dinâmica, com integração a uma API simulada.

Layout de referência **Figma**: https://www.figma.com/community/file/1360316357733167308

### Funcionalidades

- Seleção de data para agendamento
- Listagem dinâmica de horários disponíveis
- Separação dos horários por período (manhã, tarde e noite)
- Bloqueio automático de horários já ocupados
- Validação de horários passados
- Criação de novos agendamentos via API
- Listagem dos agendamentos do dia
- Cancelamento de agendamentos
- Atualização automática dos horários ao mudar a data

### Aplicação

- Consumo de API REST no frontend
- Manipulação avançada de datas e horários
- Empacotamento e build de aplicações web
- Simulação de backend com JSON Server
- Separação de responsabilidades (services, UI, regras de negócio)

---

## 📁 Estrutura

```
src/
├── assets/
├── libs/            # Configuração de bibliotecas (dayjs)
├── modules/         # Lógica de carregamento e renderização
│   ├── form/
│   └── schedules/
├── services/        # Comunicação com a API (fetch)
├── styles/
├── utils/
└── main.js          # Entry point da aplicação
```

---

## 🌐 API

O projeto utiliza uma API local criada com **json-server**, executando em:
[http://localhost:3333](http://localhost:3333)

Ela fornece endpoints para:

- Criar agendamentos
- Listar agendamentos por dia
- Remover agendamentos

Exemplo de estrutura de um agendamento:

```json
{
  "id": "uuid",
  "client": "John Doe",
  "date": "2025-02-01T14:00:00.000Z"
}
```

---

## ⚙️ Configuração

### 1. Instalar dependências

```bash
npm install
```

### 2. Iniciar a API simulada

```bash
npm run server
```

Será iniciada em:

```
http://localhost:3333
```

### 3. Iniciar a aplicação

```bash
npm run dev
```

Será iniciada em:

```
http://localhost:8080
```

---

### 📦 Build para produção

Para gerar a versão final otimizada:

```bash
npm run build
```

Os arquivos finais serão gerados na pasta `dist`.

---

<br>

## 👨‍💻 Créditos

Thales Amaral Lima.

Aplicação desenvolvida na Formação Fullstack da Rocketseat.
