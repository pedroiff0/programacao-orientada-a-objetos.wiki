Objetos trabalham juntos. Na **agregação**, a parte existe sozinha (o professor continua existindo sem o curso). Na **composição**, a parte nasce e morre com o todo (o módulo só existe dentro do curso).

## Exemplo

Salve como `Principal.java`.

```java
import java.util.ArrayList;
import java.util.List;

public class Principal {
    public static void main(String[] args) {
        Professor professora = new Professor("Marta");
        Curso curso = new Curso("POO", professora);
        curso.adicionarModulo("Classes");
        curso.adicionarModulo("Herança");
        curso.mostrar();
    }
}

class Professor {
    final String nome;

    Professor(String nome) {
        this.nome = nome;
    }
}

class Modulo {
    final String titulo;

    Modulo(String titulo) {
        this.titulo = titulo;
    }
}

class Curso {
    private final String nome;
    private final Professor professor;
    private final List<Modulo> modulos = new ArrayList<>();

    Curso(String nome, Professor professor) {
        this.nome = nome;
        this.professor = professor;
    }

    void adicionarModulo(String titulo) {
        modulos.add(new Modulo(titulo));
    }

    void mostrar() {
        System.out.println(nome + " com " + professor.nome);
        for (Modulo modulo : modulos) {
            System.out.println("- " + modulo.titulo);
        }
    }
}
```

Saída:

```text
POO com Marta
- Classes
- Herança
```

O `Professor` chega pronto pelo construtor (agregação). O `Modulo` é criado dentro do `Curso` (composição).

## Erro comum

Achar que a diferença está na sintaxe. Está em **quem cria** e **quem controla a vida** do objeto.

## Tente você

Adicione livros ao curso. É agregação ou composição? Por quê?

## No repositório

[cursos](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/AtividadesPOO/src/cursos).
