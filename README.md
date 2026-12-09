# Clínica Veterinária — MVP em OutSystems 11

MVP de gestão de clínica veterinária desenvolvido em **OutSystems 11** (Reactive Web) em uma sprint de 3 dias, por uma pessoa.
Substitui o controle manual em Excel pelo núcleo do atendimento: **cadastros, agenda, prontuário eletrônico, imagens médicas e controle de acesso**.

## Escopo do MVP

| Funcionalidade (PDF do projeto) | Status |
|---|---|
| Cadastro de tutores e pacientes | ✅ Concluído: listas com busca, cadastro, edição, inativação lógica, CPF único |
| Agendamento de consultas sem conflito de horário | ✅ Concluído: agenda + recusa de horários sobrepostos para o mesmo veterinário |
| Prontuário eletrônico | ✅ Concluído: registro de consultas e histórico por paciente |
| Integração de imagens (radiografia, ultrassom) ao prontuário | ✅ Concluído: upload de imagem vinculado à consulta, galeria no prontuário |
| Segurança, privacidade e perfis | ✅ Concluído: roles por tela + validação de permissão na camada BL |

### Telas

| Tela | Descrição |
|---|---|
| `Home` | Painel com indicadores (tutores ativos, pacientes ativos, agendamentos do dia) |
| `Tutores` / `TutorDetalhe` | Lista com busca, novo, editar, inativar (popup de confirmação) |
| `Pacientes` / `PacienteDetalhe` | Lista com tutor, espécie, raça e sexo; acesso ao prontuário |
| `Agenda` / `AgendamentoDetalhe` | Agendamentos ativos; novo/editar com duração em minutos |
| `Prontuario` | Nova consulta, histórico, anexo e galeria de exames de imagem |

## Capturas de tela

| | |
|---|---|
| **Home: painel com indicadores**<br>![Home](docs/prints/01-home.png) | **Tutores: lista com busca e ações**<br>![Tutores](docs/prints/02-tutores.png) |
| **Regra de integridade: tutor com pacientes ativos não pode ser inativado**<br>![Bloqueio de inativação](docs/prints/03-bloqueio-tutor.png) | **Pacientes (perfil Admin): editar, prontuário e inativar**<br>![Pacientes Admin](docs/prints/04-pacientes-admin.png) |
| **Pacientes (perfil Recepção): sem acesso ao prontuário**<br>![Pacientes Recepção](docs/prints/05-pacientes-recepcao.png) | **Prontuário: histórico e radiografia anexada**<br>![Prontuário](docs/prints/06-prontuario.png) |
| **Prontuário: consulta registrada**<br>![Consulta registrada](docs/prints/06b-consulta-registrada.png) | **Agenda: agendamentos ativos**<br>![Agenda](docs/prints/07-agenda.png) |
| **Conflito de agenda: mesmo veterinário no mesmo horário é recusado**<br>![Conflito](docs/prints/08-conflito-agenda.png) | **Acesso negado: tela fora do perfil do usuário**<br>![Acesso negado](docs/prints/09-acesso-negado.png) |
| **Aplicações no Service Studio (camadas)**<br>![Service Studio](docs/prints/10-service-studio.png) | |

## Regras de negócio implementadas

| Regra | Onde fica |
|---|---|
| Agendamento recusado se o mesmo veterinário já tem outro agendamento não cancelado sobreposto | `Agenda_BL.Agendamento_Salvar` |
| Agendamentos cancelados liberam o horário | Filtro `StatusId <> Cancelado` na checagem de conflito |
| Tutor com pacientes ativos não pode ser inativado | `Pacientes_BL.Tutor_Inativar` |
| CPF único por tutor (ignorando o próprio registro na edição) | `Pacientes_BL.Tutor_Salvar` |
| Inativação lógica (`Ativo = False`) de tutores e pacientes, preservando o histórico | `Pacientes_BL` |
| Inativar e cancelar exigem perfil Admin ou Recepcionista | `CheckAdminRole()` / `CheckRecepcionistaRole()` no BL |
| Fim do agendamento calculado a partir da duração (`AddMinutes`) e duração recalculada na edição (`DiffMinutes`) | `AgendamentoDetalhe` |
| Imagem anexada sempre vinculada a uma consulta registrada | `Prontuario_BL.Anexo_Salvar` |

## Arquitetura

Segue o **Architecture Canvas** do OutSystems: dependências apenas **para baixo**, sem referências circulares.

