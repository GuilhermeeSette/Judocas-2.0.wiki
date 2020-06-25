# Judocas 2.0

### Mantenedores:

|      Nome        |    TIA    |
|------------------|-----------|
| Bruno Fiore      | 31700713  |
| Felipe Pena      | 31709850  |
| Guilherme Sette  | 41783441  |
| Luiz Henrique    | 41719468  |
| Rafael Pereira   | 31647898  |


## Indicie
------------------------------------
* 1.[ Introdução](#1-introdução)
     * 1.1 Histórico de versões
     * 1.2 Objetivo do documento
     * 1.3 Escopo do produto
     * 1.4 Informações técnicas do software
* 2.[ Requisitos do sistema](#2)
     * 2.1 Requisitos funcionais
     * 2.2 Requisitos Não funcionais
* 3.[ Regras de negócio](#3)
* 4.[ Diagramas](#4)
     * 4.1 Diagrama de Classes
     * 4.2 Diagrama de Casos de uso
          * 4.2.1 Formulário do Diagrama de Casos de uso
     * 4.3 Diagrama de Sequência da promoção de Aluno/Professor
* 5.[ Documentação](#5)
     * 5.1 Arquitetura
     * 5.2 Cronograma
     * 5.3 Checklist
* 6.[ Protótipo](#6)
     * 6.1 Protótipo de Alta
* 7.[Qualidade de Software](#7)
     * 7.1 Qualidade de Servidor
     * 7.2 Dashboard Codacy
------------------------------------

## 1. Introdução

### 1.1 Histórico de versões

| RESPONSÁVEL        |    Descrição               |   Data/Versão    |
|--------------------|----------------------------|------------------|
| Felipe Pena Sales  |  Criação dos documentos    |10/03/2020 / 1.0  |
| Rafael Pereira da Silva  |  Adição das regras de negócio e ajuste dos elementos do indicie  |22/03/2020 / 1.1  |
| Bruno Fiore Negreiros  |  Adição dos diagramas  |23/03/2020 / 1.2  |
| Felipe Pena Sales  |  Finalização dos requisitos  |05/04/2020 / 1.3  |
| Rafael Pereira da Silva  |  Adição de Check Status nos Requisitos Funcionais  |21/05/2020 / 1.4  |
| Bruno Fiore Negreiros  |  Atualização dos Diagramas  |23/05/2020 / 1.5  |
| Bruno Fiore Negreiros  |  Revisão Geral de Coerência  |23/06/2020 / 1.6  |
### 1.2 Objetivo do documento
Este documento contempla as informações relevantes relacionadas à construção da aplicação web Judocas 2.0. Ele será utilizado pela equipe de desenvolvedores, durante a fase de desenvolvimento do sistema, além de servir de fonte de consulta para os demais integrantes do grupo ao longo do projeto.

### 1.3 Escopo do produto
O produto/software nomeado de Judócas 2.0 é uma aplicação web de controle da Federação de Judô do estado de *.
O sistema tem como missão melhorar o fluxo de cadastro e de gerenciamento dos alunos, professores e entidades que pertencem a federação de Judô do estado.
Deste modo tem como principal objetivo:
   *Promover um melhor controle dos federados.  


### 1.4 Informações técnicas do software
------------------------------------
-> Repositório: [GitHub](https://github.com/GuilhermeeSette/Judocas-2.0)

-> Ambiente de Produção: [App](https://judocas.herokuapp.com/)

-> Board de Gerenciamento: [Board](https://github.com/GuilhermeeSette/Judocas-2.0/projects/1)

### Stack
---
- Ruby on Rails
- HTML
- CSS
- JavaScript
- PostgreSQL

Hospedado em [Heroku](www.heroku.com)
&nbsp;

### Setup local
---
> É preciso ter postgreSQL instalado em sua máquina.

No arquivo `database.yml` mudar os campos `username` e `password` para as credenciais de seu banco.

`git clone <url_projeto>`

`bundle install`

`rails db:setup`

`rails db:migrate`

`rails server


## 2. Requisitos do sistema

### 2.1 Requisitos funcionais

* - [x] O sistema devera informar a quantidade de alunos por cor de faixa.

* - [x] O sistema devera permitir que os usuários realize um cadastro de judocas. 

* - [ ] O sistema devera distinguir os judocas entre alunos e professores.

* - [x] O sistema devera permitir que os usuários cadastre entidades. 

* - [x] O sistema devera permitir que os usuários editem as informações de professores. 

* - [x] O sistema devera permitir que os usuários editem as informações de alunos. 

* - [x] O sistema devera permitir que os usuários editem as informações de entidades. 

* - [ ] O sistema deve criar um código único por judoca. 

* - [ ] O sistema deve criar um código único por entidade. 

* - [x] O sistema deve listar os professores e informar a quantidade de alunos para cada professor. 

* - [x] O sistema deve listar as entidades e informar a quantidade de alunos para cada entidade. 

* - [x] O usuário do sistema poderá fazer buscas dos alunos. 

* - [x] O usuário do sistema poderá fazer buscas dos professores.

* - [x] O usuário do sistema poderá fazer buscas dos entidades.

* - [x] O sistema permitirá que alunos virem professores.

* - [ ] O sistema permitirá que professores também virem alunos.

* - [x] O sistema informará a cor da faixa de cada Aluno.  

* - [ ] Ao editar a faixa do Aluno ou do professor o sistema deverá atualizar o registro CBJ(registro da Confederação Brasileira de Judô).  

* - [x] O usuário do sistema poderá informar observação sobre os alunos. 

### 2.2 Requisitos Não funcionais
* O sistema deve garantir a integridade e segurança das informações pessoais dos alunos, professores e entidades.

* O sistema deve segmentar as permissões de acesso entre os usuários comuns e usuários administradores.

* O sistema terá uma interface simples e auto-explicativa.

* O sistema deve oferecer uma boa usabilidade ao usuário Final.

* O sistema deve garantir uma boa performance ao usuário Final.

* O sistema deve possuir uma boa qualidade de SOFTWARE, medido pelo Codacy.

* O sistema deve possuir uma boa qualidade do servidor.

* O sistema será uma aplicação web, onde para acessa-lo será necessário ter o link da aplicação e preencher as credenciais de usuário. 


## 3. Regras de negócio
* Existira um perfil de usuário: Usuário Comum (UC).

* O Usuário comum será capaz de cadastrar, pesquisar, editar e/ou inativar os dados de alunos, professores e entidades, e de emitir a carteirinha de filiado à Federação Piauiense de Judô tanto de alunos como de professores.

* Entidades são os estabelecimentos que usarão o sistema JitaKyoei.

* Professores também podem ser alunos.

* Os alunos devem possuir as seguintes informações cadastrais: ID, nome, registro CBJ, telefone 1, telefone 2, e-mail, CPF, RG, órgão emissor RG, rua da residência, número da residência, bairro da residência, estado, cidade, CEP e um campo de observações opcional

* Os professores devem possuir as seguintes informações cadastrais: ID, nome, registro CBJ, telefone 1, telefone 2, e-mail, CPF, RG, órgão emissor RG, rua da residência, número da residência, bairro da residência, estado, cidade, CEP e um campo de observações opcional

* As entidades devem possuir as seguintes informações cadastrais: nome, CNPJ, telefone 1, telefone 2, rua do estabelecimento, número do estabelecimento, bairro do estabelecimento, cidade, estado e CEP

* A faixa de um aluno ou professor deve ser alterada manualmente pelo Usuário Comum responsável, após o discente se provar apto para o avanço de faixa.

* Os campos de CPF, CNPJ e CEP fornecidos no momento do cadastro devem ser validados pelo aplicativo quanto à sua formatação antes de serem aceitos pelo sistema.

* O registro de faixa dos alunos deve conter a cor e a data da entrega dela.

## 4. Diagramas

### 4.1 [Diagrama de Classes](https://drive.google.com/file/d/1Z1swi1NGj-TBwoPz--yH3UHymghfqCvG/view?usp=sharing)

### 4.2 [Diagrama de Casos de Uso](https://drive.google.com/file/d/1MnOX_hX8GK-ODAzMunZPDaB5crK7T6Jj/view?usp=sharing)
#### 4.2.1 [formulário de Casos de Uso](https://drive.google.com/file/d/1WQhTWEmp6o376sRmuQYDlhd4kRY64H8H/view?usp=sharing)

### 4.3 [Diagrama de Sequência](https://drive.google.com/file/d/1FD3r1bMKdeJ-QepfNHBcqojnfxvgcWvE/view?usp=sharing)

## 5. Documentação

### 5.1 [Arquitetura](https://drive.google.com/open?id=1WpQ8xknQmsa2wf-tZjY55T5QCm_mPtfn)
### 5.2 [Cronograma](https://drive.google.com/file/d/1c4WhU66YsfBJsermZImDrgaXIKX7dvzJ/view?usp=sharing)
### 5.3 [Checklist](https://drive.google.com/file/d/1IdwhMqohDw7ktO8bmHBWci2Oub3wT3zw/view?usp=sharing)

## 6. Protótipo

### 6.1 [Protótipo de alta fidelidade](https://drive.google.com/file/d/1QaZv5jqyTcd-Z2doF4SYJODeLwHDVlOV/view?usp=sharing) 

## 7. Qualidade de Software

### 7.1 [Qualidade de Servidor](https://drive.google.com/file/d/1N9KD1HK3fPwnenhRnHm3z9gsYUuwfrhT/view?usp=sharing)
### 7.2 [Qualidade de Software](https://app.codacy.com/manual/GuilhermeeSette/Judocas-2.0/dashboard)
`