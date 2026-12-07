Com **herança**, uma classe aproveita outra: um cachorro **é um** animal. Com **polimorfismo**, o mesmo pedido tem respostas diferentes conforme o objeto.

## Exemplo

Salve como `Principal.java`.

```java
import java.util.List;

public class Principal {
    public static void main(String[] args) {
        List<Animal> animais = List.of(new Cachorro("Rex"), new Gato("Mimi"));
        for (Animal animal : animais) {
            System.out.println(animal.nome + ": " + animal.som());
        }
    }
}

class Animal {
    final String nome;

    Animal(String nome) {
        this.nome = nome;
    }

    String som() {
        return "...";
    }
}

class Cachorro extends Animal {
    Cachorro(String nome) {
        super(nome);
    }

    @Override
    String som() {
        return "Au au";
    }
}

class Gato extends Animal {
    Gato(String nome) {
        super(nome);
    }

    @Override
    String som() {
        return "Miau";
    }
}
```

Saída:

```text
Rex: Au au
Mimi: Miau
```

`super(nome)` chama o construtor da classe mãe. `@Override` avisa o compilador de que o método substitui o herdado, e ele reclama se o nome estiver errado.

## Erro comum

Herdar só para reaproveitar código. Se a frase "X é um Y" soa estranha, use um atributo em vez de herança.

## Tente você

Crie `Papagaio` e coloque-o na lista sem mudar o `for`.

## No repositório

[heranca](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/Aulas/src/heranca) e [xadrez](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/AtividadesPOO/src/xadrez).
