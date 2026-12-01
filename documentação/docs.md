# Documentação Geral

## 1. Apresentação

O SOS Hospitalar é uma proposta de sistema de gerenciamento de emergência hospitalar, desenvolvida com o objetivo de organizar o fluxo de atendimento, centralizar informações e facilitar o trabalho dos profissionais de saúde.

A solução busca tornar os processos de recepção, triagem, atendimento médico e acompanhamento dos pacientes mais organizados e eficientes.

## 2. Problema e Objetivos

A falta de centralização das informações e a utilização de processos manuais podem dificultar a comunicação entre os profissionais, provocar atrasos e comprometer a organização do atendimento.

Diante disso, o SOS Hospitalar propõe uma plataforma que auxilie no gerenciamento dos pacientes e na organização das etapas da emergência.

**Objetivos principais:**
- Facilitar o cadastro e a consulta de pacientes.
- Organizar a triagem e a classificação de prioridade.
- Melhorar o acompanhamento da fila de atendimento.
- Centralizar informações dos atendimentos.
- Facilitar a comunicação e a consulta de informações pela equipe hospitalar.

## 3. Público-alvo

O sistema foi planejado para atender aos seguintes públicos:

- **Recepcionistas:** cadastro e identificação dos pacientes.
- **Enfermeiros:** realização da triagem e classificação de prioridade.
- **Médicos:** consulta de informações e registro dos atendimentos.
- **Administradores:** gerenciamento do sistema e acompanhamento de indicadores.
- **Gestores hospitalares:** acompanhamento dos resultados e organização dos processos.

## 4. Funcionalidades e Requisitos

O sistema prevê as seguintes funcionalidades:

- Cadastro e consulta de pacientes.
- Registro de sintomas e sinais vitais.
- Classificação de prioridade dos pacientes.
- Organização da fila de emergência.
- Registro de atendimentos, diagnósticos e observações.
- Solicitação e acompanhamento de exames.
- Atualização do status dos pacientes.
- Registro de alta ou encaminhamento.
- Painel com informações gerais da emergência.
- Controle de acesso conforme o perfil do usuário.

### Requisitos não funcionais

O sistema também considera critérios de qualidade, como interface intuitiva, autenticação, controle de permissões, segurança dos dados, rapidez no carregamento das telas e consistência das informações.

## 5. Sequência Operacional

O funcionamento planejado do SOS Hospitalar segue uma sequência de etapas:

**Tela Inicial (Perfil) → Recepção → Triagem → Painel Médico / Prontuário → Leitos / Agendamento → Alta**

Cada etapa possui uma finalidade específica:

1. **Tela Inicial:** acesso às funcionalidades conforme o perfil do usuário.
2. **Recepção:** cadastro e consulta dos dados do paciente.
3. **Triagem:** registro de sintomas, sinais vitais e classificação de prioridade.
4. **Painel Médico / Prontuário:** consulta das informações e registro do atendimento.
5. **Leitos / Agendamento:** acompanhamento de leitos e organização de encaminhamentos.
6. **Alta:** finalização do atendimento ou encaminhamento do paciente.

## 6. Modelagem e Arquitetura

A modelagem do sistema utiliza conceitos de UML para representar sua estrutura e seus processos.

Os diagramas considerados no projeto são:

- **Casos de uso:** representam os usuários e suas interações com o sistema.
- **Classes:** apresentam as principais entidades, como Usuário, Paciente, Atendimento, Prontuário, Médico e Enfermeiro.
- **Sequência:** demonstra a comunicação entre os elementos durante o atendimento de um paciente.

Para uma futura implementação, propõe-se uma arquitetura organizada em quatro camadas:

- **Apresentação:** responsável pelas telas e pela interação com os usuários.
- **Aplicação:** organiza os processos e as operações do sistema.
- **Domínio:** reúne as entidades e regras de negócio.
- **Infraestrutura:** contempla recursos como banco de dados, armazenamento e serviços externos.

Também são considerados o padrão **MVC (Model-View-Controller)**, que separa dados, interface e controle das operações, e o modelo de **monólito modular**, que organiza as funcionalidades em módulos dentro de uma única aplicação.

Essas estruturas representam propostas para uma futura implementação, não funcionalidades técnicas já implantadas no protótipo.

## 7. Metodologia de Desenvolvimento

A organização do projeto utiliza conceitos de metodologias ágeis:

- **Scrum:** referência para distribuição de responsabilidades e organização das atividades.
- **Kanban:** acompanhamento das tarefas por meio das etapas A Fazer, Fazendo, Em Revisão e Feito.
- **Modelo incremental:** evolução do projeto por etapas, acrescentando novos elementos ao longo do desenvolvimento.

Essa organização permite acompanhar o progresso, distribuir responsabilidades e facilitar a colaboração entre os integrantes.

## 8. Considerações Finais

O SOS Hospitalar reúne uma proposta de melhoria na organização do atendimento de emergência hospitalar, contemplando requisitos, funcionalidades, modelagem e protótipo navegável.

A documentação serve como referência para compreender a estrutura planejada do sistema e orientar possíveis etapas futuras de desenvolvimento.

---

**SOS Hospitalar | Engenharia de Software**
