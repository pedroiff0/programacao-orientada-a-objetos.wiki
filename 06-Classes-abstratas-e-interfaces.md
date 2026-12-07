Uma **classe abstrata** é um molde incompleto: não se cria objeto dela. Uma **interface** é um contrato de capacidade: voar, nadar, notificar. Uma classe herda de uma só, mas pode assinar várias interfaces.

## Exemplo

Salve como `Principal.java`.

```java
public class Principal {
    public static void main(String[] args) {
        Pato pato = new Pato("Donald");
        pato.apresentar();
        pato.voar();
        pato.nadar();
    }
}

abstract class Animal {
    final String nome;

    Animal(String nome) {
        this.nome = nome;
    }

    abstract String especie();

    void apresentar() {
        System.out.println(nome + " é um " + especie());
    }
}

interface Voador {
    void voar();
}

interface Nadador {
    void nadar();
}

class Pato extends Animal implements Voador, Nadador {
    Pato(String nome) {
        super(nome);
    }

    @Override
    String especie() {
        return "pato";
    }

    @Override
    public void voar() {
        System.out.println(nome + " voa");
    }

    @Override
    public void nadar() {
        System.out.println(nome + " nada");
    }
}
```

Saída:

```text
Donald é um pato
Donald voa
Donald nada
```

`Animal` reúne o que é comum e obriga as filhas a dizer a espécie. Nem todo animal voa, por isso voar é interface.

## Erro comum

Tentar `new Animal("x")`, ou colocar um morcego numa lista de `Nadador`: os dois erros são pegos na compilação.

## Tente você

Crie um `Pinguim` que nada mas não voa.

## No repositório

[animais](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/AtividadesPOO/src/animais), [figura](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/AtividadesPOO/src/figura) e [interfaces](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/Aulas/src/interfaces).
