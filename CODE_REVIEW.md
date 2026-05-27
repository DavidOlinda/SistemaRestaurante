# Code Review — SistemaRestaurante

David Olinda Pomine

---

## Visão Geral

O projeto tá bem estruturado, com as três camadas (Controller, Service, Repository) separadas direitinho e as entidades fazendo sentido pro domínio de restaurante. Mas tem bastante coisa pra melhorar, principalmente em consistência e alguns bugs que podem causar problema. Listei 22 pontos abaixo.

---

## Comentários

---

### 1. IDs com `snake_case` em vez de `camelCase`

**Arquivos:** `Alimento.java`, `Comanda.java`, `Funcionario.java`, `ItemPedido.java`, `Prato.java`, `Pagamento.java`

Em Java, atributos de classe usam `camelCase`. Os campos de ID do projeto estão usando `snake_case` (`id_ingrediente`, `id_fun`, `id_prato`), o que vai contra a convenção da linguagem.

```java
// Atual
private Integer id_ingrediente;
public Integer getId_ingrediente() { ... }

// Sugerido
private Integer id;
public Integer getId() { ... }
```

Além de seguir o padrão, isso evita que o Lombok gere métodos com nome estranho tipo `getId_ingrediente()`.

---

### 2. `@Data` do Lombok, mas com getters/setters escritos à mão

**Arquivos:** `Alimento.java`, `Funcionario.java`, `ItemPedido.java`, `Prato.java`, `Pagamento.java`

O `@Data` já gera todos os getters e setters automaticamente. Mesmo assim, todas essas classes têm os métodos escritos manualmente, o que deixa o arquivo enorme sem necessidade.

```java
// Atual — @Data + métodos manuais
@Data
public class Alimento {
    private String nome;

    public String getNome() { return this.nome; }
    public void setNome(String nome) { this.nome = nome; }
    
}

// Sugerido — só o @Data resolve
@Data
public class Alimento {
    private String nome;
}
```

Cada classe ficaria com menos da metade das linhas atuais.

---

### 3. Data armazenada como `String`

**Arquivos:** `Comanda.java`, `Despesa.java`

O campo `data` nos dois arquivos é uma `String`. Isso significa que nenhum formato é validado — alguém pode passar `"ontem"` ou `"32/13/2024"` e o sistema aceita.

```java
// Atual
private String data;

// Sugerido
private LocalDate data;
```

Com `LocalDate`, o próprio Java/Jackson já valida o formato e ainda dá pra comparar e ordenar por data.

---

### 4. Campo `valor` em `Despesa.java` com tipo errado e anotação errada

**Arquivo:** `Despesa.java`

O campo `valor` está declarado como `Long` (inteiro), enquanto em `Pagamento.java` o mesmo tipo de campo é `Double`. Com `Long` não dá pra guardar centavos. Pior: tá anotado com `@NotBlank`, que é pra `String`, não pra número — isso não funciona.

```java
// Atual
@NotBlank(groups = CreateDespesa.class)
private Long valor;

// Sugerido
@NotNull(groups = CreateDespesa.class)
private BigDecimal valor;
```

`BigDecimal` é o tipo certo pra dinheiro em Java, porque evita problemas de arredondamento.

---

### 5. Sem tratamento centralizado de erros

**Todos os controllers**

Se qualquer service lançar uma exceção (ex.: recurso não encontrado), a API devolve erro 500 genérico sem nenhuma mensagem útil. Não existe nenhuma classe responsável por isso.

```java
// Sugerido: criar um GlobalExceptionHandler.java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<Map<String, String>> handleNotFound(EntityNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(Map.of("erro", ex.getMessage()));
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<Map<String, String>> handleBadRequest(IllegalArgumentException ex) {
        return ResponseEntity.badRequest()
                .body(Map.of("erro", ex.getMessage()));
    }
}
```

Com isso, a API devolve 404 quando algo não é encontrado e 400 quando a requisição tá errada, em vez de 500 pra tudo.

---

### 6. `AlimentoService.findById` retorna `null` quando não acha o alimento

**Arquivo:** `AlimentoService.java`

```java
// Atual
public Alimento findById(Integer id_ingrediente) {
    return alimentoRepository.findById(id_ingrediente).orElse(null);
}
```

Todos os outros services lançam exceção quando não encontram o recurso, mas esse aqui retorna `null`. Quem chamar esse método precisa lembrar de checar null, e se esquecer, vai ter um `NullPointerException` em runtime.

```java
// Sugerido — igual ao padrão do restante do projeto
public Alimento findById(Integer id) {
    return alimentoRepository.findById(id)
            .orElseThrow(() -> new EntityNotFoundException("Alimento não encontrado com ID: " + id));
}
```

---

### 7. `AlimentoController.findByNome` pode explodir se o alimento não existir

**Arquivo:** `AlimentoController.java`

```java
// Atual
Optional<Alimento> alimento = alimentoService.findByNome(nome);
return ResponseEntity.ok(alimento.get()); // se não existir, joga exceção
```

