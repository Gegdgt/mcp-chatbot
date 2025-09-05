# MCP Chatbot – Guía de ejecución (Windows/PowerShell)

## 0) Requisitos

- **Node.js 18+** (recomendado 20+)
- **Git** instalado
- **OpenAI API Key** válida

Verifica versiones:

```powershell
node -v
npm -v
git --version


## 1) Ubicación del proyecto

Entra a tu carpeta:

cd "C:\Users\gegdg\OneDrive\Documentos\.UVG\Anio5\Semestre2\Redes\Proyecto1_Redes\mcp-chatbot"

## 2) Instalar dependencias

npm install

## 3) Crear/asegurar .env

El archivo .env debe estar en la raíz del proyecto (junto a package.json).

Crea o reescribe .env con tu API Key:

Remove-Item .env -ErrorAction SilentlyContinue
Set-Content -Path .env -Value 'OPENAI_API_KEY=sk-proj-xxxxxxxx' -Encoding ascii -NoNewline
Get-Content .env

Probar lectura

node -e "require('dotenv').config(); console.log(process.env.OPENAI_API_KEY && process.env.OPENAI_API_KEY.slice(0,15))"

Deberia mostrar 

sk-proj-x3Ljqcf

## 4) Ejecutar el chat (modo normal)

npm start

Verás:

"Bienvenido a Chatbot MCP. Escribe "exit" para salir.

Tú: "

## 5) Ejecutar la demo MCP (Filesystem + Git)
#### 5.1 Crear carpetas de demo

mkdir ".\demo-workspace" -ErrorAction SilentlyContinue
mkdir ".\demo-workspace\demo-repo" -ErrorAction SilentlyContinue

#### 5.2 Instalar servidores MCP

npm install -g @modelcontextprotocol/server-filesystem
npm install -g @cyanheads/git-mcp-server

#### 5.3 Lanzar servidores en terminales separadas
Terminal 1 – Filesystem MCP
npx mcp-server-filesystem "C:\Users\gegdg\OneDrive\Documentos\.UVG\Anio5\Semestre2\Redes\Proyecto1_Redes\mcp-chatbot\demo-workspace"

Terminal 2 – Git MCP
npx git-mcp-server --repo "C:\Users\gegdg\OneDrive\Documentos\.UVG\Anio5\Semestre2\Redes\Proyecto1_Redes\mcp-chatbot\demo-workspace\demo-repo"

#### 5.4 Ejecutar la demo desde tu app (Terminal 3)

node src/index.js demo

Esto debe:

1. Crear README.md en demo-repo vía Filesystem MCP
2. Hacer git init, git add, git commit vía Git MCP
3. Mostrar status

Los logs JSON-RPC estarán en:

logs/mcp.log.jsonl

## 6) Problemas comunes

- ENOENT demo-workspace
Crea las carpetas antes:

mkdir ".\demo-workspace"
mkdir ".\demo-workspace\demo-repo"

- spawn npx ENOENT

        - Usa la opción de lanzar servidores manualmente (recomendada en Windows).
        - O modifica client.js para usar shell: true en spawn.

- Missing credentials (OpenAI)

        - Asegúrate que .env contenga exactamente:

OPENAI_API_KEY=sk-proj-...

        - Prueba lectura con el comando de la sección 3.

## 7) Comandos rápidos (resumen)
cd "C:\Users\gegdg\OneDrive\Documentos\.UVG\Anio5\Semestre2\Redes\Proyecto1_Redes\mcp-chatbot"
npm install

##### Crear .env
Remove-Item .env -ErrorAction SilentlyContinue
Set-Content -Path .env -Value 'OPENAI_API_KEY=sk-proj-...' -Encoding ascii -NoNewline

##### Chat normal
npm start

##### Carpetas demo
mkdir ".\demo-workspace" -ErrorAction SilentlyContinue
mkdir ".\demo-workspace\demo-repo" -ErrorAction SilentlyContinue

##### Servidores MCP
npm install -g @modelcontextprotocol/server-filesystem
npm install -g @cyanheads/git-mcp-server

##### Terminal 1
npx mcp-server-filesystem ".\demo-workspace"

##### Terminal 2
npx git-mcp-server --repo ".\demo-workspace\demo-repo"

##### Terminal 3
node src/index.js demo
