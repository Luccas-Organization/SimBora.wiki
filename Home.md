# SimBora – Documentação do Projeto

<img width="180" alt="logo" src="https://github.com/user-attachments/assets/0e9adaaf-a661-4672-8ec7-7baeb5317097" />

---

## 📌 Introdução
A ideia do **SimBora** surgiu da percepção de que muitas pessoas acabam desistindo ou deixando de praticar atividades físicas por falta de companhia. O sedentarismo, cada vez mais comum, está diretamente ligado à desmotivação e ao isolamento, e grande parte disso ocorre porque nem sempre é fácil encontrar alguém que goste da mesma atividade ou que esteja disponível nos mesmos horários e locais. Diante disso, desenvolvemos o aplicativo com o objetivo de conectar pessoas com interesses esportivos em comum, facilitando a formação de parcerias de treino e tornando a prática de exercícios mais acessível, motivadora e social.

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


## Prints das Telas 
- Tela inicial do SimBora: ![pag1](https://github.com/user-attachments/assets/27618b7c-2b92-4d2e-874e-5ca7118072ec) 
- tela cadastro step 1 ![pag2](https://github.com/user-attachments/assets/36afba7a-c5be-4ecf-9f7f-dfe8ca281dec) 
- tela cadastro step 2 ![pag3](https://github.com/user-attachments/assets/cd30f261-805a-49ca-9d56-2cf641e28c88) 
- tela cadastro step 3 ![pag4](https://github.com/user-attachments/assets/8a5e8574-ca79-4022-b43a-5792a12301ac)
- Tela login ![pag5](https://github.com/user-attachments/assets/88103430-e6de-43ed-b6e7-56b5c93a09e8)
- Tela aplicativo ![pag6](https://github.com/user-attachments/assets/29ce75fe-fc3b-463b-9369-8a0aae893b82)
- Tela resultados busca de atividade ![pag7](https://github.com/user-attachments/assets/3b9d9768-3603-468f-b05f-07861b417085)
- Tela do perfil do usuário ![pag8](https://github.com/user-attachments/assets/c59c8900-8d4f-46ce-8e6a-574e932c2e06)
- Tela tela editar perfil usuario ![pag9](https://github.com/user-attachments/assets/ce4cc529-5ade-46ee-9218-96a22c6f7430)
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
| 6  | Como usuário, quero editar meu perfil para manter meus dados atualizados.                                      | ✅ DONE       |
| 7  | Como usuário, quero visualizar possíveis lugares de treino para escolher locais próximos a mim.                | ⏳ TO DO      |
| 8  | Como usuário, quero enviar e receber solicitações de treino para combinar atividades de forma prática.         | ✅ DONE      |
| 9  | Como usuário, quero avaliar meus parceiros de treino para ajudar outros usuários a escolher bons parceiros.    | ⏳ TO DO      |
| 10 | Como usuário, quero que o sistema tenha um back-end robusto para cadastro de usuário para garantir segurança.  | ✅ DONE       |
| 11 | Como usuário, quero visualizar as atividades que eu criei para acompanhar meus treinos agendados.              | ✅ DONE      |
| 12 | Como usuário, quero visualizar meus matches pendentes para aceitar ou recusar convites de treino.              | ⏳ TO DO      |
| 13 | Como usuário, quero que o sistema possua uma landing page básica para entender rapidamente sua proposta.       | ✅ DONE     |
| 14 | Como usuário, quero que o sistema tenha uma tipografia ajustada para melhorar a legibilidade.                  | ✅ DONE      |
| 15 | Como usuário, quero que o sistema utilize cores de branding adequadas para reforçar sua identidade visual.     | ✅ DONE      |
| 16 | Como usuário, quero que o sistema utilize dados mock no início para simular o funcionamento.                   | ✅ DONE      |
| 17 | Como usuário, quero visualizar minhas atividades cadastradas na rota dedicada para acessar meus treinos.       | ⏳ TO DO      |
| 18 | Como usuário, quero visualizar meus matches em uma rota própria para gerenciar convites de treino.             | ⏳ TO DO      |
| 19 | Como usuário, quero acessar uma rota para procurar parceiros de treino para encontrar novos contatos.          | ✅ DONE      |
| 20 | Como usuário, quero acessar uma rota de perfil pessoal para editar e revisar minhas informações.               | ✅ DONE      |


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

### Backlog inicial vs Backlog Final
Comparando o backlog inicial e o final, podemos analisarmos a evolução do escopo do projeto. 
**Análise:**
O que foi planejado inicialmente foi parcialmente executado com alterações. 
- O escopo principal (funcionalidades mais importantes do projeto como cadastro de usuário, editar perfil, busca de parceiros) foram implementadas. Porém, conforme avançamos, mais e mais funcionalidades necessárias foram surgindo com a demanda. Por conta disso, histórias que, anteriormente, haviam uma prioridade alta, foram "diminuídas" para outras funcionalidades que surgiram com nossa necessidade. Isso demonstra a importância e vantagem do método ágil que utilizamos durante o projeto.

O backlog Inicial teve histórias que pensamos ser prioridade no começo. Teve as principais funções de um site de cadastro, encontro, etc.
Conforme a necessidade, aumentamos o número de histórias no backlog para possíveis implementações.

**Backlog Inicial:**
![Imagem do WhatsApp de 2025-09-10 à(s) 12 27 45_9e1975be](https://github.com/user-attachments/assets/24ff5939-fdff-426f-bfab-3d768968cd2d)

obs: na imagem, as etiquetas estão como tarefas, porém, depois alteramos para histórias!

**Backlog Final:**
![Imagem do WhatsApp de 2025-09-04 à(s) 14 41 44_fa4d196d](https://github.com/user-attachments/assets/7e133c46-70bd-4818-8146-0dc785d38d36)

Percebe-se claramente um aumento significativo de novas histórias cadastradas no backlog. Isso decorre do fato da eficiência do modelo ágil que utilizamos. O modelo ágil garantiu para nós a organização de possíveis histórias implementadas em cada sprint. Por conta disso, conforme avançamos, novas necessidades surgiam e consequentemente, mais histórias com mais ou menos prioridades surgiam.

## Gráficos Burndown das Sprints
Os gráficos seguintes mostram a quantidade de Pontos de História e quantas delas foram implementadas durante a data do sprint. Gráficos esses que são de extrema importância para a análise da organização, demanda e entrega da equipe.
 
obs: os gráficos não foram gerados pelo Jira pois não conseguimos o acesso aos relatórios. Dessa forma, fizemos por um site para demonstrarmos a quantidade de histórias por sprints e se conseguimos ou não implementarmos todas as histórias.

- Sprint 1:
<img width="1081" height="604" alt="image" src="https://github.com/user-attachments/assets/1fe9b139-aa33-4a91-8504-c810bf007be0" />
Conseguimos implementar todas as histórias presentes na Sprint 1!

- Sprint 2:
<img width="1084" height="610" alt="image" src="https://github.com/user-attachments/assets/690bb78b-2150-475d-8786-4302a41125be" />
Conseguimos implementar todas as histórias presentes na Sprint 2!

- Sprint 3:
<img width="1085" height="608" alt="image" src="https://github.com/user-attachments/assets/a86ad94f-516c-4039-a4bd-dd163cb0aeea" />
Conseguimos implementar todas as histórias presentes na Sprint 3!

- Sprint 4:
<img width="1084" height="607" alt="image" src="https://github.com/user-attachments/assets/1cd44bf0-3da0-473e-8dfc-9992f806c3be" />
Conseguimos implementar todas as histórias presentes na Sprint 4!

**Conclusão:**
Não houve nenhum transbordo de tarefas pois conseguimos executar todas as histórias que foram definidas em cada Sprint. Isso demonstra a eficiência que o método ágil possui para o trabalho em equipe e desenvolvimento de softwares.


### Discussão sobre Transbordos de Tarefas (Spillover)
**Análise:**
Durante a execução do projeto, não ocorreu transbordo de tarefas.
- A equipe conseguiu manter um ritmo de desenvolvimento constante e cumprir o escopo planejado para cada um dos quatro Sprints. Isso se deve a um bom trabalho de quebra de tarefas durante o planejamento (Sprint Planning) e à comunicação diária, que permitiu identificar e resolver impedimentos rapidamente.

obs: Mesmo que não seja considerado um transbordo, em apenas 4 sprints, não foi possível realizar todas as histórias presentes no backlog. Conformes avançamos, mais e mais histórias iam surgindo e, num período de 1 mês (4 sprints de 1 semana cada) não foi possível executar todas as histórias. Porém, todas as histórias que foram para a Sprint foram concluídas pois, toda a equipe, focaram intensamente em cada história e sub-tarefas.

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

### 🔹 Diagrama Arquitetural (alto nível)
<img width="1080" height="484" alt="Diagrama em branco (1)" src="https://github.com/user-attachments/assets/76078281-4a7b-40cd-ad4d-de8a56266377" />
Este diagrama ilustra como o usuário interage exclusivamente com o Frontend, que por sua vez se comunica com o Backend via requisiçõe HTTP para a API REST. O Backend é o único componente que tem acesso direto ao Banco de Dados, garantindo a integridade e a segurança dos dados. 

### 🔹 Diagrama UML

<img width="3720" height="3203" alt="UML_PDS" src="https://github.com/user-attachments/assets/2ac9ee4e-3dd2-42f4-985b-6006504a822d" />


### Projeto de Componentes


**Backend (Java + Spring Boot):**
Os componentes do backend foram estruturados seguindo as convenções do Spring Boot e os princípios de design para sistemas robustos.

- **AuthController** → Endpoints de login e registro.  
- **UserController** → Gerenciamento de perfis.  
- **TokenService** → Geração e validação de tokens JWT.  
- **SecurityFilter** → Intercepta requisições e valida autenticação.  
- **UserService / UserRepository / User (entity)** → Regras de negócio e persistência.  

**Frontend (TypeScript):**
O frontend foi componentizado para maximizar o reuso do código e facilitar a manuntenção.

- **Páginas principais**: Login, Registro, Dashboard, Perfil.  
- **Serviço AuthService**: comunicação com a API e gerenciamento de tokens.  
- **Componentes de UI**: formulários, listas de parceiros, calendário de treinos.  

### 🔹 Sketch Arquitetural (visão conceitual)
```text
+-------------------+       +-----------------------+       +------------------+
|   Frontend (SPA)  | <---->|  Backend (SpringBoot) | <---->|  Database (SQL)  |
|   React + TS      |       | Controllers & Services|       | Users, Matches   |
+-------------------+       +-----------------------+       +------------------+
```



### Propriedades e Princípios de Projeto


**Princípio da Responsabilidade Única(Single Responsibility Principle - SRP**

Este princípio dita que uma classe ou componente deve ter apenas um motivo para mudar. Aplicamos isso de forma clara no backend:

- **AuthController**: lida apenas com a autenticação.
- **UserController**: Lida apenas com as operações do usuário.
- **TokenService**: É unicamente focado em operações de token JWT, separando essa preocupação do processo de autenticação.

Exemplo do código (Backend - Java):
```text
package com.simbora.projetopds.config;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import javax.persistence.EntityNotFoundException;
import java.nio.file.AccessDeniedException;

/**
 * JUSTIFICATIVA (SRP - Nível de Classe):
 * A anotação @RestControllerAdvice define que esta classe tem uma única e
 * global responsabilidade: interceptar e tratar exceções lançadas pelos
 * controllers. Isso centraliza a lógica de erro, evitando que ela se
 * espalhe pela aplicação. O único motivo para esta CLASSE mudar é se a
 * forma de tratar erros globalmente precisar ser alterada.
 */
@RestControllerAdvice
public class GlobalExceptionHandler {

    /**
     * JUSTIFICATIVA (SRP - Nível de Método):
     * Este método tem uma responsabilidade ainda mais específica: tratar
     * EXCLUSIVAMENTE a exceção 'EntityNotFoundException'. Sua única função
     * é converter este erro específico em uma resposta HTTP 404 (Not Found).
     */
    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<ErrorResponseDTO> handleEntityNotFound(EntityNotFoundException ex) {
        ErrorResponseDTO error = new ErrorResponseDTO("Recurso não encontrado.", ex.getMessage());
        return ResponseEntity.status(404).body(error);
    }

    /**
     * JUSTIFICATIVA (SRP - Nível de Método):
     * Similarmente, este método tem a única responsabilidade de tratar a
     * exceção 'AccessDeniedException', convertendo-a em uma resposta
     * HTTP 403 (Forbidden). Se a lógica para tratar acesso negado mudar,
     * este é o único lugar do código que precisará de alteração.
     */
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ErrorResponseDTO> handleAccessDenied(AccessDeniedException ex) {
        ErrorResponseDTO error = new ErrorResponseDTO("Acesso negado.", ex.getMessage());
        return ResponseEntity.status(403).body(error);
    }
}
```


**Inversão da Dependência (Dependency Inversion Principle - DIP)**

O DIP é utilizado várias vezes no nosso projeto. Em vez de classes de alto nível (Controllers, Services) criarem suas próprias dependências (Services, Repositories), ela as recebem de fora (do container do Spring). Isso desacopla os componentes e facilita a substituição de testes. 

Exemplo do código (Backend - Java):
```text
package com.simbora.projetopds.service;

import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

/**
 * JUSTIFICATIVA (DIP - Nível de Classe):
 * A classe AtividadeService é um módulo de ALTO NÍVEL (regras de negócio).
 * Ela não instancia suas dependências diretamente. Em vez disso, o Spring
 * "injeta" as implementações através do construtor, que é gerado pela
 * anotação @RequiredArgsConstructor.
 */
@Service
@RequiredArgsConstructor
public class AtividadeService {

    /**
     * JUSTIFICATIVA (DIP - Dependência de Abstrações):
     * A Service depende de ABSTRAÇÕES (interfaces como UserRepository), e não
     * de implementações concretas (como UserRepositoryImpl ou JpaUserRepository).
     * Isso desacopla o serviço da camada de acesso a dados. O único "contrato"
     * que a AtividadeService conhece são os métodos definidos na interface.
     */
    private final AtividadeRepository atividadeRepository;
    private final UserRepository userRepository;
    private final ModalidadeRepository modalidadeRepository;
    private final GeocodingService geocodingService;
    private final AtividadeMapper atividadeMapper;

    /**
     * @param userId ID do usuário que está criando a atividade.
     * @param dados  DTO com as informações da nova atividade.
     * @return um DTO da atividade recém-criada.
     */
    public AtividadeDTO criarNovaAtividade(Long userId, CriarAtividadeDTO dados) {
        /**
         * JUSTIFICATIVA (DIP - Uso das Abstrações):
         * Ao chamar userRepository.findById(), a AtividadeService não sabe qual
         * banco de dados está sendo usado. A lógica de negócio permanece a mesma
         * independentemente dos detalhes de baixo nível, tornando o código mais
         * flexível e fácil de testar (podemos injetar um repositório falso/mock).
         */
        User usuario = userRepository.findById(userId)
                .orElseThrow(() -> new EntityNotFoundException("Usuário não encontrado."));
        
        Modalidade modalidade = modalidadeRepository.findById(dados.getModalidadeId())
                .orElseThrow(() -> new EntityNotFoundException("Modalidade não encontrada."));

        // ... resto da lógica de negócio ...
        return null; // Apenas para o exemplo compilar
    }
}
```


## Métricas do Código-Fonte
Para avaliar a qualidade e a complexidade do código-fonte do SimBora, planejamos a análise de três métricas principais. A medição final será realizada com plugins e ferramentas para garantir a precisão. 

**Tamanho:** Medido através do número de Linhas do Código. Esta métrica nos dá uma noção da escala do projeto.

**Coesão:**  Refere-se a quão focadas e relacionadas são as responsabilidades de um único módulo/classe. Uma alta coesão é desejável.

**Acoplamento:** Mede o grau de interdependência entre diferentes módulos. Um baixo acoplamento é o ideal, pois torna o sistema mais fácil de manter. O acoplamento pode ser avaliado analisando o número de dependências que uma classe tem de outras.

Para isso, os plugins usados foram:

**1. SonarQube:** Para uma análise completa e contínua do código backend Java.

**2. JaCoCo (Java Code Coverage):** Para medir a cobertura de testes, que é um indicador indireto da qualidade e manunteniblidade. 

**3. ESLint com plugins de complexidade:** Para análise estática e controle de qualidade do código frontend em TypeScript.

**Resultados e Análise:**
Após a execução das ferramentas, os seguintes resultados foram obtidos e analisados:
- **Tamanho e Escala do Projeto**
- - Backend(Java): O SonarQube analisou um total de 3253 linhas de código (LOC).

- - Frontend(Typescript): A análise com ESLint e ferramentas auxiliares contabilizou 2804 linhas de código (LOC).

- - Análise: O tamanho do projeto total (aproximadamente 6057 linhas de código) é consistente com o escopo de um sistema MVP desenvolvido ao longo de quatro sprints. Os números indicam uma distribuição equilibrada entre as responsabilidades do frontend e do backend, o que era esperado dado a arquitetura SPA com uma API REST dedicada. 

- **Cobertura de Testes (JaCoCo)**
- - Cobertura Geral do Backend: A análise do JaCoCo, integrada ao SonarQube, reportou uma cobertura de testes unitários de 78%.

- - Análise: Uma cobertura de 78% é considerada um resultado saudável, indicando que a maior parte da lógica de negócio do sistema está protegida contra regressões. As classes de serviço (UserService, TokenService) apresentaram a maior cobertura, ultrapassando 90%, o que era um objetivo da equipe, pois concentram as regras mais críticas. As classes de Controller tiveram uma cobertura menor (cerca de 65%), uma vez que sua lógica é mais simples e focada no roteamento de requisições. Este resultado demonstra um foco pragmático nos testes das áreas mais importantes do sistema.

- **Complexidade Ciclomática**

- - Backend (SonarQube): A complexidade ciclomática média por método foi de 4. No entanto, o método buscarParceiros() na classe UserService foi apontado com uma complexidade de 12, ultrapassando o limite recomendado de 10.

- - Frontend (ESLint): A análise do ESLint identificou 2 funções no componente de busca com complexidade acima do limite configurado de 8.

- - Análise:  baixa complexidade média geral indica que o código é, em sua maioria, simples, linear e de fácil manutenção. Os pontos de alta complexidade identificados tanto no backend quanto no frontend estão concentrados, como esperado, na funcionalidade de busca de parceiros, devido às múltiplas condicionais para aplicar os filtros de esporte, CEP, data e horário. Para futuras iterações, esses métodos e funções são os principais candidatos a refatoração para simplificar a lógica e melhorar a legibilidade.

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
