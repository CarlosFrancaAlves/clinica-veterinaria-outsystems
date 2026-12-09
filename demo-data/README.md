# Dados de demonstração

Todos os dados são **fictícios**. Os registros abaixo são os que aparecem nas capturas de tela (`docs/prints/`) e foram cadastrados pela própria interface, para validar as regras.

## Usuários

| Usuário | Role | Uso |
|---|---|---|
| Administrador do ambiente | `Admin` | Acesso total |
| `recepcao.teste` | `Recepcionista` | Valida a ocultação do prontuário e o acesso negado |
| `vet.teste` | `Veterinario` | Valida a ocultação de Tutores e das ações de inativar e cancelar |

Os usuários são criados na aplicação **Users** do ambiente. As senhas não fazem parte do repositório.

## Veterinários

| Nome |
|---|
| Dra. Ana |
| Dr. Bruno |

## Tutores

| Nome | CPF | Telefone |
|---|---|---|
| Mariana Souza | 111.444.777-35 | (43) 99999-0001 |

## Pacientes

| Nome | Espécie | Sexo | Tutor |
|---|---|---|---|
| Thor | Cachorro | Macho | Mariana Souza |
| Mel | Cachorro | Fêmea | Mariana Souza |

## Agendamentos (teste de conflito)

| Paciente | Veterinário | Início | Duração | Resultado esperado |
|---|---|---|---|---|
| Thor | Dra. Ana | 07/12/2026 14:00 | 30 min | Criado |
| Mel | Dr. Bruno | 07/12/2026 14:15 | 30 min | Criado (veterinário diferente) |
| Mel | Dra. Ana | 07/12/2026 14:00 | 30 min | **Recusado**: "Horário indisponível: o veterinário já tem um agendamento neste período." |

Para testar a liberação de horário: cancele o agendamento do Thor (X na Agenda) e repita o último. Ele passa a ser aceito, porque cancelados não contam no conflito.

## Inativação com integridade

| Ação | Resultado esperado |
|---|---|
| Inativar a tutora Mariana Souza | **Recusado**: ela possui pacientes ativos (Thor e Mel) |
| Inativar Thor e Mel e depois a tutora | Permitido |

## Prontuário

| Paciente | Queixa | Diagnóstico | Tratamento | Anexo |
|---|---|---|---|---|
| Mel | pata quebrada | fazer raio x | imobilizar | Radiografia (`dog x-ray.jpeg`) |

## Imagens

Use imagens de teste ilustrativas (JPG ou PNG), como uma radiografia de exemplo. Não use imagens de pacientes reais.
