# Laboratório AWS — Autenticação Personalizada com Amazon Cognito

Projeto de aprendizado prático sobre **autenticação customizada** na AWS usando **Amazon Cognito User Pools** e gatilhos do **AWS Lambda**. O laboratório implementa um fluxo de desafio personalizado (custom auth challenge), testa as funções e valida a execução pelos logs no **Amazon CloudWatch**.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, código de verificação real, ID de conta ou dado sensível é publicado aqui.

## Objetivos

- Criar e configurar um User Pool no Amazon Cognito para um app SPA.
- Ajustar opções de autenticação (MFA desabilitado no lab, recuperação por e-mail, política de senha).
- Implementar as três funções Lambda do fluxo de autenticação personalizada:
  - `DefineAuthChallenge`
  - `CreateAuthChallenge`
  - `VerifyAuthChallengeResponse`
- Associar os gatilhos Lambda ao User Pool.
- Criar um usuário de teste.
- Testar as funções e validar o fluxo pelos logs do CloudWatch.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Amazon Cognito User Pool** | Diretório de usuários e configuração de autenticação |
| **Custom authentication flow** | Fluxo de login personalizado com desafio próprio |
| **AWS Lambda triggers** | Funções invocadas pelo Cognito em etapas do login |
| **DefineAuthChallenge** | Decide iniciar desafio, emitir tokens ou falhar autenticação |
| **CreateAuthChallenge** | Gera o desafio (ex.: código de verificação) e parâmetros públicos/privados |
| **VerifyAuthChallengeResponse** | Compara resposta do usuário com a resposta esperada |
| **Amazon CloudWatch Logs** | Evidência de execução, depuração e validação do fluxo |
| **Princípio do menor privilégio** | Uso de role de execução adequada para as funções |

## Cenário

Uma aplicação precisa de um processo de autenticação com regra própria, diferente do fluxo padrão. O Amazon Cognito delega as decisões do desafio para funções Lambda: uma define o próximo passo, outra cria o desafio e a terceira valida a resposta informada pelo usuário.

## Arquitetura

![Arquitetura do fluxo de autenticação personalizada com Cognito e Lambda](images/arquitetura-cognito-custom-auth.svg)

Fluxo resumido:

1. O usuário inicia a autenticação no app (User Pool do Cognito).
2. O Cognito aciona **DefineAuthChallenge** para decidir o próximo passo.
3. O Cognito aciona **CreateAuthChallenge** para gerar o desafio (ex.: código).
4. O usuário responde ao desafio.
5. O Cognito aciona **VerifyAuthChallengeResponse** para validar a resposta.
6. Se aprovado, o Cognito emite tokens; se não, a autenticação falha.
7. Cada Lambda registra eventos no **CloudWatch Logs** para rastreabilidade.

## Pré-requisitos

- Conta AWS com permissões para Cognito, Lambda, IAM e CloudWatch.
- Conhecimento básico de Python (para leitura das funções) e JSON de eventos.
- No ambiente de laboratório, a role das Lambdas pode já existir.

> Em conta própria, não registre códigos/senhas reais em logs de produção e aplique políticas de senha/MFA adequadas.

## Passo a passo (resumo da prática)

### 1) Criar o User Pool no Cognito

1. No console do **Amazon Cognito**, criar um User Pool para aplicativo SPA.
2. Definir nome do app (ex.: `CustomAuthApp`) e opções de login por e-mail.
3. Ajustar atributos obrigatórios (e-mail).
4. Renomear o User Pool (ex.: `custom_app`).
5. Configurar autenticação:
   - MFA: desabilitado no lab;
   - recuperação de conta: somente e-mail;
   - política de senha personalizada (mínimo exigido pelo lab).

### 2) Criar as funções Lambda do fluxo personalizado

#### DefineAuthChallenge

- Cria a função (Python) com a role de execução do lab.
- Lógica:
  - primeira tentativa: retorna `CUSTOM_CHALLENGE` (não emite token ainda);
  - desafio aprovado: emite tokens;
  - falha/estado inválido: nega autenticação.
- Faz deploy e associa como gatilho **Define auth challenge** no User Pool.

#### CreateAuthChallenge

- Cria a função (Python) com a role de execução do lab.
- Lógica:
  - gera um código de verificação;
  - define `publicChallengeParameters` (mensagem ao usuário);
  - define `privateChallengeParameters` (resposta esperada/metadados).
- Faz deploy e associa como gatilho **Create auth challenge**.

#### VerifyAuthChallengeResponse

- Cria a função (Python) com a role de execução do lab.
- Lógica:
  - lê a resposta enviada (`challengeAnswer`);
  - compara com a resposta esperada (`privateChallengeParameters.answer`);
  - retorna `answerCorrect: true/false`.
- Faz deploy e associa como gatilho **Verify auth challenge response**.

### 3) Criar usuário de teste

1. No User Pool, criar usuário sem envio de convite.
2. Informar e-mail de teste e senha temporária definida.
3. Marcar e-mail como verificado (conforme o lab).

### 4) Testar e validar com CloudWatch

#### Teste DefineAuthChallenge
- Evento de teste com `triggerSource: DefineAuthChallenge_Authentication` e sessão vazia.
- Resultado esperado no log: início do desafio (`CUSTOM_CHALLENGE`).

#### Teste CreateAuthChallenge
- Evento de teste com e-mail do usuário.
- Resultado esperado no log: desafio criado e código gerado (apenas para validação em ambiente de lab).

#### Teste VerifyAuthChallengeResponse
- Evento de teste com `challengeAnswer` igual ao `answer` esperado.
- Resultado esperado no log: `Challenge verification result: True`.

> Observação: códigos de desafio são sensíveis. Em produção, não registrar códigos em texto puro nos logs.

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| User Pool | Criado e configurado com fluxo customizado |
| Gatilhos Lambda | 3 funções associadas ao User Pool |
| DefineAuthChallenge | Retorna desafio na primeira tentativa |
| CreateAuthChallenge | Gera desafio/código e parâmetros |
| VerifyAuthChallengeResponse | Retorna `answerCorrect=true` quando a resposta confere |
| CloudWatch Logs | Registros de execução disponíveis para as 3 funções |
| Usuário de teste | Criado para validação do fluxo |

## Boas práticas

- Nunca registrar códigos OTP/senhas em logs de produção.
- Usar MFA e políticas de senha fortes fora do ambiente de laboratório.
- Aplicar menor privilégio nas roles das funções Lambda.
- Implementar expiração e limite de tentativas para desafios.
- Validar e normalizar entradas do usuário.
- Tratar exceções e registrar apenas o necessário para auditoria/depuração.
- Proteger dados pessoais (e-mails/atributos) conforme políticas de privacidade.

## Limpeza

1. Remover gatilhos Lambda do User Pool.
2. Excluir funções Lambda de teste.
3. Excluir usuário de teste e o User Pool.
4. Remover log groups do CloudWatch se não forem mais necessários.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-cognito-custom-auth.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referências conceituais consultadas: documentação oficial do Amazon Cognito, AWS Lambda e Amazon CloudWatch (AWS), disponível em https://docs.aws.amazon.com/.

---

**Data da atividade:** 22 de outubro de 2026.
