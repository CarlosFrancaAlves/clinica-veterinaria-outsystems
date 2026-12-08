# Roteiro de teste

Pré-requisito: usuários criados na aplicação **Users** com roles de `Clinica_Seguranca`.

| Usuário | Roles |
|---|---|
| `admin.teste` | Admin |
| `recepcao.teste` | Recepcionista |
| `vet.teste` | Veterinario |

## 1. Acesso

| # | Passo | Resultado esperado |
|---|---|---|
| 1.1 | Abrir `/Clinica_Web` sem login | Redireciona para a tela de login |
| 1.2 | Login com senha inválida | Mensagem "Invalid username or password" |
| 1.3 | Login com `admin.teste` | Abre a tela de Tutores, com o menu lateral |

## 2. Tutores

| # | Passo | Resultado esperado |
|---|---|---|
| 2.1 | Novo Tutor, salvar com campos vazios | Bloqueia; Nome e Telefone indicam campo obrigatório |
| 2.2 | Preencher Nome, CPF e Telefone e salvar | Volta à lista com a mensagem "Tutor salvo com sucesso!" (some sozinha) |
| 2.3 | Novo tutor com o mesmo CPF | Mensagem de erro "CPF já cadastrado"; formulário mantém os dados |
| 2.4 | Editar (lápis), alterar o telefone e salvar | Dados carregados; lista atualizada; sem erro de CPF duplicado |
| 2.5 | Buscar por nome, CPF ou telefone | Lista filtrada |
| 2.6 | Inativar (X) e confirmar | Popup fecha, tutor some da lista, mensagem de sucesso |
| 2.7 | Inativar (X) e cancelar | Popup fecha, nada muda |

## 3. Pacientes

| # | Passo | Resultado esperado |
|---|---|---|
| 3.1 | Novo paciente sem Nome, Espécie, Sexo ou Tutor | Bloqueia com validação |
| 3.2 | Novo paciente completo | Aparece na lista com Tutor, Espécie e Sexo |
| 3.3 | Escolher Espécie e depois Raça | Raças filtradas pela espécie (se implementado) |
| 3.4 | Inativar paciente | Some da lista |

## 4. Agenda (quando implementada)

| # | Passo | Resultado esperado |
|---|---|---|
| 4.1 | Agendar paciente com veterinário em horário livre | Agendamento criado |
| 4.2 | Agendar outro paciente, mesmo veterinário, horário sobreposto | Recusado com mensagem de conflito |
| 4.3 | Mesmo horário com outro veterinário | Permitido |
| 4.4 | Cancelar o primeiro e repetir 4.2 | Permitido (cancelados não contam) |

## 5. Prontuário e imagens (quando implementado)

| # | Passo | Resultado esperado |
|---|---|---|
| 5.1 | Abrir o prontuário de um paciente | Histórico de consultas em ordem decrescente |
| 5.2 | Registrar consulta | Aparece no histórico |
| 5.3 | Anexar radiografia (imagem) | Miniatura exibida e arquivo baixável |

## 6. Perfis

| # | Passo | Resultado esperado |
|---|---|---|
| 6.1 | Logar com `recepcao.teste` | Acessa Tutores, Pacientes e Agenda; sem acesso ao prontuário (conforme as roles aplicadas) |
| 6.2 | Logar com `vet.teste` | Acessa o que a role permite |
| 6.3 | Acessar tela sem permissão pela URL | Redireciona para o login ou mostra acesso negado |
| 6.4 | Chamar ação BL sem role | Retorna `Sucesso = False` com mensagem de permissão |
