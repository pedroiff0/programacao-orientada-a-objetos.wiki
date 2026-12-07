O **construtor** prepara o objeto no momento em que ele nasce. **Encapsular** é deixar os atributos `private` e só permitir mudanças por métodos que conferem as regras.

## Exemplo

Salve como `Principal.java`.

```java
public class Principal {
    public static void main(String[] args) {
        Conta conta = new Conta("Ana");
        conta.depositar(100);
        conta.depositar(-50);
        System.out.println(conta.getTitular() + ": " + conta.getSaldo());
    }
}

class Conta {
    private final String titular;
    private double saldo;

    Conta(String titular) {
        this.titular = titular;
    }

    void depositar(double valor) {
        if (valor > 0) {
            saldo += valor;
        }
    }

    String getTitular() {
        return titular;
    }

    double getSaldo() {
        return saldo;
    }
}
```

Saída:

```text
Ana: 100.0
```

O depósito negativo foi ignorado: como `saldo` é privado, ninguém de fora consegue pular a regra. `this.titular` é o atributo; `titular` sozinho, o parâmetro.

## Erro comum

Escrever `titular = titular;` no construtor: o parâmetro recebe ele mesmo e o atributo fica vazio.

## Tente você

Crie `sacar(double valor)` sem deixar o saldo ficar negativo.

## No repositório

[aula09](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/Aulas/src/aula09) e [cursos](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/AtividadesPOO/src/cursos).
