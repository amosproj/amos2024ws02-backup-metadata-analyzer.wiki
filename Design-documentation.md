# General overview

## Main modules

* Typescript backend (NestJS)
* Typescript brontend (Angular)
* Python backup analyzing module

All these modules are combined into a NX monorepo.

## Databases
* Analyzer Database containing the raw backup data (primarily used for development purposes to have some source database)
* Backend Database containing the processed output

## Communication
Analyzing and backend modules provide REST APIS
Frontend gets data by accessing backend REST API

## Containerization
All apps have dockerfiles provided, creating the possibility of simple building and deployment

![Architecture design diagram](https://github.com/amosproj/amos2024ws02-backup-metadata-analyzer/blob/main/Documentation/AMOS%20%232%20WebApp%20Architecture%20Diagram%20V02.jpg?raw=true)