```mermaid
flowchart TB
    subgraph EU["End-User"]
        WEB["Clinica_Web<br/>(Reactive Web)"]
    end
    subgraph CORE["Core"]
        subgraph BL["Clinica_Veterinaria_Logic (Business Logic)"]
            PBL["Pacientes_BL"]
            ABL["Agenda_BL"]
            RBL["Prontuario_BL"]
        end
        subgraph CS["Clinica_Veterinaria_CS (Core Services)"]
            PCS["Pacientes_CS"]
            ACS["Agenda_CS"]
            RCS["Prontuario_CS"]
        end
    end
    subgraph FD["Foundation"]
        SEG["Clinica_Seguranca<br/>(roles)"]
    end
    WEB --> PBL & ABL & RBL
    WEB -. "tipos de entidade e leituras" .-> PCS & ACS & RCS
    PBL --> PCS
    ABL --> ACS
    RBL --> RCS
    ABL --> PCS
    RBL --> PCS & ACS
    WEB --> SEG
    PBL & ABL & RBL --> SEG
```

### Aplicações e módulos

| Aplicação | Módulo | Camada | Responsabilidade |
|---|---|---|---|
| `Clinica_Veterinaria` | `Clinica_Web` | End-User | Telas, navegação, validações de formulário, feedback ao usuário |
| `Clinica_Veterinaria_Logic` | `Pacientes_BL` | Core / Business Logic | Regras de tutores e pacientes (`Tutor_Salvar`, `Tutor_Inativar`, `Paciente_Salvar`) |
| `Clinica_Veterinaria_Logic` | `Agenda_BL` | Core / Business Logic | Regras de agendamento, incluindo a checagem de conflito |
| `Clinica_Veterinaria_Logic` | `Prontuario_BL` | Core / Business Logic | Regras de consultas e anexos |
| `Clinica_Veterinaria_CS` | `Pacientes_CS` | Core / Core Services | Entidades Tutor, Paciente, Raça e estáticas Espécie e Sexo |
| `Clinica_Veterinaria_CS` | `Agenda_CS` | Core / Core Services | Entidades Agendamento e Veterinario; estáticas TipoAgendamento e StatusAgendamento |
| `Clinica_Veterinaria_CS` | `Prontuario_CS` | Core / Core Services | Entidades Consulta e AnexoExame |
| `Clinica_Veterinaria_Foundation` | `Clinica_Seguranca` | Foundation | Roles `Admin`, `Recepcionista`, `Veterinario` |

### Decisões de arquitetura

- **Lógica de negócio separada da interface.** Toda regra e validação de negócio fica em módulos `_BL` (server actions Public). A web só orquestra telas e consome essas ações.
- **Retorno padronizado.** As ações BL devolvem a estrutura `Resultado` (`Sucesso`, `Mensagem`, `Id`). A tela decide o feedback (mensagem de sucesso ou erro) a partir dela.
- **Controle de acesso em três níveis.**
  1. **Tela:** cada tela restringe as roles (Anonymous e Registered desmarcados). Acesso fora do perfil cai na tela de acesso negado.
  2. **Interface:** botões de ação (prontuário, inativar, cancelar) e o item de menu Tutores são ocultados conforme o perfil. Como as funções `Check<Role>Role()` não estão disponíveis em expressões do lado do cliente no Reactive, uma Data Action server-side (`GetPermissoes`) devolve flags booleanas para o `Visible` dos widgets.
  3. **Lógica:** as ações BL validam a role antes de gravar, então a regra vale mesmo se a ação for chamada fora da tela.
- **Exclusão lógica.** Tutores e pacientes são inativados (`Ativo = False`) em vez de apagados, preservando o histórico médico. As chaves estrangeiras usam *Delete Rule = Protect*.
- **Dados de domínio fixos como Static Entities** (Espécie, Sexo).
- **Unicidade de CPF** validada no BL (consulta com `Tutor.Id <> In_Tutor.Id` para permitir a edição do próprio registro).
- **Web referencia o CS** apenas para tipos de entidade e leituras simples (listas e dropdowns). Escrita e regras passam sempre pelo BL.

## Modelo de dados

```mermaid
erDiagram
    TUTOR ||--o{ PACIENTE : possui
    ESPECIE ||--o{ PACIENTE : classifica
    ESPECIE ||--o{ RACA : agrupa
    RACA |o--o{ PACIENTE : "opcional"
    SEXO ||--o{ PACIENTE : define
    PACIENTE ||--o{ AGENDAMENTO : tem
    PACIENTE ||--o{ CONSULTA : tem
    CONSULTA ||--o{ ANEXO_EXAME : contem

    TUTOR {
        id Id PK
        text Nome
        text CPF
        text Telefone
        text Email
        text Endereco
        bool Ativo
    }
    PACIENTE {
        id Id PK
        text Nome
        id EspecieId FK
        id RacaId FK
        id SexoId FK
        date DataNascimento
        decimal Peso
        text Observacoes
        id TutorId FK
        bool Ativo
    }
    RACA {
        id Id PK
        text Nome
        id EspecieId FK
    }
    VETERINARIO ||--o{ AGENDAMENTO : atende
    AGENDAMENTO {
        id Id PK
        id PacienteId FK
        id VeterinarioId FK
        datetime DataHoraInicio
        datetime DataHoraFim
        id TipoId FK
        id StatusId FK
        text Observacoes
    }
    VETERINARIO {
        id Id PK
        text Nome
        text CRMV
        bool Ativo
    }
    CONSULTA {
        id Id PK
        id PacienteId FK
        datetime DataHora
        text Queixa
        text Diagnostico
        text Tratamento
    }
    ANEXO_EXAME {
        id Id PK
        id ConsultaId FK
        text NomeArquivo
        text TipoExame
        binary Arquivo
        datetime DataUpload
    }
```


