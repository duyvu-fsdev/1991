# 1991

**1991** is a pub management application, built as a full-stack project with **Ionic Angular (frontend)**, **Node.js + Express (backend)** and **SQL Server (database)**.

---

## 1. Project Setup

### 1.1 Initialize Project

- The proposed project structure is as follows:

```
1991 (root)
├── backend
└── frontend
```

- Initialize Git repository

```
git init
```

- Create `README.md`
- Create `.gitignore`

### 1.2 Initialize Backend

#### 1.2.1 Basic Setup

- Create `backend` folder
- Run `npm init -y`
- Install basic packages:

```bash
npm install express dotenv cors body-parser
npm install -D typescript ts-node nodemon @types/node @types/express @types/cors
```

- Initialize TypeScript config:

```bash
npx tsc --init
```

```json
#tsconfig.json

{
  "compilerOptions": {
    "target": "ES6",
    "module": "commonjs",
    "allowJs": true,
    "outDir": "./build",
    "rootDir": "./src",
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "skipLibCheck": true
  }
}

```

- Create `src/index.ts` with a simple Hello World server

```ts
#src / index.ts;

import express, { Request, Response } from "express";
import dotenv from "dotenv";
import cors from "cors";
import bodyParser from "body-parser";

dotenv.config();
let app = express();
let port = process.env.PORT;

app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true }));

const options: cors.CorsOptions = {
  origin: true,
  credentials: true,
};
app.use(cors(options));
app.get("/", (req: Request, res: Response) => {
  return res.status(200).send({ response: "Hello world ! I'm 1991" });
});

app.listen(port, () => {
  console.log(`Server listening on port ${port}`);
  console.log("_________________________________");
});
```

- Update `package.json` scripts :

```json
"scripts": {
    ...
   "dev": "nodemon src/index.ts"
}
```

- Create `.env` (I will use the `.env.example` file instead when pushing but in reality we use the `.env` file)

```env
PORT=8080
```
