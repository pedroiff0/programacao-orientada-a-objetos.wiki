**Generics** permitem escrever uma classe uma vez e usá-la com vários tipos, sem perder a conferência do compilador. O `<T>` é o espaço do tipo.

## Exemplo

Salve como `Principal.java`.

```java
public class Principal {
    public static void main(String[] args) {
        Caixa<String> texto = new Caixa<>("oi");
        Caixa<Integer> numero = new Caixa<>(42);
        System.out.println(texto.abrir().toUpperCase());
        System.out.println(numero.abrir() + 1);
    }
}

class Caixa<T> {
    private final T conteudo;

    Caixa(T conteudo) {
        this.conteudo = conteudo;
    }

    T abrir() {
        return conteudo;
    }
}
```

Saída:

```text
OI
43
```

`Caixa<String>` só devolve `String`. Não é preciso converter o tipo na saída.

## Erro comum

Usar tipo primitivo: `Caixa<int>` não compila; use `Caixa<Integer>`.

## Tente você

Crie um `Par<A, B>` que guarde dois valores de tipos diferentes.

## No repositório

[lista](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/AtividadesPOO/src/lista): uma lista sequencial genérica.
