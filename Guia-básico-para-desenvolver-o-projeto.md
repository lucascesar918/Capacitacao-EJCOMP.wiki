# Overview dos Arquivos de Configuração

Existem, por enquanto, dois arquivos principais de configuração: `package.json` e `tsconfig.json`. Um é o arquivo de configuração do Node e o outro do TypeScript, respectivamente. Felizmente, existem poucos pontos importantes pra se notar no arquivo de configuração de cada um.

Antes de tudo, no projeto, quando for desenvolver lembrem de rodar `npm install`. Dessa forma, serão instaladas todas as dependências necessárias para o desenvolvimento.

## Configuração do Node

### Scripts

Existe o seguinte trecho:

```json
"scripts": {
    "dev": "npx lite-server",
    "test": "echo \"Nenhum teste foi criado\" && exit 1",
    "build": "tsc",
    "watch": "tsc --watch"
}
```

Com ele, é possível rodar e testar o projeto, então cada um é rodado da seguinte forma:

```bash
npm run script

# Exemplo:
npm run dev
```

Onde cada script tem um propósito:

- ```dev```: roda o servidor pro site ser testado em tempo real, quando algum arquivo for alterado ele já builda automaticamente
- ```test```: ainda não existem testes (e provavelmente não vão ser incluídos na capacitação), então não se preocupem
- ```build```: builda o projeto uma única vez, importante pra saber se o projeto está funcionando ou não
- ```watch```: funciona de forma similar ao build, mas enquanto estiver rodando ficará buildando quando um arquivo do projeto for alterado

### Dependências

Dependências são aqueles pacotes que precisamos pra rodar o projeto, pois não desenvolvemos e pegamos de um meio externo (nesse caso, dos repositórios do npm). Nessas dependências existem dois tipos:

- _dependencies_: dependências que o site precisa pra funcionar no navegador depois de pronto
- _devDependencies_: dependências que serão utilizadas somente no ambiente de desenvolvimento

Por enquanto ainda não há nenhuma dependência que será servida somente para o usuário, então no código só estão inclusas as dependências de desenvolvimento:

```json
"devDependencies": {
    "lite-server": "^2.6.1",
    "typescript": "^6.0.3"
}
```

Todas essas dependências são baixadas e instaladas no diretório `/node_modules`, por isso não devem ser incluídas nos commits pro repositório do GitHub. Mas não precisa se preocupar com isso, pois já adicionei os arquivos que não devem ir pro repositório remoto no `.gitignore` (recomendo dar uma olhada e pesquisada por conta de vocês).

## Configuração do TypeScript

A configuração do TypeScript não tem tantos pontos interessantes, mas um deles é necessário saber: diretórios de compilação.

```json
"compilerOptions": {
    // File Layout
    "rootDir": "./scripts",
    "outDir": "./build",
...
```

- rootDir: diretório onde são pegos os arquivos .ts para serem compilados para .js
- outDir: diretório onde irão os arquivos relacionados à compilação do TypeScript

É de suma importância que o `/scripts` seja mandado para o repositório assim como atualizado, mas também deve se tomar cuidado para NÃO mandar nada do `/build` para o repositório. Mas, novamente, é algo que o `.gitignore` já está checando, então vão precisar se esforçar para cometer esse erro.

# Rodando o Projeto

Esse processo foi padronizado e facilitado pelo Node (explícito no `package.json`), então como os scripts já foram explicados, agora só vou dar exemplos práticos de quando usar cada:

- `npm run dev`: Use quando estiver desenvolvendo o projeto, assim conforme você for desenvolvendo, o Node fará o build e servirá o projeto atualizado no seu navegador.
- `npm run build`: Use quando quiser só testar se o projeto está compilando normalmente ou não.
- `npm run watch`: Use quando quiser testar de maneira contínua se o projeto está compilando ou não. Útil para obter constantemente atualizações mais precisas sobre erros no projeto (mas geralmente o linter do ambiente de desenvolvimento de vocês vai dar conta do recado, então acaba sendo só um recurso adicional e provavelmente vocês nem vão usar).
- `npm run test`: Por enquanto não serve pra nada (além de dizer que não existem testes desenvolvidos para o projeto. Caso surja a curiosidade de vocês, aconselho procurar sobre testes de software.