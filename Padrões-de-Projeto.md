# Padrões de Projeto

## Introdução
Este documento apresenta os padrões de projeto implementados no sistema. O sistema foi estruturado para explorar o máximo possível o uso de boas práticas de design, seguindo os requisitos estabelecidos.

## Casos de Uso e Padrões Aplicados

### Casos de Uso
1. **Adicionar Tarefa**  
   - Padrões aplicados: Singleton, DAO, Observer  
   - Objetivo: Gerenciar o cadastro e notificação de novas tarefas para os alunos.

2. **Inscrição de Aluno em Turma**  
   - Padrões aplicados: Factory Method, Strategy  
   - Objetivo: Permitir que alunos se inscrevam em turmas por diferentes métodos (código, link ou manualmente).

3. **Realização de Avaliação Online**  
   - Padrões aplicados: Command  
   - Objetivo: Gerenciar o fluxo de início e finalização de avaliações realizadas pelos alunos.

---

## Detalhamento dos Padrões Aplicados

### Caso de Uso: **Adicionar Tarefa**

#### **Singleton**
Foi utilizado o padrão Singleton na classe `TarefaDAO` para garantir que apenas uma instância do objeto de acesso ao banco de dados seja criada, otimizando os recursos do sistema.

```php
class TarefaDAO {
    private static $instancia;

    private function __construct() { /* Conexão com o banco */ }

    public static function getInstancia() {
        if (self::$instancia === null) {
            self::$instancia = new TarefaDAO();
        }
        return self::$instancia;
    }

    public function salvarTarefa($titulo, $descricao, $dataEntrega) {
        echo "Tarefa '$titulo' salva no banco.<br>";
    }
}

#### **DAO(Data Access Object)**
O DAO separa a lógica de acesso aos dados da lógica de negócios, centralizando o acesso às operações do banco de dados.

```php
$dao = TarefaDAO::getInstancia();
$dao->salvarTarefa("Prova de Matemática", "Capítulo 1 ao 5", "2025-01-15");

```

#### **observer**
O padrão Observer foi aplicado para notificar os alunos cadastrados sobre a criação de novas tarefas.

```php
class Notificacao {
    private $observadores = [];

    public function registrar($observador) {
        $this->observadores[] = $observador;
    }

    public function notificar($mensagem) {
        foreach ($this->observadores as $observador) {
            $observador->atualizar($mensagem);
        }
    }
}

class Aluno {
    private $nome;

    public function __construct($nome) {
        $this->nome = $nome;
    }

    public function atualizar($mensagem) {
        echo "Aluno $this->nome recebeu: $mensagem<br>";
    }
}

// Registro e notificação:
$notificacao = new Notificacao();
$notificacao->registrar(new Aluno("João"));
$notificacao->registrar(new Aluno("Maria"));
$notificacao->notificar("Nova tarefa disponível!");
```

### Caso de Uso: **Inscrição de Aluno em Turma**

#### **Factory Method**
O padrão Factory Method foi utilizado para criar objetos que implementam diferentes métodos de inscrição (por código, por link ou manual).

```php
class InscricaoFactory {
    public static function criarInscricao($tipo, $dados) {
        switch ($tipo) {
            case 'codigo':
                return new InscricaoPorCodigo($dados);
            case 'link':
                return new InscricaoPorLink($dados);
            case 'manual':
                return new InscricaoManual($dados);
            default:
                throw new Exception("Tipo de inscrição inválido.<br>");
        }
    }
}

```

#### **Strategy**
Cada método de inscrição foi encapsulado em uma estratégia separada para oferecer flexibilidade e modularidade.

```php
class InscricaoPorCodigo {
    private $codigo;

    public function __construct($codigo) {
        $this->codigo = $codigo;
    }

    public function executar() {
        echo "Inscrição realizada com o código: $this->codigo<br>";
    }
}

class InscricaoPorLink {
    private $link;

    public function __construct($link) {
        $this->link = $link;
    }

    public function executar() {
        echo "Inscrição realizada com o link: $this->link<br>";
    }
}

// Exemplo de uso:
$inscricao = InscricaoFactory::criarInscricao('codigo', '12345');
$inscricao->executar();

```

### Caso de Uso: **Realização de Avaliação Online**

#### **Command**
O padrão Command foi utilizado para encapsular as ações de início e finalização da avaliação.

```php
interface Comando {
    public function executar();
}

class IniciarAvaliacaoComando implements Comando {
    private $avaliacao;

    public function __construct($avaliacao) {
        $this->avaliacao = $avaliacao;
    }

    public function executar() {
        echo "Iniciando avaliação: $this->avaliacao<br>";
    }
}

class FinalizarAvaliacaoComando implements Comando {
    private $avaliacao;

    public function __construct($avaliacao) {
        $this->avaliacao = $avaliacao;
    }

    public function executar() {
        echo "Finalizando avaliação: $this->avaliacao<br>";
    }
}

// Exemplo de uso:
$iniciar = new IniciarAvaliacaoComando("Prova de Matemática");
$iniciar->executar();

$finalizar = new FinalizarAvaliacaoComando("Prova de Matemática");
$finalizar->executar();

```


