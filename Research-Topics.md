# Monorepo Tools Research

Comparison of features of various monorepo tools to help us make informed decisions about our own technical direction.

| Tool                                 | Language Focus                                                                                                  |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| [Nx](https://nx.dev/)                | JavaScript/TypeScript, can support other languages through plugin system but doesn't seem to happen in practice |
| [bazel](https://bazel.build/)        | C++, Java but all languages supported to some degree through community rules                                    |
| [pants](https://www.pantsbuild.org/) | Python, Go, Java, Scala, Shell, and Docker                                                                      |
| [plz](https://please.build/)         | Python, Java, Go, C, C++                                                                                        |
| [rush](https://rushjs.io/)           | JavaScript/TypeScript                                                                                           |
| [turborepo](https://turborepo.org/)  | JavaScript/TypeScript                                                                                           |
| [lerna](https://lerna.js.org/)       | JavaScript/TypeScript                                                                                           |
| [bit](https://bit.dev/)              | JavaScript/Typescript                                                                                           |


## Repo metadata storage
How should we store metadata about the monorepo? The metadata should be able to answer the following questions:
    -   What projects exist?
    -   What are their paths?
    -   What plugins do they need?


## Repo Initialization
How should we initialize a monorepo? What about adding to an existing monorepo?


| Tool      | Command                   | Arguments                                                                                                     | Notes                              |
| --------- | ------------------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| nx        | `create-nx-app`           | allPrompts, appName, ci, cli, defaultBase, interactive, name, nxCloud, packageManager, preset, style, version | Similar to other create-* commands |
| bazel     | no initialization command | N/A                                                                                                           | assumes configuration exists       |
| pants     |                           |                                                                                                               |                                    |
| plz       |                           |                                                                                                               |                                    |
| rush      |                           |                                                                                                               |                                    |
| turborepo |                           |                                                                                                               |                                    |
| lerna     |                           |                                                                                                               |                                    |
| bit       |                           |                                                                                                               |                                    |


## Add/Remove/Discovery of Projects in Repo