# TAP -- Termo de Abertura do Projeto

**Projeto:** ZooManager Mobile\
**Aluno:** Vinicius Gomes da Cruz

## Visão e Objetivo

Desenvolver individualmente um sistema mobile para gerenciamento de
animais de zoológicos, substituindo registros manuais por uma solução
digital segura, centralizada e com funcionamento offline.

O projeto seguirá o padrão técnico obrigatório: aplicativo em React
Native + Expo, API em NestJS com PostgreSQL e Prisma, uso de SQLite no
dispositivo, autenticação com JWT, controle de acesso RBAC,
sincronização push/pull, upload de arquivos, mínimo de quatro entidades,
testes automatizados e integração contínua (CI).

## Justificativa

A gestão manual de dados em zoológicos dificulta a organização das
informações, aumenta a chance de erros e limita a tomada de decisões
baseada em dados. Uma solução mobile integrada permitirá maior
agilidade, confiabilidade e rastreabilidade das informações,
contribuindo para a melhoria dos processos administrativos e do
acompanhamento dos animais.

## Escopo Inicial

Cadastro de animais, recintos e registros clínicos; controle de usuários
com perfis (RBAC); upload de imagens e documentos; funcionamento offline
com sincronização posterior.

**Entidades mínimas:** Usuário, Animal, Recinto e Registro Clínico.

## Recursos

Computador pessoal, ambiente de desenvolvimento com Node.js, Expo,
NestJS, PostgreSQL e Prisma, além de repositório GitHub para
versionamento, testes e configuração de pipeline de CI.

## Restrições

O projeto será desenvolvido individualmente, utilizando obrigatoriamente
as tecnologias definidas pelo curso e respeitando os prazos acadêmicos
estabelecidos para as entregas avaliativas ao longo do ano.

## Riscos

Destacam-se a complexidade técnica da sincronização offline entre SQLite
e API, a curva de aprendizado das tecnologias adotadas e a gestão do
tempo para conciliar estudo e desenvolvimento.

## Condições de Sucesso

O projeto será considerado concluído com sucesso se utilizar todas as
tecnologias obrigatórias, apresentar autenticação segura e controle de
perfis, permitir uso offline com sincronização funcional, possuir testes
automatizados e CI configurado, e atender aos requisitos definidos
dentro dos prazos estabelecidos.
