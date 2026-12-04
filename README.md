<div align="center">

# Delphi 7 and TypeScript

Português | [English](README.en.md)

Aplicação Delphi 7 que **compila e executa scripts TypeScript** chamando o `tsc` e o Node.js como processos externos.

![Delphi](https://img.shields.io/badge/Delphi_7-EE1F35?style=for-the-badge&logo=delphi&logoColor=white)
![Object Pascal](https://img.shields.io/badge/Object_Pascal-1F5C99?style=for-the-badge&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

</div>

## Sobre

Projeto de estudo de integração entre um sistema desktop legado e o ecossistema JavaScript. O usuário escolhe um arquivo `.ts`; o programa compila para JavaScript e roda o resultado no Node.js, como forma de reaproveitar scripts modernos a partir do Delphi.

## Como funciona

O projeto tem duas versões da mesma ideia:

- **`uDelphiAndTS`**: usa `ShellExecute` para chamar o `tsc` e depois abrir o `.js` gerado com o `node.exe`.
- **`uDelphiAndTS2`**: compila com `tsc --outDir`, espera o arquivo `.js` aparecer e então inicia o Node com `CreateProcess`, configurando `TStartupInfo` e aguardando o fim do processo com `WaitForSingleObject`.

O `index.ts` do repositório é um script de exemplo para o teste.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Delphi 7 / Object Pascal | Formulários VCL e `TOpenDialog` para escolher o script |
| Windows API | `ShellExecute`, `CreateProcess`, `TStartupInfo`, `TProcessInformation` e `WaitForSingleObject` |
| StrUtils | Montagem dos caminhos e nomes de arquivo |
| TypeScript + Node.js | Compilação com `tsc` e execução do JavaScript gerado |

## Como executar

Requer Node.js e TypeScript instalados globalmente (`npm i -g typescript`). Abra `prjDelphiAndTS.dpr` no Delphi 7, compile e execute. Depois selecione um arquivo `.ts`, como o `index.ts` do repositório.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
