Uma **exceção** avisa que algo deu errado e interrompe o caminho normal. Quem sabe resolver usa `try` e `catch`.

## Exemplo

Salve como `Principal.java`.

```java
public class Principal {
    public static void main(String[] args) {
        try {
            sacar(100, 30);
            sacar(100, 500);
        } catch (SaldoInsuficienteException e) {
            System.out.println("Erro: " + e.getMessage());
        } finally {
            System.out.println("Fim da operação");
        }
    }

    static void sacar(double saldo, double valor) throws SaldoInsuficienteException {
        if (valor > saldo) {
            throw new SaldoInsuficienteException("faltam " + (valor - saldo));
        }
        System.out.println("Saque de " + valor);
    }
}

class SaldoInsuficienteException extends Exception {
    SaldoInsuficienteException(String mensagem) {
        super(mensagem);
    }
}
```

Saída:

```text
Saque de 30.0
Erro: faltam 400.0
Fim da operação
```

`throw` lança, `throws` avisa quem chama, `finally` executa sempre. Quem herda de `Exception` é verificada: o compilador obriga a tratar.

## Erro comum

`catch (Exception e) {}` vazio: o erro some e você não descobre a causa.

## Tente você

Lance `IllegalArgumentException` quando o valor do saque for zero ou negativo.

## No repositório

[excecoes](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/AtividadesPOO/src/excecoes).
