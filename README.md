# Ferramenta-kotlin-Abstra-o-plataforma-dio

 Vamos criar uma solução em Kotlin que abstrai o domínio das "Formações Educacionais da DIO". Vou definir algumas classes que representam os principais conceitos do domínio e resolver os TODOs.

# Estrutura Básica

1. Formação: Classe base que representará uma formação educacional.
2. Curso: Classe que estende a Formação, representando um curso específico.
3. Modulo: Classe que pode ser associada a cursos e representa as diferentes partes ou módulos de aprendizado.
4. Usuario: Classe que representa os usuários que se inscrevem nas formações.

# Código Kotlin

```kotlin
// Classe base para Formações Educacionais
open class Formacao(val nome: String, val descricao: String) {

    private val modulos = mutableListOf<Modulo>()

    fun adicionarModulo(modulo: Modulo) {
        modulos.add(modulo)
    }

    fun listarModulos() {
        println("Módulos da Formação: $nome")
        modulos.forEach { println("- ${it.titulo}: ${it.descricao}") }
    }
}

// Classe que representa um Curso
class Curso(nome: String, descricao: String, val cargaHoraria: Int) : Formacao(nome, descricao) {

    fun mostrarDetalhes() {
        println("Curso: $nome")
        println("Descrição: $descricao")
        println("Carga Horária: $cargaHoraria horas")
        listarModulos()
    }
}

// Classe que representa um Módulo
class Modulo(val titulo: String, val descricao: String)

// Classe que representa um Usuário
class Usuario(val nome: String, var formacoes: MutableList<Formacao> = mutableListOf()) {

    fun inscrever(formacao: Formacao) {
        formacoes.add(formacao)
        println("$nome foi inscrito em ${formacao.nome}.")
    }

    fun listarFormacoes() {
        println("Formações de $nome:")
        formacoes.forEach { println("- ${it.nome}") }
    }
}

// Exemplo de uso
fun main() {
    val cursoKotlin = Curso("Kotlin para Iniciantes", "Aprenda os conceitos básicos de Kotlin.", 40)
    
    val modulo1 = Modulo("Introdução ao Kotlin", "Entenda a sintaxe básica da linguagem Kotlin.")
    val modulo2 = Modulo("Programação Orientada a Objetos", "Aprenda sobre classes, objetos e POO.")

    cursoKotlin.adicionarModulo(modulo1)
    cursoKotlin.adicionarModulo(modulo2)
    
    val usuario = Usuario("João")
    usuario.inscrever(cursoKotlin)
    
    usuario.listarFormacoes()
    cursoKotlin.mostrarDetalhes()
}
```

# Explicação do Código

- Formacao: Classe que contém métodos para adicionar e listar módulos. Essa é a classe base para todas as formações.
- Curso: Herda de `Formacao` e possui um método adicional para mostrar detalhes do curso, incluindo sua carga horária.
- Modulo: Simples classe que armazena o título e a descrição de um módulo.
- Usuario: Representa o usuário que pode se inscrever em formações. Inclui métodos para inscrever-se e listar formações.
