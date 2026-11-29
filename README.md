<div align="center">

# 🏢 CONDEX

### **Sistema de Comunicação e Gestão Condominial**

<br>

<img alt="Status do Projeto" src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-2e7d32?style=for-the-badge">
<img alt="Tipo de Projeto" src="https://img.shields.io/badge/Tipo-Sistema%20Web-1d6fc4?style=for-the-badge">
<img alt="Ano" src="https://img.shields.io/badge/Ano-2026-7b1fa2?style=for-the-badge">
<img alt="TCC" src="https://img.shields.io/badge/TCC-Desenvolvimento%20de%20Sistemas-ef6c00?style=for-the-badge">

<br>

**Trabalho de Conclusão de Curso apresentado ao curso Técnico em Desenvolvimento de Sistemas**
<br>
**Centro Paula Souza — ETEC Amparo**

</div>

---

## 📑 Sumário

- [🎯 Sobre o Projeto](#-sobre-o-projeto)
- [💡 Finalidade](#-finalidade)
- [👥 Equipe Técnica](#-equipe-técnica)
- [🧑‍💼 Perfis de Usuário](#-perfis-de-usuário)
- [⚙️ Funcionalidades](#-funcionalidades)
  - [🔐 Acesso ao Sistema](#-acesso-ao-sistema)
  - [👤 Gestão de Usuários](#-gestão-de-usuários)
  - [🏘️ Condomínio](#-condomínio)
  - [🎉 Áreas Comuns e Reservas](#-áreas-comuns-e-reservas)
  - [📢 Comunicação](#-comunicação)
  - [🚪 Visitantes](#-visitantes)
  - [📦 Encomendas](#-encomendas)
  - [📝 Reclamações](#-reclamações)
  - [🤖 Resumo Inteligente com IA](#-resumo-inteligente-com-ia)
- [📋 Requisitos do Software](#-requisitos-do-software)
  - [✅ Requisitos Funcionais](#-requisitos-funcionais)
  - [🔒 Requisitos Não Funcionais](#-requisitos-não-funcionais)
- [🏗️ Arquitetura e Tecnologias](#-arquitetura-e-tecnologias)
- [🗄️ Modelagem de Dados](#-modelagem-de-dados)
- [🎯 Objetivos](#-objetivos)
- [📅 Cronograma e Metodologia](#-cronograma-e-metodologia)
- [💰 Orçamento e Viabilidade](#-orçamento-e-viabilidade)
- [📈 Considerações Finais](#-considerações-finais)
- [🔮 Trabalhos Futuros](#-trabalhos-futuros)
- [📚 Referências](#-referências)

---

## 🎯 Sobre o Projeto

O **CONDEX** é um **sistema web responsivo** desenvolvido para centralizar a comunicação e a organização das atividades do dia a dia em **condomínios residenciais**. A plataforma surge da necessidade de reunir, em um único ambiente, informações que antes circulavam de forma dispersa entre murais físicos, grupos de mensagens, planilhas e conversas informais.

Em um condomínio, **síndicos, moradores e porteiros** lidam diariamente com comunicados, reservas de áreas comuns, visitantes, encomendas, regras internas, laudos técnicos e registros diversos. Quando essas informações são tratadas em canais que não foram desenvolvidos especificamente para essa finalidade, localizar e acompanhar um registro se torna mais difícil — e determinadas situações exigem uma comunicação **direcionada e privada** entre o morador e a administração, sem exposição em canais coletivos.

O CONDEX resolve esse problema ao oferecer:

> 🧩 **Um único ponto de acesso**, com funcionalidades distribuídas de acordo com as atribuições de cada perfil, garantindo organização, rastreabilidade e praticidade para todos os envolvidos.

A fundamentação do projeto foi realizada por meio de **pesquisa bibliográfica** e **levantamento de requisitos junto a usuários reais**: houve uma reunião com um síndico que colaborou com a pesquisa e a aplicação de um questionário aos moradores, divulgado com seu auxílio. Esse contato direto foi essencial para identificar as reais necessidades do contexto condominial e definir as funcionalidades do software.

**Tipo do projeto:** Desenvolvimento de Sistema Web  
**Ano de desenvolvimento:** 2026  
**Contexto de aplicação:** Condomínios residenciais com necessidades compatíveis com a solução proposta.

---

## 💡 Finalidade

> **Centralizar e organizar a comunicação, as informações e as principais atividades do condomínio, proporcionando maior praticidade, controle e segurança aos síndicos, moradores e porteiros.**

O sistema foi pensado para tornar a rotina condominial mais previsível e transparente. Em vez de depender de avisos verbais ou mensagens perdidas em grupos, cada evento relevante — uma encomenda recebida, uma visita autorizada, uma reserva solicitada, uma reclamação registrada — passa a ter **registro no sistema**, com histórico consultável e notificações automáticas quando necessário.

---

## 👥 Equipe Técnica

| Integrante | Papel no Projeto | Responsabilidade Principal |
| :--- | :--- | :--- |
| **Murilo Trida Costa** | Codificação | Desenvolvedor — Líder |
| **Matias Godoy Bigon** | Documentação | Banco de Dados |
| **Lucas Cimenton Menoncello** | Codificação | Desenvolvedor |
| **Lavínia Alessandra Silva** | Documentação | Documentação |
| **Letícia Bernardi** | Documentação | Apresentação |

**Professor Orientador:** Rubens Castaldelli Carlos

---

## 🧑‍💼 Perfis de Usuário

O controle de acesso é um dos pilares do CONDEX. Cada perfil enxerga apenas as funcionalidades compatíveis com suas atribuições:

<div align="center">

| | 🏛️ **Síndico** | 🏠 **Morador** | 🛡️ **Porteiro** |
| :--- | :---: | :---: | :---: |
| **Gestão de usuários e unidades** | ✅ | — | — |
| **Regras e laudos** | ✏️ Cadastra | 👁️ Consulta | 👁️ Consulta |
| **Áreas comuns** | ✏️ Gerencia | 👁️ Consulta | — |
| **Reservas** | ✅ Aprova / recusa | 📝 Solicita / cancela | — |
| **Comunicados** | 📢 Publica e responde | 👁️ Lê e responde | 👁️ Consulta |
| **Visitantes** | 👁️ Histórico | 📝 Pré-cadastro | 📝 Registra entrada/saída |
| **Encomendas** | — | 👁️ Acompanha | 📝 Registra e dá baixa |
| **Reclamações** | ✅ Responde | 📝 Registra | — |
| **Resumo com IA** | 🤖 Exclusivo | — | — |

</div>

> 🔐 O sistema utiliza **tokens Laravel Sanctum** com **habilidades (abilities)** por perfil (`sindico`, `morador`, `porteiro`), garantindo que rotas não autorizadas sequer sejam executadas.

---

## ⚙️ Funcionalidades

### 🔐 Acesso ao Sistema

- Autenticação por **e-mail e senha** com verificação automática do nível de acesso.
- **Primeiro acesso obrigatório:** todos os usuários são forçados a trocar a senha temporária padrão e confirmar seus dados cadastrais.
  - O síndico utiliza uma conta máster padrão e é direcionado à configuração inicial do condomínio.
  - Moradores e porteiros utilizam o e-mail cadastrado pelo síndico e a senha padrão `password`.
- **Redefinição de senha** em três etapas: validação da conta → validação de código → nova senha.
- **Logout** com revogação do token ativo.

---

### 👤 Gestão de Usuários

- Cadastro, edição, consulta e remoção de **moradores** e **porteiros** pelo síndico.
- Vinculação de cada pessoa ao seu e-mail contratual/institucional e à respectiva **unidade habitacional**.
- Gestão de **blocos e apartamentos** do condomínio.
- **Edição de perfil** disponível para todos os usuários autenticados, com atualização de dados de contato (e-mail e telefone) e alteração de senha.

---

### 🏘️ Condomínio

- **Regras e regimento interno:** cadastro, edição, consulta e exclusão pelo síndico; consulta livre por moradores e funcionários.
- **Laudos técnicos e vistorias:** upload, cadastro, consulta e download pelos moradores.
- Painel inicial do síndico com indicadores:
  - Quantidade de reclamações não respondidas;
  - Dúvidas de comunicados aguardando resposta;
  - Reservas pendentes de aprovação;
  - Total de moradores e porteiros;
  - Últimos comunicados publicados.

---

### 🎉 Áreas Comuns e Reservas

- Cadastro de espaços comuns com definição de regras e indicação de **agendamento prévio obrigatório ou não**.
- Moradores podem:
  - Consultar disponibilidade da agenda;
  - Solicitar reserva informando data e horário;
  - Acompanhar o status (**pendente**, **aprovada** ou **recusada**);
  - Cancelar agendamentos realizados.
- O síndico pode **aprovar ou recusar** solicitações e consultar as reservas de um determinado dia.

---

### 📢 Comunicação

- Publicação de **comunicados gerais ou direcionados** a moradores específicos.
- **Registro automático de visualização**: ao acessar o comunicado, o sistema marca a leitura sem exigir ação manual do usuário.
- Moradores podem enviar **dúvidas, respostas e observações** sobre cada comunicado.
- O síndico consulta o histórico de envios, identifica perguntas sem resposta e registra **contra-respostas**.
- **Notificação via SMS** disparada automaticamente quando um comunicado urgente é publicado.

---

### 🚪 Visitantes

- **Pré-registro pelo morador**, agilizando a liberação na portaria.
- Porteiro pode consultar visitantes previamente cadastrados ou registrar um visitante novo no momento da chegada.
- Registro de **autorização e entrada** e, posteriormente, de **saída**, com horários controlados.
- Histórico completo de visitas disponível para porteiro, síndico e morador.

---

### 📦 Encomendas

- Registro de recebimento na portaria, vinculando o pacote ao **morador e apartamento**.
- **Notificação automática por SMS** ao morador destinatário no momento do cadastro.
- Confirmação de retirada com baixa no sistema — e novo SMS informando a conclusão da entrega, como camada de segurança contra retiradas indevidas por terceiros.
- Histórico de encomendas pendentes e retiradas consultável pelo morador.

---

### 📝 Reclamações

- Moradores registram reclamações e ocorrências direcionadas à administração.
- Síndico consulta, marca como visualizada e registra **respostas ou tratativas**.
- O morador acompanha o **status e o retorno** de suas manifestações, com histórico preservado.

---

### 🤖 Resumo Inteligente com IA

Diferencial do projeto, a tela inicial do síndico conta com um **resumo executivo gerado por inteligência artificial**:

- A aplicação coleta as **50 reclamações mais recentes**, as **50 reservas mais recentes** e a quantidade de dúvidas sobre o último comunicado.
- Os dados são enviados em JSON ao **Google Gemini** (`gemini-3.5-flash-lite`, com fallback para `gemini-3.1-flash-lite`).
- O modelo gera um relatório em **português do Brasil**, com no máximo **800 caracteres**, dividido em:
  1. Resumo das ocorrências das últimas 24 horas;
  2. Sugestões práticas de melhoria para a gestão.
- Caso os modelos falhem, o sistema exibe uma mensagem amigável de fallback — a experiência nunca é interrompida.

> 💡 A integração foi implementada com **Services + Traits**, isolando o SDK do Gemini e permitindo trocar de modelo ou provedor sem alterar os controllers.

---

## 📋 Requisitos do Software

### ✅ Requisitos Funcionais

| ID | Requisito | ID | Requisito |
| :--- | :--- | :--- | :--- |
| RF01 | Autenticação de usuários | RF15 | Resposta a comunicados |
| RF02 | Cadastro de moradores e funcionários | RF16 | Visualização de respostas |
| RF03 | Cadastro de apartamentos | RF17 | Notificação de comunicados via SMS |
| RF04 | Cadastro de regras | RF18 | Pré-registro de visitante |
| RF05 | Visualização de regras | RF19 | Registro de visitante na portaria |
| RF06 | Cadastro de laudos | RF20 | Liberação de entrada |
| RF07 | Visualização de laudos | RF21 | Registro de saída |
| RF08 | Cadastro de áreas comuns | RF22 | Registro de encomenda |
| RF09 | Solicitação de reserva | RF23 | Notificação de encomenda via SMS |
| RF10 | Cancelamento de reserva | RF24 | Registro de retirada de encomenda |
| RF11 | Consulta de status de reserva | RF25 | Editar perfil / alterar senha / primeiro acesso |
| RF12 | Gerenciamento de reservas | RF26 | Cadastro de reclamações |
| RF13 | Envio de comunicados | RF27 | Visualização e resposta de reclamações |
| RF14 | Visualização de comunicados | RF28 | Consulta de histórico de reservas e registros |

### 🔒 Requisitos Não Funcionais

| ID | Requisito | Descrição |
| :--- | :--- | :--- |
| **RNF01** | Controle de acesso por perfil | Impede exibição e execução de funcionalidades não autorizadas. |
| **RNF02** | Criptografia de senhas | Armazenamento com **Hash Bcrypt** nativo do Laravel, em conformidade com a **LGPD**. |
| **RNF03** | Tempo de resposta | Média inferior a **3 segundos** em condições normais de uso. |
| **RNF04** | Usabilidade | Interface simples, legível e com navegação clara para diferentes níveis de alfabetização digital. |
| **RNF05** | Disponibilidade | Implantação em hospedagem web com acesso contínuo às rotinas operacionais. |
| **RNF06** | Integração com SMS | Comunicação transparente com gateway externo (`orynlabs/smsgo`). |
| **RNF07** | Integridade histórica | Registros históricos imutáveis e protegidos contra exclusões acidentais. |
| **RNF08** | Responsividade | Layout adaptado para desktop, notebooks, tablets e smartphones. |

---

## 🏗️ Arquitetura e Tecnologias

A solução adota uma **API REST em PHP/Laravel** como camada de negócio e um **front-end web responsivo**. As integrações externas (SMS e IA) são encapsuladas em services, mantendo o código desacoplado e de fácil manutenção.

<div align="center">

| Camada | Tecnologia | Função no Projeto |
| :--- | :--- | :--- |
| **Back-end** | <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white"> <img src="https://img.shields.io/badge/Laravel%2012-FF2D20?style=flat-square&logo=laravel&logoColor=white"> | API REST, autenticação Sanctum, regras de negócio, ORM Eloquent |
| **Front-end** | <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black"> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/Tailwind%204-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"> | Interface componentizada, navegação SPA e estilização responsiva |
| **Build** | <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white"> <img src="https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white"> | Gerenciamento de pacotes e automação do ambiente |
| **Banco de Dados** | <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"> <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white"> | Armazenamento estruturado das informações |
| **Autenticação** | <img src="https://img.shields.io/badge/Sanctum-F53042?style=flat-square&logo=laravel&logoColor=white"> | Tokens com habilidades por perfil |
| **Integrações** | <img src="https://img.shields.io/badge/SMS%20Go-00A6A6?style=flat-square"> <img src="https://img.shields.io/badge/Google%20Gemini-4285F4?style=flat-square&logo=google&logoColor=white"> | Notificações SMS e resumo executivo com IA |
| **Ambiente Local** | <img src="https://img.shields.io/badge/XAMPP-FB7B23?style=flat-square"> <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white"> | Servidor Apache/PHP e IDE de desenvolvimento |
| **Modelagem** | BR Modelo · Visual Paradigm · Microsoft Excel · Figma | DER/MER, casos de uso, dicionário de dados e prototipação |

</div>

### Estrutura do Repositório

```text
CONDOMUS/
├── app/
│   ├── Http/
│   │   ├── Controllers/     # Controladores da API REST
│   │   └── Resources/       # Serialização padronizada das respostas JSON
│   ├── Models/              # Entidades Eloquent (Morador, Sindico, Porteiro, ...)
│   ├── Service/             # Integrações externas (SmsGoService, ServiceGemini)
│   ├── EnviaSms.php         # Trait que abstrai o envio de SMS
│   ├── GeraResumoGemini.php # Trait que monta os dados para a IA
│   └── HttpResposta.php     # Trait de respostas padronizadas da API
├── bootstrap/               # Inicialização da aplicação Laravel
├── config/                  # Configurações (sanctum, services, database, ...)
├── database/
│   ├── migrations/          # Estrutura das tabelas
│   ├── seeders/             # Dados iniciais de demonstração
│   └── factories/           # Fábricas para testes
├── public/                  # Ponto de entrada web (index.php)
├── resources/               # Views Blade e arquivos CSS/JS
├── routes/
│   ├── api.php              # Rotas da API (login + perfis)
│   ├── web.php              # Rotas web
│   └── console.php          # Comandos Artisan
├── storage/                 # Logs, cache e arquivos gerados
└── tests/                   # Testes automatizados (PHPUnit)
```

### Endpoints principais da API

Todas as rotas, exceto login e redefinição de senha, exigem o header `Authorization: Bearer <token>` e são filtradas pela habilidade do perfil.

| Grupo | Prefixo | Exemplos de rotas |
| :--- | :--- | :--- |
| Autenticação | `/api` | `POST /login`, `POST /logout` |
| Perfil | `/api/perfil` | `POST /updade`, `POST /primeiroAcesso`, `GET /show/{tipoUser}` |
| Senha | `/api/redefine` | `POST /valida/conta`, `POST /valida/codigo`, `PUT /senha` |
| Síndico | `/api/sindico` | `GET /index`, `/morador/*`, `/porteiro/*`, `/regras/*`, `/laudos/*`, `/espaco/*`, `/unidade/*`, `/comunicado/*`, `/reservas/*`, `/reclamacao/*` |
| Morador | `/api/morador` | `GET /index`, `/comunicado/*`, `/reservas/*`, `/visita/*`, `/visitantes/*`, `/reclamacao/*`, `/encomenda/*` |
| Porteiro | `/api/porteiro` | `/visitante/*`, `/visita/*`, `/encomenda/*`, `/morador/*` |

---

## 🗄️ Modelagem de Dados

O banco de dados relacional foi modelado com foco em **integridade dos registros históricos** e no vínculo claro entre pessoas, unidades e ocorrências. As principais entidades são:

```mermaid
erDiagram
    UNIDADE ||--o{ MORADOR : "abriga"
    SINDICO ||--o{ COMUNICADO : "publica"
    COMUNICADO ||--o{ ENVIO : "enviado para"
    MORADOR ||--o{ ENVIO : "recebe / responde"
    MORADOR ||--o{ RESERVA : "solicita"
    ESPACO ||--o{ RESERVA : "reservado"
    MORADOR ||--o{ VISITA : "pré-registra"
    VISITANTE ||--o{ VISITA : "realiza"
    PORTEIRO ||--o{ VISITA : "registra entrada/saída"
    MORADOR ||--o{ ENCOMENDA : "recebe"
    PORTEIRO ||--o{ ENCOMENDA : "registra / entrega"
    MORADOR ||--o{ RECLAMACAO : "envia"
    SINDICO ||--o{ RECLAMACAO : "responde"
```

**Principais tabelas:** `users`, `sindicos`, `porteiros`, `moradors`, `unidades`, `visitantes`, `visitas`, `encomendas`, `espacos` (áreas comuns), `comunicados`, `envios`, `reservas`, `regras`, `laudos` e `reclamacoes`, além das tabelas de suporte do Laravel (`cache`, `jobs`, `personal_access_tokens`).

> 📐 A modelagem foi documentada com **DER lógico no BR Modelo**, diagramas de casos de uso no **Visual Paradigm** e dicionário de dados no **Microsoft Excel**.

---

## 🎯 Objetivos

### Objetivo Geral

> Desenvolver um sistema web responsivo destinado à comunicação e à organização de atividades condominiais, possibilitando o cadastro e a manutenção de informações do condomínio, a publicação e interação com comunicados, a solicitação e o controle de reservas de áreas comuns, o registro de visitantes e encomendas e o acesso a regras, laudos e históricos, de acordo com as permissões atribuídas a síndicos, moradores e porteiros.

### Objetivos Específicos

- Permitir ao síndico **gerenciar usuários, unidades, áreas comuns, regras e laudos**;
- Permitir a publicação de comunicados e a **interação dos moradores** com respostas e reações registradas;
- Possibilitar a consulta de disponibilidade, **solicitação, acompanhamento e cancelamento** de reservas;
- Possibilitar o **pré-cadastro de visitantes** pelo morador e o controle de entradas e saídas pelo porteiro;
- Registrar **recebimento, notificação e retirada de encomendas**;
- Disponibilizar **históricos de atividades** por perfil de acesso;
- Implementar **diferentes níveis de acesso** e uma interface **responsiva e de fácil utilização**.

---

## 📅 Cronograma e Metodologia

### Planejamento Geral

| Etapa | Período | Duração |
| :--- | :--- | :--- |
| Formação inicial do projeto | 10/02 a 24/02/2026 | 1 semana |
| Proposta do projeto | 02/03 a 17/03/2026 | 3 semanas |
| Levantamento de requisitos | 23/03 a 14/04/2026 | 4 semanas |
| Análise de requisitos | 27/04 a 28/04/2026 | 1 semana |
| Arquitetura e modelagem | 04/05 a 08/06/2026 | 5 semanas |
| Codificação | 09/06 a 09/11/2026 | 22 semanas |
| Implementação | 09/06 a 15/11/2026 | 23 semanas |
| Finalização do projeto | 09/11 a 23/11/2026 | 2 semanas |

### Sprints de Codificação

| Sprint | Período | Entregas principais |
| :--- | :--- | :--- |
| **01** | 28/07 a 03/08/2026 | Login e telas iniciais do síndico e do porteiro |
| **02** | 03/08 a 17/08/2026 | CRUD de moradores, áreas comuns, visitantes e encomendas |
| **03** | 24/08 a 14/09/2026 | CRUD de regras e laudos, cadastro de moradores e áreas, menu do porteiro |
| **04** | 15/09 a 28/09/2026 | Comunicados, menu do morador, visualização de regras/laudos e pré-registro de visitantes |
| **05** | 29/09 a 13/10/2026 | Autorização de reservas, módulo de visitantes, reservas do morador e melhorias de UI/UX |
| **06** | 14/10 a 26/10/2026 | Notificações SMS, reclamações, perfil, primeiro acesso, redefinição de senha e busca |

O desenvolvimento adotou práticas ágeis, com **Sprint Planning**, **Sprint Review** e **Sprint Retrospective** documentados a cada ciclo. A equipe atuou com papéis rotativos de **Scrum Master** e **Product Owner**, registrando entregas, pendências e lições aprendidas.

### Entregas Finais

| Apresentação | Data |
| :--- | :--- |
| Pitch | 09/11 a 13/11/2026 |
| Prévia | 16/11 a 17/11/2026 |
| Entrega dos trabalhos escritos | 23/11/2026 |
| Apresentação para empresários | 25/11/2026 |
| Apresentação geral da escola | 03/12/2026 |

---

## 💰 Orçamento e Viabilidade

Para avaliar a infraestrutura de hospedagem da API, do front-end e do banco de dados, foram comparadas três opções de serviços em nuvem:

| Fornecedor | Plano | Mensal | Anual |
| :--- | :--- | :---: | :---: |
| **🥇 Hostinger** | VPS KVM (API + Front + Banco) + domínio `.com.br` | R$ 43,99 | **R$ 567,88** |
| DigitalOcean | Droplet Básico SSD + domínio | R$ 55,00 | R$ 660,00 |
| Locaweb / KingHost | Servidor Cloud VPS nacional com suporte em português | R$ 65,00 | R$ 780,00 |

**Opção escolhida:** **Hostinger**, por apresentar o melhor custo-benefício anual (aproximadamente **R$ 567,88** já com o domínio registrado), atendendo aos requisitos de desempenho, estabilidade e facilidade de configuração dos subdomínios da API.

> 📊 **Conclusão:** o custo projetado comprova a excelente viabilidade financeira do CONDEX para implantação comercial em condomínios, com despesas de manutenção de baixo impacto econômico.

---

## 📈 Considerações Finais

O desenvolvimento do CONDEX teve como objetivo central **centralizar informações importantes da rotina condominial** e facilitar o acesso dos usuários aos diferentes serviços. A plataforma reúne recursos de comunicados, reservas de áreas comuns, usuários, visitantes e encomendas, tornando a comunicação entre moradores, síndicos e porteiros mais prática e contribuindo para uma administração mais organizada.

De modo geral, os resultados alcançados foram **positivos**. Foi possível avançar na implementação das principais funcionalidades previstas, contando com o feedback do professor orientador e a contribuição de um síndico, que ajudou a compreender as necessidades reais do ambiente condominial.

Ao longo do projeto, surgiram desafios relacionados à **inconsistência na estrutura do banco de dados**, regras de negócio que precisaram ser ajustadas, padronização das interfaces, integração do serviço de SMS e alinhamento entre os integrantes. Com a reorganização das prioridades, os ajustes realizados e o acompanhamento do orientador, foi possível superar boa parte dessas dificuldades e avançar no desenvolvimento.

---

## 🔮 Trabalhos Futuros

Como possibilidades de evolução do CONDEX, destacam-se:

- ✨ Aprimoramentos na **experiência do usuário**, no **desempenho** e na **segurança**;
- 📊 Melhoria dos **relatórios** e das consultas aos históricos de atividades;
- 💬 Ampliação dos **recursos de comunicação** entre moradores e administração;
- 🧪 Execução de **testes mais abrangentes** para aumentar a estabilidade e a confiabilidade da plataforma;
- 📱 Evolução contínua da solução para atender às necessidades dos usuários e contribuir para uma **gestão condominial mais eficiente e organizada**.

---

## 📚 Referências

- CFB CURSOS. **Curso de JavaScript Básico**. Disponível em: <https://www.youtube.com/playlist?list=PLx4x_zx8csUg_AxxbVWHEyAJ6cBdsYc0T>. Acesso em: 15 set. 2026.
- CFB CURSOS. **Curso de React**. Disponível em: <https://www.youtube.com/playlist?list=PLx4x_zx8csUh752BVDGZkxYpY9lS40fyC>. Acesso em: 15 set. 2026.
- JÚLIO CODE. **Curso de React JS**. Disponível em: <https://youtube.com/playlist?list=PLrE0Wm1aZt8d7bXUCynHqoQQS8z_Z9r9z>. Acesso em: 15 set. 2026.
- LIMA, Victor. **Curso de Git e GitHub [Completo]**. YouTube, 2023. Disponível em: <https://youtu.be/192HgwRgOYE>. Acesso em: 15 set. 2026.
- CURSO EM VÍDEO. **Curso de PHP e PHP POO**. Disponível em: <https://www.youtube.com/playlist?list=PLwXQLZ3FdTVEITn849NlfI9BGY-hk1wkq>. Acesso em: 15 set. 2026.
- CENTRO PAULA SOUZA. **Manual de Trabalho de Conclusão de Curso (TCC) nas ETECs**. São Paulo: CPS, 2021.
- COSTA, Maria Lélia da Silva Torquato. **Metodologia do projeto técnico**. Manaus: CETAM, 2010. Disponível em: <http://ead.ifap.edu.br/netsys/public/livros/LIVRO%20MANUTEN%C3%87%C3%83O/Modulo%20III/metodologia_projeto_tecnico.pdf>. Acesso em: 23 dez. 2021.
- Documentação oficial: [Laravel](https://laravel.com/docs) · [React](https://react.dev) · [Vite](https://vitejs.dev) · [Tailwind CSS](https://tailwindcss.com) · [MySQL](https://www.mysql.com) · [Figma](https://www.figma.com) · [GitHub](https://github.com)

---

<div align="center">

### 🏢 CONDEX — Sistema de Comunicação e Gestão Condominial

**TCC 2026 · Centro Paula Souza · Técnico em Desenvolvimento de Sistemas**

*"Organizar a rotina condominial é cuidar de cada morador."*

<br>

<img alt="Feito com Laravel" src="https://img.shields.io/badge/Feito%20com-Laravel%20%2B%20React-FF2D20?style=for-the-badge&logo=laravel&logoColor=white">

</div>
