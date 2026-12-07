Uma **classe** é o molde: diz que dados algo tem (atributos) e o que sabe fazer (métodos). Um **objeto** é uma coisa criada a partir desse molde. Pense na planta de uma casa e nas casas construídas com ela.

## Exemplo

Salve como `Principal.java`.

```java
public class Principal {
    public static void main(String[] args) {
        Lampada sala = new Lampada();
        Lampada quarto = new Lampada();

        sala.acender();
        System.out.println("Sala acesa? " + sala.acesa);
        System.out.println("Quarto aceso? " + quarto.acesa);
    }
}

class Lampada {
    boolean acesa;

    void acender() {
        acesa = true;
    }
}
```

Saída:

```text
Sala acesa? true
Quarto aceso? false
```

`new Lampada()` cria um objeto. `sala` e `quarto` vêm do mesmo molde, mas cada um guarda o próprio estado.

## Erro comum

Usar o objeto sem criar: `Lampada sala = null; sala.acender();` gera `NullPointerException`.

## Tente você

Acrescente o método `apagar()` e um atributo `cor`.

## No repositório

[introducao](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/Aulas/src/introducao): `Lampada`, `Carro` e `Pessoa`.