Se o alimento não existir, `.get()` num `Optional` vazio lança `NoSuchElementException`. O correto é tratar esse caso.

```java
// Sugerido
return alimentoService.findByNome(nome)
        .map(ResponseEntity::ok)
        .orElse(ResponseEntity.notFound().build());
```

---

### 8. `PratoService` tem código que deveria estar no Controller

**Arquivo:** `PratoService.java`

```java
// Atual — dentro do Service
@GetMapping
public ResponseEntity<List<Prato>> getAllPratos() {
    List<Prato> pratos = pratoRepository.findAll();
    return ResponseEntity.ok(pratos);
}
```

`@GetMapping` e `ResponseEntity` são coisas de Controller, não de Service. O Service não deveria saber nada sobre HTTP. Além disso, esse método provavelmente não funciona do jeito que tá, porque o Spring não registra mapeamentos de rota em classes `@Service`.

```java
// Sugerido: no Service, só isso:
public List<Prato> getAll() {
    return pratoRepository.findAll();
}

// E no PratoController:
@GetMapping("/todos")
public ResponseEntity<List<Prato>> getAll() {
    return ResponseEntity.ok(pratoService.getAll());
}
```

---

### 9. `@RequestBody` dentro do `ComandaService`

**Arquivo:** `ComandaService.java`

```java
// Atual
public Comanda createComanda(@RequestBody Comanda comanda) { ... }
```

`@RequestBody` não faz nada num método de Service — essa anotação só funciona em Controllers. A presença dela aqui não causa erro, mas mostra uma confusão entre as camadas.

```java
// Sugerido
public Comanda createComanda(Comanda comanda) { ... }
```

---

### 10. Sugestão: padrão Strategy pra métodos de pagamento

**Arquivo:** `Pagamento.java` / `PagamentoService.java`

O campo `metodoPagamento` é uma `String` livre. Se no futuro cada método precisar de uma lógica diferente (ex.: Pix tem desconto, cartão tem taxa), vai virar um `if/else` gigante no service. O padrão Strategy resolve isso de forma limpa.

```java
// Sugerido
public interface MetodoPagamentoStrategy {
    void processar(Pagamento pagamento);
}

@Component("pix")
public class PixStrategy implements MetodoPagamentoStrategy {
    public void processar(Pagamento pagamento) { /* lógica Pix */ }
}

@Component("cartao")
public class CartaoStrategy implements MetodoPagamentoStrategy {
    public void processar(Pagamento pagamento) { /* lógica cartão */ }
}
```

Pra adicionar um novo método de pagamento, só cria uma nova classe — sem mexer no código existente.

---

### 11. Sugestão: Factory pra criação de `ItemPedido`

**Arquivo:** `ItemPedidoService.java`

O método `create` do `ItemPedidoService` faz muita coisa: busca o prato, busca a comanda, calcula o preço, verifica estoque, cria o objeto. Daria pra extrair a parte de montagem do objeto pra uma factory separada.

```java
// Sugerido
public class ItemPedidoFactory {
    public static ItemPedido criar(Prato prato, Comanda comanda, Integer quantidade) {
        ItemPedido item = new ItemPedido();
        item.setPrato(prato);
        item.setComanda(comanda);
        item.setQuantidade(quantidade);
        item.setPreco(quantidade * prato.getPreco());
        item.setStatus("Pendente");
        return item;
    }
}
```

O service fica responsável só pela regra de negócio (verificar estoque, buscar entidades), e a factory cuida de montar o objeto.

---

### 12. `FuncionarioService.update` deixa o cliente mudar o ID do registro

**Arquivo:** `FuncionarioService.java`

```java
// Atual
existingFuncionario.setId_fun(funcionario.getId_fun()); // perigoso
existingFuncionario.setSalario(funcionario.getSalario());
```

Se o cliente mandar um ID diferente no body do PUT, o service aplica sem reclamar. Isso pode causar comportamento imprevisível no banco.

```java
// Sugerido — ID nunca deve ser alterado num update
existingFuncionario.setCargo(funcionario.getCargo());
existingFuncionario.setSalario(funcionario.getSalario());
```

---

### 13. `Funcionario.quantidade` é `double` mas deveria ser `int`

**Arquivo:** `Funcionario.java`

```java
// Atual
private double quantidade;

public Integer getQuantidade() {
    return (int) this.quantidade; // converte silenciosamente
}
```

Quantidade de funcionários é um número inteiro. Guardar como `double` só abre espaço pra erro — alguém manda `2.7` funcionários e o sistema salva como `2` sem avisar nada.

```java
// Sugerido
private Integer quantidade;
```

---

### 14. CORS aberto pra qualquer origem

**Arquivo:** `WebConfig.java`

```java
// Atual
.allowedOrigins("*")
.allowedHeaders("*")
```

Com isso, qualquer site na internet pode fazer requisições pra essa API. Tudo bem pra desenvolvimento local, mas não pode ir assim pra produção.

