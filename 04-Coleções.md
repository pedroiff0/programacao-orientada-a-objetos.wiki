Uma **coleção** guarda vários objetos. `List` mantém a ordem e aceita repetidos; `Map` guarda pares chave e valor, bom para procurar por um código.

## Exemplo

Salve como `Principal.java`.

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class Principal {
    public static void main(String[] args) {
        List<String> nomes = new ArrayList<>();
        nomes.add("Ana");
        nomes.add("Bia");
        for (String nome : nomes) {
            System.out.println(nome);
        }

        Map<String, String> links = new LinkedHashMap<>();
        links.put("a1", "https://iff.edu.br");
        System.out.println("a1 -> " + links.get("a1"));
        System.out.println("zz -> " + links.get("zz"));
    }
}
```

Saída:

```text
Ana
Bia
a1 -> https://iff.edu.br
zz -> null
```

Declare pelo tipo geral (`List`, `Map`) e escolha a implementação no `new`. Buscar uma chave que não existe devolve `null`.

## Erro comum

Remover itens de uma lista dentro de um `for-each`: gera `ConcurrentModificationException`. Use `removeIf`.

## Tente você

Conte quantas vezes cada palavra aparece em uma lista usando `Map<String, Integer>`.

## No repositório

[encurtador](https://github.com/pedroiff0/programacao-orientada-a-objetos/tree/main/AtividadesPOO/src/encurtador).
