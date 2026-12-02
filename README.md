<div align="center">

# Catálogo de Produtos — PWA

**Frontend em HTML, CSS e JavaScript puro para consumir a API de produtos.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)

</div>

## Sobre

Aplicação web responsiva e instalável que consome a [API de Produtos](https://github.com/JGOliveiraQ/fullstackproject-backend). Permite cadastrar, listar, buscar por ID, editar e excluir produtos, com atualização imediata da lista.

O projeto não usa framework nem etapa de build: é composto por HTML, CSS e JavaScript modules, com **Web App Manifest** e **Service Worker** para funcionar como PWA.

## Funcionalidades

- Listagem de produtos em cards.
- Cadastro de produtos com nome, categoria, preço e estoque.
- Edição de produtos existentes.
- Exclusão com confirmação.
- Busca de produto por ID.
- Mensagens de sucesso e de erro.
- Layout responsivo.
- Instalação como PWA e cache de arquivos estáticos.

## Estrutura

```text
.
├── index.html          # Estrutura da aplicação
├── style.css           # Estilos e responsividade
├── app.js              # Consumo da API e manipulação do DOM
├── manifest.json       # Metadados da PWA
├── sw.js               # Service Worker
└── icon.svg            # Ícone da aplicação
```

## Como executar

### Pré-requisitos

- Node.js (para usar o `serve`) ou a extensão **Live Server** do VS Code
- Backend em execução

### 1. Suba o backend

```bash
cd fullstackproject-backend
npm install
npm run dev
```

### 2. Sirva o frontend

```bash
cd fullstackproject-frontend
npx serve .
```

Abra o endereço informado pelo `serve` (normalmente `http://localhost:3000` ou `http://localhost:5000`).

> Não abra o `index.html` diretamente pelo protocolo `file://`: o Service Worker e o manifest exigem HTTP/HTTPS.

## Configuração da API

Por padrão, o app usa `http://localhost:3000/produtos`. Para apontar para outra API, defina `window.API_URL` antes de carregar `app.js`:

```html
<script>
  window.API_URL = "https://sua-api.exemplo.com/produtos";
</script>
<script src="app.js"></script>
```

Alternativamente, altere a constante no início de `app.js`:

```js
const API_URL = window.API_URL || "http://localhost:3000/produtos";
```

## Endpoints utilizados

| Ação | Método | Rota |
|---|---|---|
| Listar produtos | `GET` | `/produtos` |
| Buscar por ID | `GET` | `/produtos/:id` |
| Cadastrar | `POST` | `/produtos` |
| Atualizar | `PUT` | `/produtos/:id` |
| Excluir | `DELETE` | `/produtos/:id` |

## PWA

- `manifest.json` define nome, cores, ícone e modo `standalone`.
- `sw.js` faz cache dos arquivos estáticos para carregamento offline da interface.
- O navegador exibe a opção **Instalar aplicativo** quando os requisitos são atendidos.
- O Service Worker exige HTTPS ou `localhost`.

## Deploy

Por ser um site estático, pode ser publicado em:

- **Vercel** (framework: Other; output: raiz do projeto)
- **Netlify**
- **GitHub Pages**
- Qualquer servidor HTTP estático

Lembre-se de definir `window.API_URL` (ou editar `API_URL`) para a URL pública do backend e garantir que o CORS do backend permita a origem do frontend.

## Licença

Projeto acadêmico desenvolvido para fins de estudo.
