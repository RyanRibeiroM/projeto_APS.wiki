# Casos de Usos 

## Cadastro de Usuário

## Descrição  
O caso de uso descreve o processo pelo qual novos usuários (alunos ou professores) podem se cadastrar na plataforma educacional para acessar suas funcionalidades, como gerenciamento de aulas, materiais didáticos e avaliações.  

---

## Objetivo  
Permitir que novos usuários se registrem na plataforma de maneira prática e segura, fornecendo informações pessoais e criando credenciais de acesso.  

---

## Atores Envolvidos  
- **Usuário**: Aluno ou professor que deseja criar uma conta.    

---

## Fluxo Principal  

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

---

## Fluxos Alternativos  

### Dados inválidos no formulário  
1. Caso o sistema identifique um erro em algum campo (ex.: CPF inválido ou senha fraca), exibe uma mensagem de erro específica ao usuário.  
2. O sistema permite que o usuário corrija os campos incorretos e tente novamente.  

### Email já cadastrado  
1. Se o email informado já estiver associado a outro usuário, o sistema exibe a mensagem: **"Este email já está cadastrado. Tente fazer login ou recuperar sua senha."**.  
2. O processo de cadastro é interrompido.  

---

## Pós-condições  
- O usuário será registrado na plataforma com um perfil (Aluno ou Professor).  
- As informações do cadastro estarão armazenadas no banco de dados e disponíveis para futuras autenticações.  

---

## 🛠 Requisitos Funcionais Atendidos  
- Cadastro de novos usuários.  
- Validação de dados de entrada (email, CPF, senha).  

---

## 📊 Cenários de Exemplo  

### ✅ Cenário 1: Cadastro bem-sucedido  
**Entrada**: Nome: João Silva, Email: joao@email.com, CPF: 123.456.789-09, Senha: @Senha123  
**Resultado esperado**: O sistema exibe a mensagem **"Cadastro realizado com sucesso!"** e redireciona para a página de login.  

### ❌ Cenário 2: CPF inválido  
**Entrada**: Nome: João Silva, Email: joao@email.com, CPF: 123.456.789-00, Senha: @Senha123  
**Resultado esperado**: O sistema exibe a mensagem **"CPF inválido. Por favor, insira um CPF válido."**.  

---

## Notas e Considerações   
- Emails deverão seguir o padrão **nome@dominio.com**.  

---

## Diagrama de Caso de Uso  

```plaintext
+----------------------------------+
|          Usuário                 |
|    (Aluno ou Professor)          |
+----------------------------------+
            |
            v
+-------------------------+
| Acessa página "Cadastro"|
+-------------------------+
            |
            v
+-----------------------------+
| Preenche formulário e envia |
+-----------------------------+
            |
            v
+-------------------------------+
|  Sistema valida informações   |
| e armazena no banco de dados  |
+-------------------------------+
