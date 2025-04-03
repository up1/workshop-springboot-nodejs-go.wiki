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
    "start": "rm -rf ./dist && tsc --outDir ./dist && node ./dist/index.js",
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

## 3. Convert to OOP
```
import express, { Application, Request, Response } from "express";

class Server {
  private app: Application;
  private port: number;

  constructor(port: number = 3000) {
    this.app = express();
    this.port = port;
    this.setupRoutes();
  }

  private setupRoutes(): void {
    this.app.get("/", this.handleRoot.bind(this));
  }

  private handleRoot(req: Request, res: Response): void {
    res.status(200).json({ message: "Hello World!" });
  }

  public start(): void {
    this.app.listen(this.port, () => {
      console.log(`Example app listening on port ${this.port}`);
    });
  }
}

// Create and start the server
const server = new Server();
server.start();
```

