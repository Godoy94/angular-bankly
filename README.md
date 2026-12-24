# Bankly — Mini Internet Banking em Angular 22

Aplicação de internet banking construída em **Angular 22** com componentes standalone, arquitetura de micro frontends (**Native Federation**), **Storybook**, testes unitários com **Vitest** e integração contínua no GitHub Actions.

![Captura de tela do Bankly](docs/screenshot.png)

## Funcionalidades

- **Extrato inteligente (`/extrato`)**: listagem de transações com cálculo automático de saldo, busca reativa com debounce (`ReactiveFormsModule` + RxJS) e filtros por tipo (todas, entradas e saídas).
- **Área Pix (`/pix`)**: rota protegida por `authGuard` para transferências rápidas.
- **Micro frontend de Cartões (`/cartoes`)**: módulo remoto federado via `@angular-architects/native-federation` (`projects/cartoes`), carregado sob demanda pelo shell `bankly`.
- **Interceptors e sessão**: `auth-interceptors`, `error-interceptor` e serviço de sessão `AuthSession`.
- **Documentação de componentes**: configuração do Storybook 10 com acessibilidade (`@storybook/addon-a11y`).

## Stack

- **Angular 22.3.4** (standalone components, lazy routes, `inject()`)
- **TypeScript 6** (modo estrito) e **SCSS**
- **Native Federation** (`@angular-architects/native-federation`)
- **Vitest 5** + **jsdom** via `@angular/build:unit-test`
- **ESLint 10** + **angular-eslint 22**
- **Storybook 10**
- **GitHub Actions** (Node 22)

## Estrutura de pastas

```text
.
├── projects/cartoes/          # Micro frontend remoto (Cartões)
├── src/
│   ├── app/
│   │   ├── core/              # Header, guards, interceptors, models e services
│   │   └── features/          # Extrato, Pix e ponte de Cartões
│   └── styles/                # Tokens SCSS e estilos globais
├── .storybook/                # Configuração do Storybook
├── docs/screenshot.png        # Captura de tela da aplicação
└── .github/workflows/ci.yml   # Pipeline de CI (lint, test, build)
```

## Como executar

```bash
# Instalar dependências
npm install --legacy-peer-deps

# Rodar em desenvolvimento
npm start

# Rodar o linter
npm run lint

# Rodar os testes unitários (sem watch)
npm test

# Gerar build de produção (shell e remote)
npm run build
npx ng build cartoes

# Abrir Storybook
npm run storybook
```
