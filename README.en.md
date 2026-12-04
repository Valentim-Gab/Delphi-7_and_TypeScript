<div align="center">

# Delphi 7 and TypeScript

[Português](README.md) | English

A Delphi 7 app that **compiles and runs TypeScript scripts** by calling `tsc` and Node.js as external processes.

![Delphi](https://img.shields.io/badge/Delphi_7-EE1F35?style=for-the-badge&logo=delphi&logoColor=white)
![Object Pascal](https://img.shields.io/badge/Object_Pascal-1F5C99?style=for-the-badge&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

</div>

## About

A study project on integrating a legacy desktop system with the JavaScript ecosystem. The user picks a `.ts` file; the program compiles it to JavaScript and runs the output in Node.js, as a way to reuse modern scripts from Delphi.

## How it works

The project has two versions of the same idea:

- **`uDelphiAndTS`**: uses `ShellExecute` to call `tsc` and then opens the generated `.js` with `node.exe`.
- **`uDelphiAndTS2`**: compiles with `tsc --outDir`, waits for the `.js` file to appear and then starts Node with `CreateProcess`, setting up `TStartupInfo` and waiting for the process to finish with `WaitForSingleObject`.

The repository's `index.ts` is a sample script for testing.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Delphi 7 / Object Pascal | VCL forms and `TOpenDialog` to pick the script |
| Windows API | `ShellExecute`, `CreateProcess`, `TStartupInfo`, `TProcessInformation` and `WaitForSingleObject` |
| StrUtils | Building paths and file names |
| TypeScript + Node.js | Compiling with `tsc` and running the generated JavaScript |

## Getting started

Requires Node.js and TypeScript installed globally (`npm i -g typescript`). Open `prjDelphiAndTS.dpr` in Delphi 7, build and run. Then select a `.ts` file, such as the repository's `index.ts`.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
