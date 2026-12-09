# Roteiro de teste

Pré-requisito: usuários criados na aplicação **Users** com as roles de `Clinica_Seguranca`.

| Usuário | Role |
|---|---|
| Administrador do ambiente | Admin |
| `recepcao.teste` | Recepcionista |
| `vet.teste` | Veterinario |

## 1. Acesso

| # | Passo | Resultado esperado |
|---|---|---|
| 1.1 | Abrir `/Clinica_Web` sem login | Redireciona para a tela de login |
| 1.2 | Login com senha inválida | Mensagem de credenciais inválidas |
| 1.3 | Login como Admin | Abre a Home com os indicadores e o menu lateral |

## 2. Tutores

| # | Passo | Resultado esperado |
|---|---|---|
| 2.1 | Novo Tutor, salvar com campos vazios | Bloqueia; campos obrigatórios sinalizados |
| 2.2 | Preencher Nome, CPF e Telefone e salvar | Volta à lista com a mensagem de sucesso (some sozinha) |
| 2.3 | Novo tutor com o mesmo CPF | Mensagem de erro de CPF já cadastrado; formulário mantém os dados |
| 2.4 | Editar (lápis), alterar o telefone e salvar | Dados carregados; lista atualizada; sem erro de CPF duplicado |
| 2.5 | Buscar por nome, CPF ou telefone | Lista filtrada |
| 2.6 | Inativar tutor **com** pacientes ativos | Recusado: "Este tutor possui pacientes ativos. Inative os pacientes antes de inativar o tutor." |
| 2.7 | Inativar tutor **sem** pacientes ativos e confirmar | Popup fecha, tutor some da lista, mensagem de sucesso |
| 2.8 | Inativar (X) e cancelar no popup | Popup fecha, nada muda |

## 3. Pacientes

| # | Passo | Resultado esperado |
|---|---|---|
| 3.1 | Novo paciente sem Nome, Espécie, Sexo ou Tutor | Bloqueia com validação |
| 3.2 | Novo paciente completo | Aparece na lista com Tutor, Espécie e Sexo |
| 3.3 | Inativar paciente | Some da lista e da contagem da Home |

## 4. Agenda

| # | Passo | Resultado esperado |
|---|---|---|
| 4.1 | Agendar Thor com a Dra. Ana, 07/12 14:00, 30 min | Agendamento criado |
| 4.2 | Agendar Mel com a Dra. Ana no mesmo horário | Recusado: "Horário indisponível: o veterinário já tem um agendamento neste período." |
| 4.3 | Agendar Mel com o Dr. Bruno, 14:15 | Permitido (veterinário diferente) |
| 4.4 | Cancelar o agendamento do Thor e repetir 4.2 | Permitido (cancelados não contam no conflito) |
| 4.5 | Editar um agendamento | Duração carregada corretamente; salvar não acusa conflito com ele mesmo |

## 5. Prontuário e imagens

| # | Passo | Resultado esperado |
|---|---|---|
| 5.1 | Abrir o prontuário de um paciente (ícone de pasta) | Dados do paciente e histórico de consultas |
| 5.2 | Registrar consulta | Mensagem de sucesso, linha nova no histórico, formulário limpo |
| 5.3 | Anexar radiografia (JPG/PNG) logo após salvar a consulta | Miniatura exibida na galeria com tipo e nome do arquivo |

## 6. Perfis

| # | Passo | Resultado esperado |
|---|---|---|
| 6.1 | Logar com `recepcao.teste` e abrir Pacientes | Sem o ícone de prontuário |
| 6.2 | Como `recepcao.teste`, abrir `/Clinica_Web/Prontuario?PacienteId=1` pela URL | Tela "Você não tem permissão para acessar esta tela." |
| 6.3 | Logar com `vet.teste` | Menu sem Tutores; em Pacientes e Agenda, sem os ícones de inativar e cancelar |
| 6.4 | Como `vet.teste`, abrir `/Clinica_Web/Tutores` pela URL | Tela de acesso negado |
| 6.5 | Chamar ação BL de inativação sem a role adequada | Retorna `Sucesso = False` com mensagem de permissão |
