# Workshop NodeJS and TypeScript

## 1. Setup project with TypeScript

Install TypeScript as Global
```
$npm install -g typescript
```

Create Project
```
$mkdir demo-rest-ts
$cd demo-rest-ts

$npm init -y
```

Install TypeScript in NodeJS
```
$npm install --save-dev typescript ts-node
```

Initial TypeScript
```
$tsc --init
```

Install express and express's type
```
$npm install -S express
$npm install -D @types/express
```
## 2. Create Server with TypeScript

File `server.ts`
```
import express, { Request, Response } from "express";
const app = express();
const port = 3000;

app.get("/", (req: Request, res: Response) => {
  res.send("Hello World!");
});

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`);
});
```

Run
```
$tcs
$node dist/server.js
```

Config file `package.json`
```
"scripts": {
    "dev": "ts-node server.ts",
    "start": "tsc --outDir ./dist && node ./dist/server.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  }
```

Or run with dev mode
```
$npm run dev 
```

Or run with production mode
```
$npm run start
```

