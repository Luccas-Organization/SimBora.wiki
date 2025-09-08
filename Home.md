# SimBora – Documentação do Projeto

<img width="180" alt="logo" src="https://github.com/user-attachments/assets/0e9adaaf-a661-4672-8ec7-7baeb5317097" />

---

## 📌 Introdução
O **SimBora** é um sistema web que tem como objetivo **unir pessoas para a prática de atividades físicas em conjunto**. Inspirado na lógica de aplicativos de relacionamento, o diferencial do SimBora é que o "match" acontece em torno de esportes e treinos.  

Na página inicial, o usuário pode:
- Selecionar um esporte de interesse.  
- Inserir seu **CEP**.  
- Definir data e horário disponíveis.  
- Buscar **parceiros de treino** próximos que também estejam interessados em praticar a mesma atividade.  

Assim, o SimBora promove:
- **Estímulo à prática regular de exercícios físicos**.  
- **Socialização**, criando oportunidades para conhecer novas pessoas.  
- **Motivação**, já que treinar em conjunto aumenta o comprometimento e a adesão.  

> A proposta é transformar a busca por parceiros de treino em uma experiência simples, intuitiva e divertida. 
 
## Prints das Telas - Tela inicial do SimBora: ![pag1](https://github.com/user-attachments/assets/f9630f1a-c2b8-42c6-843f-1c7f03460a2e) - Tela de login ![pag2](https://github.com/user-attachments/assets/0797db33-284f-4b2d-b834-beb385acdc3d) - Tela para buscar uma atividade ![pag3](https://github.com/user-attachments/assets/003cf05b-86ae-4f42-9e36-66b05f2fa300) - Tela do perfil do usuário ![pag4](https://github.com/user-attachments/assets/f2cdf0e0-d6e2-41eb-9711-8dc3a5199391)
---

## 📋 Requisitos

### Histórias do Projeto
| #  | História (User Story)                                                                                          | Status        |
|----|---------------------------------------------------------------------------------------------------------------|---------------|
| 1  | Como usuário, quero que o sistema tenha seus ajustes iniciais configurados para que eu possa utilizá-lo bem.   | ✅ DONE       |
| 2  | Como usuário, quero me cadastrar no sistema para criar minha conta e acessar as funcionalidades.               | ✅ DONE       |
| 3  | Como usuário, quero enviar mensagens para outros parceiros de treino para que possamos combinar atividades.    | ⏳ TO DO      |
| 4  | Como usuário, quero buscar parceiros de treino para encontrar pessoas que pratiquem os mesmos esportes que eu. | ✅ DONE       |
| 5  | Como usuário, quero visualizar o perfil de outros usuários para conhecer suas informações de treino.           | ✅ DONE       |
| 6  | Como usuário, quero editar meu perfil para manter meus dados atualizados.                                      | 🔄 IN PROGRESS |
| 7  | Como usuário, quero visualizar possíveis lugares de treino para escolher locais próximos a mim.                | ⏳ TO DO      |
| 8  | Como usuário, quero enviar e receber solicitações de treino para combinar atividades de forma prática.         | ⏳ TO DO      |
| 9  | Como usuário, quero avaliar meus parceiros de treino para ajudar outros usuários a escolher bons parceiros.    | ⏳ TO DO      |
| 10 | Como usuário, quero que o sistema tenha um back-end robusto para cadastro de usuário para garantir segurança.  | ✅ DONE       |
| 11 | Como usuário, quero visualizar as atividades que eu criei para acompanhar meus treinos agendados.              | ⏳ TO DO      |
| 12 | Como usuário, quero visualizar meus matches pendentes para aceitar ou recusar convites de treino.              | ⏳ TO DO      |
| 13 | Como usuário, quero que o sistema possua uma landing page básica para entender rapidamente sua proposta.       | ⏳ TO DO      |
| 14 | Como usuário, quero que o sistema tenha uma tipografia ajustada para melhorar a legibilidade.                  | ⏳ TO DO      |
| 15 | Como usuário, quero que o sistema utilize cores de branding adequadas para reforçar sua identidade visual.     | ⏳ TO DO      |
| 16 | Como usuário, quero que o sistema utilize dados mock no início para simular o funcionamento.                   | ⏳ TO DO      |
| 17 | Como usuário, quero visualizar minhas atividades cadastradas na rota dedicada para acessar meus treinos.       | ⏳ TO DO      |
| 18 | Como usuário, quero visualizar meus matches em uma rota própria para gerenciar convites de treino.             | ⏳ TO DO      |
| 19 | Como usuário, quero acessar uma rota para procurar parceiros de treino para encontrar novos contatos.          | ⏳ TO DO      |
| 20 | Como usuário, quero acessar uma rota de perfil pessoal para editar e revisar minhas informações.               | ⏳ TO DO      |

### Requisitos Não-Funcionais
- Autenticação via **JWT** com expiração adequada.  
- Configuração de **CORS** por ambiente.  
- Código versionado e revisado via **Pull Requests**.  
- Qualidade mínima garantida por testes unitários básicos.  

