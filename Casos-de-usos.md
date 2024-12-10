# Casos de usos 

## Cadastro de Usuário

**Descrição:** O caso de uso descreve o processo pelo qual novos usuários (alunos ou professores) podem se cadastrar na plataforma educacional para acessar suas funcionalidades, como gerenciamento de aulas, materiais didáticos e avaliações.  

**Objetivo:** Permitir que novos usuários se registrem na plataforma de maneira prática e segura, fornecendo informações pessoais e criando credenciais de acesso.  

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

**Pré-requisitos**  

- O email e CPF fornecidos não podem estar vinculados a um cadastro existente no sistema.     
 

**Resultados Esperados***  
- O usuário será registrado na plataforma com um perfil (Aluno ou Professor).  
- As informações do cadastro estarão armazenadas no banco de dados e disponíveis para futuras autenticações.  

**Requisitos e Restrições**  
- Cadastro de novos usuários.  
- Validação de dados de entrada (email, CPF, senha).   

---

## Adicionar Tarefa para uma Turma

**Descrição:** Este caso de uso descreve o processo pelo qual um professor adiciona uma nova tarefa para uma turma, especificando detalhes como título, descrição, prazo e anexos.

**Objetivo:** Permitir que o professor registre e gerencie tarefas para suas turmas, proporcionando clareza e organização no acompanhamento de atividades acadêmicas pelos alunos.

**Atores Envolvidos**

- **Professor:** Professor que deseja enviar uma nova tarefa aos seus alunos de uma turma específica 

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

**Dados inválidos no formulário**

1. O sistema detecta campos obrigatórios não preenchidos ou dados inválidos.
2. O sistema exibe mensagens de erro indicando os problemas.
3. O professor corrige os dados e tenta salvar novamente.

**Falha no upload de anexos**

1. O sistema detecta falha no envio de um ou mais anexos.
2. O sistema exibe uma mensagem informando o problema.
3. O professor pode tentar o envio novamente ou optar por salvar a tarefa sem anexos.

**Sessão expirada**

1. A sessão do professor expira antes de salvar a tarefa.
2. O sistema redireciona o professor para a tela de login.
3. Após novo login, o sistema permite continuar o processo de onde parou.

**Pré-requisitos**

- O professor deve estar autenticado no sistema.
- A turma selecionada deve estar cadastrada e ativa no sistema.

**Resultados Esperados**

- A tarefa é registrada no banco de dados e vinculada à turma selecionada.
- Os alunos são notificados sobre a nova tarefa.

**Requisitos e Restrições**

- O sistema deve permitir anexos com tamanho máximo de 10 MB (por exemplo).
- Notificações para os alunos devem ser enviadas instantaneamente após o cadastro da tarefa.
- O formulário deve validar os dados em tempo real para facilitar a correção de erros.

---


## Avaliação e feedback de atividades

**Descrição:** O caso de uso descreve como se dá o processo de avaliação pelos professores as atividades dos alunos, possibilitando correção e comentários nas atividades.

**Objetivo:** Possibilitar a comunicação mais estreita entre aluno e professor em relação a erros, acertos e correções para as atividades enviadas pelos alunos.

**Atores envolvidos**
- **Aluno:** O aluno enviará a atividades para o professor.
- **Professor**: Fornece a correção e comentários a respeito das atividades recebidas.

**Fluxo Principal**
1. O usuário, acessando a aba de atividades pendentes, envia para o professor os arquivos da atividade respondida ou um comentário com a resposta, e marca a atividade como concluída.
2. O professor acessa a turma, clica na aba das atividades, selecionando a atividade desejada ele verá as respostas dos alunos, podendo clicar para conferir anexos, comentários ou respostas do formulário de cada aluno.
3. O professor atribui uma nota de 0 a 10 para a atividade do aluno.
4. Se for necessário um comentário adicional sobre a atividade ele utilizará o campo de comentários particulares para enviar esse retorno para o aluno.
5. O aluno receberá uma notificação por e-mail com a sua nota e os comentários do professor acerca da sua atividade
	- O aluno também poderá ver a nota e os comentários acessando a seção da atividade na plataforma.

**Fluxos Alternativos**
**O aluno apenas marca a atividade como concluída, sem anexar arquivo ou escrever comentários, marcando apenas a atividade como concluída:**
1. O sistema exibirá uma mensagem perguntando se ele realmente deseja marcar essa atividade como concluída.
**Ocorre um erro no envio do anexo com a resposta da atividade.**
1. O sistema exibirá uma mensagem avisando sobre o erro e cancelará o envio da atividade.
**A atividade passou do prazo de envio e o aluno tenta enviar a resposta.**
1. A atividade será enviada, mas com um selo que "Enviada com atraso".
**O professor não escreve nenhum comentário na resposta do aluno e aperta, após colocar a nota da atividade, em enviar:**
1. Uma mensagem aparecerá perguntando se ele tem certeza que a atividade não necessita de um comentário.

**Pré-requisitos**
- O aluno deve estar autenticado no sistema.
- O professor deve estar autenticado no sistema.
- O sistema deve estar operacional no momento.

**Resultado esperado**
- O aluno terá controle acerca do seu progresso na disciplina pelos comentários e notas fornecidos pelo professor.


**Requisitos e restrições**
- Envio de atividades permitindo anexos múltiplos com tamanho máximo de cada anexo de 25 MB.
- Notificação no momento em que notas e comentários forem enviadas.
- O sistema deve informar ao aluno sobre o estado do envio da atividade.
- O sistema deve fazer a gestão de prazo, identificando envios feitos após o prazo final.
- Deve-se garantir que apenas professores autenticados e responsáveis pela disciplina possam corrigir atividades.
- Para o sistema cabe a função de validar os arquivos enviados, pois deve-se aceitar apenas formatos de arquivo suportados (por exemplo, PDF, DOCX, ou imagens).

---


## Inscrição do Aluno em uma turma

**Descrição:** O caso de uso descreve o processo pelo qual um aluno pode se inscrever em uma turma utilizando um código único, gerado pelo professor. Além disso, são abordados métodos alternativos de inscrição, como uso de link ou inserção manual do aluno pelo professor.

**Objetivo:** Permitir que os alunos se inscrevam em turmas de forma prática e segura, utilizando diferentes métodos de ingresso disponibilizados pelo professor.

**Atores Envolvidos**
- **Aluno:** Aluno que deseja ingressar na turma.
- **Professor**: Responsável por gerar os métodos de inscrição.

**Fluxo Principal**
1. O aluno acessa a plataforma e realiza o login com suas credenciais.
2. O sistema redireciona o aluno para a página inicial do painel.
3. O aluno seleciona a opção "Ingressar em uma turma".
4. O sistema solicita que o aluno insira o código único da turma fornecido pelo professor.
5. O aluno digita o código e confirma.
6. O sistema valida o código:
        - Verifica se o código corresponde a uma turma ativa.
        - Confirma se o aluno ainda não está inscrito na turma.
7. Caso o código seja válido, o sistema registra o aluno na turma e exibe a mensagem:
"Inscrição realizada com sucesso!"
8. O aluno é redirecionado para a página da turma.

**Fluxos Alternativos**
1. Inscrição por link compartilhado:
**O professor fornece ao aluno um link direto para inscrição na turma.**
**O aluno acessa o link, e o sistema solicita confirmação da inscrição.**
**O sistema valida os dados e registra o aluno na turma.**
**Mensagem exibida: "Você foi inscrito na turma com sucesso!".**