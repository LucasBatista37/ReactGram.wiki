## :inbox_tray: Instalação e Execução

### 1. Clonar o repositório

```bash
git clone https://github.com/LucasBatista37/ReactGram.git
cd reactgram
```

### 2. Estrutura de Pastas

```
reactgram/
│── backend/
│    ├── package.json
│    ├── .env
│    └── ...
│
├── frontend/
│    ├── package.json
│    └── ...
└── README.md
```

### 3. Configurar Variáveis de Ambiente 1. 

Na pasta `backend`, crie um arquivo chamado `.env` no mesmo nível de `package.json`. 2. Copie o conteúdo de `.env.example` e substitua pelos valores reais. Exemplo:

```bash
   PORT=5000
   DB_USER=SEU_USUARIO 
   DB_PASSWORD=SUA_SENHA
   JWT_SECRET=SUA_CHAVE_SECRETA
```

### 4. Instalar Dependências

#### 4.1. Backend

```bash
cd backend
npm install
```

ou

```bash
yarn
```

#### 4.2. Front-end

```bash
cd ../frontend
npm install
```

ou

```bash
yarn
```

### 5. Executar o Projeto

#### 5.1. Backend

Volte à pasta do back-end:

```bash
cd ../backend
npm run server
```

ou

```bash
yarn dev
```

#### 5.2. Front-end

Abra outro terminal ou outra aba:

```bash
cd ../frontend
npm run dev
```

ou

```bash
yarn start
```

Agora, você deve ter o **back-end** rodando em `http://localhost:5000` e o **front-end** em `http://localhost:5173`.
