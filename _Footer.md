
## Avaliação e feedback de atividades

**Descrição:** O caso de uso descreve como se dá o processo de avaliação pelos professores as atividades dos alunos, possibilitando correção e comentários nas atividades.

**Objetivo:** Possibilitar a comunicação mais estreita entre aluno e professor em relação a erros, acertos e correções para as atividades enviadas pelos alunos.

## Atores envolvidos
- **Aluno:** O aluno enviará a atividades para o professor.
- **Professor**: Fornece a correção e comentários a respeito das atividades recebidas.

## Fluxo Principal
1. O usuário, acessando a aba de atividades pendentes, envia para o professor os arquivos da atividade respondida ou um comentário com a resposta, e marca a atividade como concluída.
2. O professor acessa a turma, clica na aba da atividades, selecionando a atividade desejada ele verá as respostas dos alunos, podendo clicar para conferir anexos, comentários ou respostas do formulário de cada aluno.
3. O professor atribui uma nota de 0 a 10 para a atividade do aluno.
4. Se for necessário um comentário adicional sobre a atividade ele utilizará o campo de comentários particulares para enviar esse retorno para o aluno.
5. O aluno receberá uma notificação por e-mail com a sua nota e os comentários do professor acerca da sua atividade
	- O aluno também poderá ver a nota e os comentários acessando a seção da atividade na plataforma.

## Fluxos Alternativos
**O aluno apenas marca a atividade como concluída, sem anexar arquivo ou escrever comentários, marcando apenas a atividade como concluída:**
1. O sistema exibirá uma mensagem perguntando se ele realmente deseja marcar essa atividade como concluída.
**Ocorre um erro no envio do anexo com a resposta da atividade.**
1. O sistema exibirá uma mensagem avisando sobre o erro e cancelará o envio da atividade.
**A atividade passou do prazo de envio e o aluno tenta enviar a resposta.**
1. A atividade será enviada mas com um selo que "Enviada com atraso".
**O professor não escreve nenhum comentário na resposta do aluno e aperta, após colocar a nota da atividade, em enviar:**
1. Uma mensagem aparecerá perguntando se ele tem certeza que a atividade não necessita de um comentário.

## Pré-requisitos
- O aluno deve estar autenticado no sistema.
- O professor deve estar autenticado no sistema.
- O sistema deve estar operacional no momento.

## Resultado esperado
- O aluno terá controle acerca do seu progresso na disciplina pelos comentários e notas fornecidos pelo professor.


## Requisitos e restrições
- Envio de atividades permitindo anexos múltiplos com tamanho máximo de cada anexo de 25 MB.
- Notificação no momento em que notas e comentários forem enviadas.
- O sistema deve informar ao aluno sobre o estado do envio da atividade.
- O sistema deve fazer a gestão de prazo, identificando envios feitos após o prazo final.
- Deve-se garantir que apenas professores autenticados e responsáveis pela disciplina possam corrigir atividades.
- Para os sistema cabe a função de validar os arquivos enviados, pois deve-se aceitar apenas formatos de arquivo suportados (por exemplo, PDF, DOCX, ou imagens).