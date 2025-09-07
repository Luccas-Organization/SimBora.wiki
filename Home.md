# Trabalho-PDS

Logo do aplicativo
<img width="143" height="32" alt="logo" src="https://github.com/user-attachments/assets/0e9adaaf-a661-4672-8ec7-7baeb5317097" />

## Descrição Geral
O **Trabalho-PDS** é um sistema web com frontend em **TypeScript** e backend em **Spring Boot (Java)** ...

## Motivação
Este software foi desenvolvido como trabalho da disciplina **Processo de Desenvolvimento de Software (PDS)** ...

## Prints das Telas
- Tela inicial do SimBora:  
![pag1](https://github.com/user-attachments/assets/f9630f1a-c2b8-42c6-843f-1c7f03460a2e)
- Tela de login
![pag2](https://github.com/user-attachments/assets/0797db33-284f-4b2d-b834-beb385acdc3d)
- Tela para buscar uma atividade
![pag3](https://github.com/user-attachments/assets/003cf05b-86ae-4f42-9e36-66b05f2fa300)
- Tela do perfil do usuário
![pag4](https://github.com/user-attachments/assets/f2cdf0e0-d6e2-41eb-9711-8dc3a5199391)

# Requisitos

## Histórias do Projeto
| # | História (User Story)                                              | Status                         |
|---|---------------------------------------------------------------------|--------------------------------|
| 1 | Como usuário, quero me cadastrar para criar uma conta.             | Entregue     |
| 2 | Como usuário, quero buscar parceiros de treino.                     | Entregue     |
| 3 | Como usuário, quero enviar mensagem para outros usuários      | To do |
| 4 | Como usuário, quero ver o perfil de outros usuário | Entregue |  
| 5 | Como usuário, quero editar meu perfil | In Progress |



## Requisitos Não-Funcionais
- Autenticação via JWT com expiração adequada
- CORS configurável por ambiente
- Código revisado via Pull Request
- Qualidade do código e testes básicos

# Gestão do Projeto

## Metodologia Utilizada
Adotamos **metodologia ágil (Scrum)** com sprints curtos, revisões semanais (Review) e revisões de código via Pull Requests.

## Papéis dos Integrantes
- **Murilo e Matheus**: Desenvolvimento do frontend (login, registro, integração)
- **Luccas**: Backend (Spring Security, autenticação, JWT)
- **Leonardo e Vitor**: Integração, testes e configuração do projeto
- **Eduardo**: Documentação, pipeline CI/CD e suporte geral

## Números do Projeto
- **Sprints**: 4
  - Sprint 1 (26/07-04/08): Registro e login básico
  - Sprint 2 (06/08-15/08): ...
  - Sprint 3 (18/08-27/08): ...
  - Sprint 4 (30/08-07/09): ...
- **Encontros**:
  - Daily stand-up: 3x/semana
  - Sprint Review: fim de cada sprint
- **Gráfico Burndown**: (inserir imagem ou descrição)

## Backlog Inicial vs Final
- **Inicial**: 
- **Final**:

# Análise e Projeto do Software

## Projeto Arquitetural
imagem diagrama
O sistema segue arquitetura monolítica separando frontend (Cliente HTTP) e backend (API REST). Autenticação via JWT, segurança com Spring Security e frontend SPA em TS.

## Projeto de Componentes
### Backend
- **AutenticacaoController**: endpoints /login e /register
- **TokenService**: geração e validação de tokens JWT
- **SecurityFilter**: extrai token JWT das requisições
- **UserService**, **UserRepository**, **User (entity)**: gerenciam usuários

### Frontend
- Páginas: **Login**, **Register**, **Dashboard**
- Serviço **AuthService**: requisições de login/registro e gerenciamento do token


## Propriedades e Princípios de Projeto

# Conclusão

## Lições Aprendidas
- Importância de uma documentação bem estruturada (README, Wiki)
- Trabalhar com CI e testes reduz retrabalho
- Compreensão aprofundada da segurança no Spring Security e JWT

## Dificuldades Encontradas
- Configuração de **CORS** e regras de segurança conflitantes
- Gerenciamento de segredos (ex: `JWT_SECRET`) fora do VCS
- Ajuste de escopo ao longo das sprints sem perder qualidade