---

## 🛠️ Gestão do Projeto

### Metodologia
O projeto foi desenvolvido seguindo a metodologia **Scrum**, organizada em 4 sprints.  
- **Dailies**: 3 vezes por semana.  
- **Sprint Planning**: antes de cada sprint.  
- **Sprint Review**: ao final de cada sprint.  

### Papéis da Equipe
- **Murilo e Matheus** → Frontend (telas de login, registro, integração).  
- **Luccas e Vitor** → Backend (autenticação, regras de negócio, APIs REST).  
- **Leonardo** → Integração, testes e suporte técnico.  
- **Eduardo** → Documentação, Scrum Master e suporte em testes.  

### Números do Projeto
- **Total de Sprints**: 4  
- **Kick-off**: 26/07  
- **Principais entregas**:  
  - Sprint 1 → Registro e login básico  
  - Sprint 2 → Funcionalidades de busca  
  - Sprint 3 → Perfil de usuário  
  - Sprint 4 → Ajustes de integração  

> ⚠️ Backlog inicial, backlog final, gráficos burndown e análise de transbordo de tarefas devem ser adicionados futuramente (prints do Jira).  

---

## 🏗️ Análise e Projeto do Software

### Projeto Arquitetural
O SimBora foi projetado em uma **arquitetura monolítica organizada em camadas**, separando:  
- **Frontend (SPA em TypeScript/React)** – cliente que consome a API.  
- **Backend (Spring Boot)** – expõe uma **API REST** para autenticação, cadastro de usuários e busca de parceiros.  
- **Banco de Dados relacional** – armazenamento de usuários, atividades e matches.  
- **Segurança** – baseada em **JWT + Spring Security**.  

Representação simplificada:  
[ Usuário ]
|
[Frontend SPA] → [API REST - Spring Boot] → [Banco de Dados]
```mermaid
flowchart LR
    A[Frontend (SPA)\nReact + TypeScript] <--> B[API REST\nSpring Boot]
    B <--> C[(Database SQL)\nUsers, Activities, Matches]

    subgraph Security
      J[JWT]
      S[Spring Security]
    end

    A -->|Bearer Token| J
    B -->|Validação| S
    S -->|Gera/Valida| J

### Projeto de Componentes
**Backend (Java + Spring Boot):**
- **AuthController** → Endpoints de login e registro.  
- **UserController** → Gerenciamento de perfis.  
- **TokenService** → Geração e validação de tokens JWT.  
- **SecurityFilter** → Intercepta requisições e valida autenticação.  
- **UserService / UserRepository / User (entity)** → Regras de negócio e persistência.  

**Frontend (TypeScript):**
- **Páginas principais**: Login, Registro, Dashboard, Perfil.  
- **Serviço AuthService**: comunicação com a API e gerenciamento de tokens.  
- **Componentes de UI**: formulários, listas de parceiros, calendário de treinos.  

### 🔹 Sketch Arquitetural (visão conceitual)

```mermaid
flowchart LR
    A[Frontend (SPA)<br/>React + TS] <--> B[Backend<br/>Spring Boot<br/>Controllers & Services]
    B <--> C[(Database SQL<br/>Users, Matches)]
```


---

## ✅ Conclusão

### Lições Aprendidas
- O uso do **Scrum** ajudou a organizar o trabalho em sprints curtas e a manter entregas constantes.  
- A divisão clara de papéis (frontend, backend, testes, documentação) aumentou a produtividade.  
- Trabalhar com **Spring Security + JWT** trouxe aprendizado prático sobre autenticação e segurança.  
- A integração entre frontend e backend evidenciou a importância de **contratos de API bem definidos**.  

### Dificuldades Encontradas
- Configuração de **CORS** e permissões de segurança gerou retrabalho inicial.  
- Gerenciamento de variáveis sensíveis (como `JWT_SECRET`) exigiu ajustes fora do versionamento.  
- O escopo precisou ser revisado ao longo das sprints para garantir qualidade, o que adiou algumas histórias.  
- Integração contínua entre frontend e backend apresentou falhas nas primeiras versões, demandando esforço extra de testes.  

---

---

## ✅ Conclusão

### Lições Aprendidas
- O uso do **Scrum** ajudou a organizar o trabalho em sprints curtas e a manter entregas constantes.  
- A divisão clara de papéis (frontend, backend, testes, documentação) aumentou a produtividade.  
- Trabalhar com **Spring Security + JWT** trouxe aprendizado prático sobre autenticação e segurança.  
- A integração entre frontend e backend evidenciou a importância de **contratos de API bem definidos**.  

### Dificuldades Encontradas
- Configuração de **CORS** e permissões de segurança gerou retrabalho inicial.  
- Gerenciamento de variáveis sensíveis (como `JWT_SECRET`) exigiu ajustes fora do versionamento.  
- O escopo precisou ser revisado ao longo das sprints para garantir qualidade, o que adiou algumas histórias.  
- Integração contínua entre frontend e backend apresentou falhas nas primeiras versões, demandando esforço extra de testes.  

---
