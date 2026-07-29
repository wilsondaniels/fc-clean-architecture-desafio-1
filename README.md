# Clean Architecture: Use Cases para a Entidade Product

Este projeto implementa os casos de uso (CRUD) para a entidade `Product` seguindo os princípios da Clean Architecture, com foco em testes de unidade e integração.

## Requisitos

Certifique-se de ter o Node.js e o npm (ou yarn) instalados em sua máquina.

## Instalação

1.  Clone o repositório:
    ```bash
    git clone https://github.com/devfullcycle/fc-clean-architecture.git
    cd fc-clean-architecture
    ```
2.  Instale as dependências:
    ```bash
    npm install
    # ou
    yarn install
    ```

## Execução dos Testes

Para executar todos os testes (unidade e integração):

```bash
npm test
# ou
yarn test
```

Este comando irá primeiro compilar o TypeScript e depois executar todos os testes `*.spec.ts` e `*.integration.spec.ts` encontrados no projeto.

## Scripts Disponíveis

*   `npm test`: Executa todos os testes.
*   `npm run tsc`: Compila o código TypeScript.
*   `npm run dev`: Inicia o servidor de desenvolvimento (se aplicável).