```java
// Sugerido
.allowedOrigins("https://meu-frontend.com.br")
.allowedHeaders("Authorization", "Content-Type")
```

---

### 15. Preço do `ItemPedido` é calculado e salvo, mas nunca retornado

**Arquivo:** `ItemPedido.java`

```java
@JsonIgnore
private double preco;
```

O service calcula o preço e salva no banco, mas o `@JsonIgnore` faz com que esse campo nunca apareça na resposta da API. O cliente pede um item e não consegue saber quanto custa. Além disso, tem um método `calcularPreco()` na entidade que faz a mesma conta que o service já faz — código duplicado.

```java
// Sugerido — remover o @JsonIgnore
private double preco;

// E remover o calcularPreco() da entidade
```

---

### 16. As entidades estão sendo usadas diretamente como entrada e saída da API

**Todos os Controllers**

Os objetos `@Entity` (que representam as tabelas do banco) estão sendo recebidos no `@RequestBody` e retornados nas respostas. O problema disso:

- O cliente pode mandar um `id` no body e sobrescrever o que não devia.
- Qualquer campo novo adicionado na entidade já aparece automaticamente na API, mesmo que não devesse.

O ideal é criar classes separadas só pra representar o que entra e o que sai da API (DTOs).

```java
// Sugerido
public record AlimentoCreateDTO(
    @NotBlank String nome,
    @NotBlank String categoria,
    @NotBlank String medida,
    @Positive double quantidade
) {}
```

---

### 17. Delete de ingredientes faz uma query por item

**Arquivo:** `AlimentoService.java`

```java
// Atual
for (PratoIngrediente ingrediente : ingredientes) {
    pratoIngredienteRepository.delete(ingrediente); // 1 DELETE por ingrediente
}
```

Se um alimento for ingrediente de 50 pratos, isso vai executar 50 queries de DELETE separadas.

```java
// Sugerido — um DELETE só
pratoIngredienteRepository.deleteAllByAlimento(alimento);
```

---

### 18. Campos `status` e `metodoPagamento` como String livre

**Arquivos:** `Prato.java`, `Comanda.java`, `ItemPedido.java`, `Pagamento.java`

Esses campos aceitam qualquer texto. Nada impede alguém de mandar `"ativo"`, `"Ativo"`, `"ATIVO"` ou `"qualquercoisa"` — tudo vai ser salvo sem reclamação.

```java
// Sugerido — usar Enum
public enum StatusPrato {
    DISPONIVEL, INDISPONIVEL, EM_PREPARO
}

@Enumerated(EnumType.STRING)
private StatusPrato status;
```

Com Enum, se o valor inválido chegar, o Jackson já rejeita antes de chegar no service.

---

### 19. `ComandaController.update` retorna 201 quando devia retornar 200 ou 204

**Arquivo:** `ComandaController.java`

```java
// Atual — PUT retornando 201 Created
return ResponseEntity.created(uri).build();
```

201 é pra quando algo novo é criado. Um PUT de atualização devia retornar 200 (com o objeto atualizado) ou 204 (sem corpo).

```java
// Sugerido
return ResponseEntity.noContent().build(); // 204
```

---

### 20. O pacote ainda tem o nome do template (`todosimple`)

**Arquivo:** `TodosimpleApplication.java` e estrutura de pacotes

O projeto foi criado a partir de um template chamado "todosimple" e nunca foi renomeado. O pacote base é `com.sistemarestaurante.todosimple` e a classe principal é `TodosimpleApplication`.

```
// Atual
com.sistemarestaurante.todosimple
class TodosimpleApplication

// Sugerido
com.sistemarestaurante
class SistemaRestauranteApplication
```

---

### 21. Nenhum teste escrito

**Arquivo:** `TodosimpleApplicationTests.java`

O único arquivo de teste do projeto está vazio. Nenhuma lógica de negócio é testada, o que significa que qualquer mudança no código pode quebrar algo sem que o projeto avise.

```java
// Exemplo de como começar
@ExtendWith(MockitoExtension.class)
class AlimentoServiceTest {

    @Mock
    private AlimentoRepository alimentoRepository;

    @InjectMocks
    private AlimentoService alimentoService;

    @Test
    void deveLancarExcecaoAoCriarAlimentoDuplicado() {
        when(alimentoRepository.existsByNome("Arroz")).thenReturn(true);
        assertThrows(IllegalArgumentException.class,
                () -> alimentoService.create(new Alimento()));
    }
}
```

---

### 22. `PagamentoService` usa um import diferente de `@Transactional`

**Arquivo:** `PagamentoService.java`

```java
// Atual
import javax.transaction.Transactional;
```

Todos os outros services importam `org.springframework.transaction.annotation.Transactional`. A versão do `javax` é mais limitada e misturar os dois pode causar comportamento inconsistente.

```java
// Sugerido — igual ao restante do projeto
import org.springframework.transaction.annotation.Transactional;
```