### Regra de conflito de agenda

Um novo agendamento é recusado quando já existe, para o **mesmo veterinário**, outro agendamento **não cancelado** que se sobreponha:

```
Existente.DataHoraInicio < Novo.DataHoraFim  AND  Existente.DataHoraFim > Novo.DataHoraInicio
```

Na edição, o próprio registro é ignorado (`Existente.Id <> Novo.Id`).

## Perfis e permissões

| Perfil | Tutores | Pacientes | Agenda | Prontuário e imagens |
|---|---|---|---|---|
| `Admin` | Total | Total | Total | Total |
| `Recepcionista` | Cadastrar, editar, inativar | Cadastrar, editar, inativar | Agendar, editar, cancelar | Sem acesso |
| `Veterinario` | Sem acesso (menu oculto) | Consultar e editar (sem inativar) | Consultar e agendar (sem cancelar) | Registrar consultas e anexar exames |

Usuários de teste: `recepcao.teste` (Recepcionista) e `vet.teste` (Veterinario). O administrador usa a role `Admin`.

## Estrutura do repositório

```
clinica-veterinaria-outsystems/
├── README.md
├── apps/                       # exportações do Service Studio
│   ├── Clinica_Veterinaria.oap
│   ├── Clinica_Veterinaria_Logic.oap
│   ├── Clinica_Veterinaria_CS.oap
│   └── Clinica_Veterinaria_Foundation.oap
├── docs/
│   ├── prints/                 # telas do sistema
│   └── roteiro-de-teste.md
└── demo-data/                  # dados fictícios para demonstração
```

## Como executar

1. Importe os arquivos `.oap` em um ambiente OutSystems 11 (Personal Environment serve).
2. Publique na ordem das camadas: `Clinica_Veterinaria_Foundation` → `Clinica_Veterinaria_CS` → `Clinica_Veterinaria_Logic` → `Clinica_Veterinaria`.
3. Dependência externa: Forge **FeedbackMessageUtilsReactive** (mensagens com fechamento automático).
4. Crie um usuário na aplicação **Users** e atribua as roles de `Clinica_Seguranca`.
5. Acesse `https://<ambiente>/Clinica_Web`.

## Problemas encontrados e como foram resolvidos

| Problema | Causa | Solução |
|---|---|---|
| Paciente inativado continuava na lista | Filtro único `busca or ... and Ativo = True`: o `and` tem precedência sobre o `or` | Busca entre parênteses e `Ativo = True` em um filtro separado (filtros de aggregate são combinados com AND) |
| "Novo agendamento" sobrescrevia um registro existente | Aggregate `GetAgendamentoById` sem filtro devolvia o primeiro registro | Filtro `Agendamento.Id = AgendamentoId` |
| Dropdown parecia preenchido, mas gravava vazio | Sem Empty Text, o primeiro item aparecia selecionado sem estar na variável | Empty Text "Selecione..." + Mandatory |
| `CheckAdminRole()` dava "Unknown function" no `Visible` | Funções de role só existem no servidor | Data Action `GetPermissoes` com flags booleanas |
| Duração errada ao editar agendamento | Duração não era gravada, só início e fim | Recalculada com `DiffMinutes(DataHoraInicio, DataHoraFim)` no OnAfterFetch |
| Upload sem consulta vinculada | Id da consulta recém-criada não era guardado na tela | Variável `ConsultaIdAtual` preenchida com o `Id` devolvido pelo BL |
| Consulta podia ser salva em duplicidade | Formulário continuava preenchido após salvar | Campos limpos no Assign após o sucesso |
| Dependência circular entre módulos de lógica | `Agenda_BL` referenciava `Prontuario_BL` | Removida: módulos BL só dependem de CS e Foundation |

## Roadmap (fora do MVP)

- Internação e controle de leitos (incluindo leitos do 2º andar)
- Estoque de medicamentos e insumos
- Financeiro e cobrança
- Cirurgias detalhadas
- Notificações por WhatsApp e e-mail
- Importação do Excel existente
- Treinamento de estagiários
- Regra de inativação de tutor com agendamentos futuros
- Edição de consultas, exclusão de anexos e calendário visual da agenda
- Vincular `Veterinario` ao usuário do sistema (`User`)
- Validação de dígitos do CPF e máscaras de entrada

## Tecnologias

OutSystems 11 (Service Studio 11.55) · Reactive Web · OutSystems UI · Forge: FeedbackMessageUtilsReactive
