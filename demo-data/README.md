# Dados de demonstração

Todos os dados são **fictícios**. Cadastre pela própria interface para validar as regras.

## Tutores

| Nome | CPF | Telefone | Email | Endereço |
|---|---|---|---|---|
| Mariana Souza | 111.444.777-35 | (43) 99999-0001 | mariana.souza@exemplo.com | Rua das Flores, 120 |
| Ricardo Lima | 529.982.247-25 | (43) 99999-0002 | ricardo.lima@exemplo.com | Av. Brasil, 850 |
| Fernanda Costa | 390.533.447-05 | (43) 99999-0003 | fernanda.costa@exemplo.com | Rua Sergipe, 45 |
| Paulo Mendes | 935.411.347-80 | (43) 99999-0004 | paulo.mendes@exemplo.com | Rua Paraná, 300 |

## Pacientes

| Nome | Espécie | Raça | Sexo | Nascimento | Peso (kg) | Tutor |
|---|---|---|---|---|---|---|
| Thor | Cachorro | Labrador | Macho | 2020-03-10 | 31,5 | Mariana Souza |
| Mel | Cachorro | Poodle | Fêmea | 2019-07-22 | 6,8 | Mariana Souza |
| Luna | Gato | Siamês | Fêmea | 2021-01-15 | 4,1 | Ricardo Lima |
| Bob | Cachorro | SRD | Macho | 2018-11-02 | 12,4 | Fernanda Costa |
| Pipoca | Coelho | — | Fêmea | 2022-05-30 | 2,2 | Paulo Mendes |

## Agendamentos (para testar o conflito)

| Paciente | Veterinário | Início | Fim | Tipo | Resultado esperado |
|---|---|---|---|---|---|
| Thor | vet.teste | 08/12 09:00 | 08/12 09:30 | Consulta | Criado |
| Mel | vet.teste | 08/12 09:15 | 08/12 09:45 | Consulta | **Recusado** (sobrepõe) |
| Mel | vet.teste | 08/12 09:30 | 08/12 10:00 | Consulta | Criado (começa quando o anterior termina) |
| Luna | outro veterinário | 08/12 09:00 | 08/12 09:30 | Exame | Criado (veterinário diferente) |

## Consultas

| Paciente | Queixa | Diagnóstico | Tratamento |
|---|---|---|---|
| Thor | Claudicação na pata traseira | Entorse leve | Repouso e anti-inflamatório por 5 dias |
| Luna | Vômitos há 2 dias | Gastrite | Dieta leve e protetor gástrico |

## Imagens

Use imagens ilustrativas de domínio público (JPG ou PNG) como radiografia ou ultrassom. Não utilize exames reais de animais atendidos, pois são dados sensíveis dos tutores.
