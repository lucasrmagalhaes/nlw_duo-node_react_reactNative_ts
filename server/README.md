# Server

## Banco de dados local

O banco SQLite (`src/database/db.sqlite`) **não é versionado**. Para gerá-lo localmente:

1. Instale as dependências:

```
npm install
```

2. Crie o arquivo `.env` a partir do exemplo (ele define o `DATABASE_URL` apontando para `src/database/db.sqlite`):

```
cp .env.example .env
```

3. Rode as migrations do Prisma (cria o arquivo do banco e aplica o schema de `prisma/schema.prisma`):

```
npx prisma migrate dev
```

Depois disso, suba a API com:

```
npm run dev
```

## Comandos usados durante o desenvolvimento

```
npm init -y
```

```
npm install express
```

```
node src/server.mjs
```

```
http://localhost:3333/ads
```

```
npm i typescript -D
```

```
npm i --save-dev @types/express
```

```
npx tsc --init 
```

```
npm run build
```

```
npm i ts-node-dev -D
```

```
npm i prisma -D
```

```
npx prisma init -h
```

```
npx prisma init --datasource-provider SQLite
```

settings json
```
"[prisma]": {
    "editor.formatOnSave": true
}
```

```
npx prisma migrate dev
```

```
npx prisma studio

http://localhost:5555/
```

```
npm i @prisma/client
```

```
npm i cors
```

```
npm i --save-dev @types/cors
```

```
taskkill /F /IM node.exe
```