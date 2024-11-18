#Casos de usos 

## Cadastro de Usuário

**Descrição**:O caso de uso descreve o processo pelo qual novos usuários (alunos ou professores) podem se cadastrar na plataforma educacional para acessar suas funcionalidades, como gerenciamento de aulas, materiais didáticos e avaliações.  

**Objetivo**:Permitir que novos usuários se registrem na plataforma de maneira prática e segura, fornecendo informações pessoais e criando credenciais de acesso.  

**Atores Envolvidos**  
- **Usuário**: Aluno ou professor que deseja criar uma conta.    

**Fluxo Principal** 

1. O usuário acessa a página inicial da plataforma e seleciona a opção **"Cadastre-se"**.  
2. O sistema exibe um formulário de cadastro com os seguintes campos:  
   - Nome completo  
   - Email  
   - CPF  
   - Data de nascimento  
   - Tipo de usuário (Aluno ou Professor)  
   - Senha  
   - Confirmação de senha  
3. O usuário preenche todos os campos obrigatórios.  
4. O sistema valida os dados fornecidos:  
   - Verifica a formatação do email.  
   - Confirma se o CPF é válido.  
   - Garante que a senha atende aos critérios de segurança (mínimo de 8 caracteres, pelo menos 1 número e 1 caractere especial).  
   - Confirma que a senha e a confirmação coincidem.  
5. Caso os dados estejam corretos, o sistema armazena as informações no banco de dados e exibe uma mensagem de sucesso: **"Cadastro realizado com sucesso!"**.  
6. O usuário é redirecionado para a página de login.  

**Fluxos Alternativos**  

**Dados inválidos no formulário** 
1. Caso o sistema identifique um erro em algum campo (ex.: CPF inválido ou senha fraca), exibe uma mensagem de erro específica ao usuário.  
2. O sistema permite que o usuário corrija os campos incorretos e tente novamente.  

**Email já cadastrado**  
1. Se o email informado já estiver associado a outro usuário, o sistema exibe a mensagem: **"Este email já está cadastrado. Tente fazer login ou recuperar sua senha."**.  
2. O processo de cadastro é interrompido.  

**Pós-condições***  
- O usuário será registrado na plataforma com um perfil (Aluno ou Professor).  
- As informações do cadastro estarão armazenadas no banco de dados e disponíveis para futuras autenticações.  

**Requisitos Funcionais Atendidos**  
- Cadastro de novos usuários.  
- Validação de dados de entrada (email, CPF, senha).  

**Cenários de Exemplo**  

**Cenário 1**: Cadastro bem-sucedido  
**Entrada**: Nome: João Silva, Email: joao@email.com, CPF: 123.456.789-09, Senha: @Senha123  
**Resultado esperado**: O sistema exibe a mensagem **"Cadastro realizado com sucesso!"** e redireciona para a página de login.  

**Cenário 2**: CPF inválido  
**Entrada**: Nome: João Silva, Email: joao@email.com, CPF: 123.456.789-00, Senha: @Senha123  
**Resultado esperado**: O sistema exibe a mensagem **"CPF inválido. Por favor, insira um CPF válido."**.  
**Notas e Considerações**   
- Emails deverão seguir o padrão **nome@dominio.com**.  

---

## Adicionar Tarefa para uma Turma

**Identificação**

- **Nome:** Adicionar Tarefa para uma Turma
- **Ator Principal:** Professor
- **Atores Secundários:** Sistema Educacional, Banco de Dados
- **Descrição:** Este caso de uso descreve o processo pelo qual um professor adiciona uma nova tarefa para uma turma, especificando detalhes como título, descrição, prazo e anexos.

**Fluxo Principal**

1. O professor acessa o sistema educacional e realiza login.
2. O sistema valida as credenciais e exibe o painel principal.
3. O professor navega até a seção "Minhas Turmas" e seleciona a turma desejada.
4. O professor clica na opção "Adicionar Tarefa".
5. O sistema exibe um formulário para o cadastro da nova tarefa.
6. O professor preenche os seguintes campos no formulário:
   - **Título da Tarefa:** Nome que identifica a tarefa.
   - **Descrição:** Detalhes e orientações para os alunos.
   - **Prazo de Entrega:** Data e hora limite para envio da tarefa.
   - **Anexos:** Arquivos relacionados à tarefa (opcional).
7. O professor clica no botão "Salvar Tarefa".
8. O sistema valida os dados fornecidos:
   - Todos os campos obrigatórios estão preenchidos.
   - A data e hora do prazo são válidas.
   - Os anexos, se fornecidos, estão no formato e tamanho permitidos.
9. O sistema salva a tarefa no banco de dados e associa a tarefa à turma selecionada.
10. O sistema notifica os alunos da turma sobre a nova tarefa.

**Fluxos Alternativos**

**A1: Dados inválidos no formulário**

1. O sistema detecta campos obrigatórios não preenchidos ou dados inválidos.
2. O sistema exibe mensagens de erro indicando os problemas.
3. O professor corrige os dados e tenta salvar novamente.

**A2: Falha no upload de anexos**

1. O sistema detecta falha no envio de um ou mais anexos.
2. O sistema exibe uma mensagem informando o problema.
3. O professor pode tentar o envio novamente ou optar por salvar a tarefa sem anexos.

**A3: Sessão expirada**

1. A sessão do professor expira antes de salvar a tarefa.
2. O sistema redireciona o professor para a tela de login.
3. Após novo login, o sistema permite continuar o processo de onde parou.

**Requisitos Especiais**

- O sistema deve permitir anexos com tamanho máximo de 10 MB.
- Notificações para os alunos devem ser enviadas instantaneamente após o cadastro da tarefa.
- O formulário deve validar os dados em tempo real para facilitar a correção de erros.

**Pré-condições**

- O professor deve estar autenticado no sistema.
- A turma selecionada deve estar cadastrada e ativa no sistema.

**Pós-condições**
- A tarefa é registrada no banco de dados e vinculada à turma selecionada.
- Os alunos são notificados sobre a nova tarefa.

---
