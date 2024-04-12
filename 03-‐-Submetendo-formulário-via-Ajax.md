# Entidades para o cadastro de Promoções

Para realizar o cadastro de um produto a partir do formulário foi incluso duas classes de entidades, a `Promocao.java` e a `Categoria.java`.

A classe `Categoria.java` vai apenas conter algumas categorias para definir o tipo de produto que está sendo cadastrado e terá um relacionamento do tipo **1:N** com `Promocao.java`.
```sql
-- SQL para inserção de dados na tabela categorias
INSERT INTO categoria VALUES (1,'Informatica'),
                             (2,'Cursos'),
                             (3,'Eletrodomésticos'),
                             (4,'Eletronicos'),
                             (5,'Livros'),
                             (6,'Móveis'),
                             (7,'Cama, Mesa e Banho');
```

No código a seguir é possível ver um exemplo da classe Categoria e seu mapeamento objeto relacional baseada na anotações da JPA:
```java
@Entity
@Table(name = "categorias")
public class Categoria implements Serializable {
 
	@Id @GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	
	@Column(name = "titulo", nullable = false, unique = true)
	private String titulo;
	
	@OneToMany(mappedBy = "categoria")
	private List<Promocao> promocoes;
	
	// getters/setters omitidos nesta listagem
 }
```

Na anotação `@Table` foi informado parâmetro `name` **com o nome da tabela** no banco de dados, que é `categorias`.

Esta tabela terá as colunas `id` e `titulo` apenas. O atributo `promocoes` é o mapeamento entre o relacionamento 1:N com a classe `Promocao.java` e ele não faz parte da tabela categorias.

Já a classe de entidade `Promocao.java` tem um pouco mais de atributos, como podemos ver a seguir:
```java
@Entity
@Table(name = "promocoes")
public class Promocao implements Serializable {
 
	@Id @GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;    	
	
	@Column(name = "titulo", nullable = false)
	private String titulo;
	
	@Column(name = "link_promocao", nullable = false)
	private String linkPromocao;    	
	
	@Column(name = "site_promocao", nullable = false)
	private String site;
	
	@Column(name = "descricao")
	private String descricao;    	
	
	@Column(name = "link_imagem", nullable = false)
	private String linkImagem;    	
	
	@NumberFormat(style = Style.CURRENCY, pattern = "#,##0.00")
	@Column(name = "preco_promocao", nullable = false)
	private BigDecimal preco;    	
	
	@Column(name = "total_likes")
	private int likes;    	
	
	@Column(name = "data_cadastro", nullable = false)
	private LocalDateTime dtCadastro;  
	    	
	@ManyToOne
	@JoinColumn(name = "categoria_fk")
	private Categoria categoria;
 
	// getters/setters omitidos nesta listagem
}
```

Cada um desses atributos está relacionado a uma coluna da tabela `promocoes`, indicada na anotação `@Table`. Como destaque temos o relacionamento com a classe `Categoria.java`, que forma então, o relacionamento 1:N. _Aqui é onde declaramos qual será a chave estrangeira desse relacionamento_. Fazemos isso com o uso da anotação `@JoinColumn` no mapeamento um para muitos.

As anotações `@Column` que possuem o parâmetro `nullable=false` indicam que as colunas referentes na tabela `promocoes` não podem aceitar valores nulos.

Por fim, a anotação `@NumberFormat` do Spring tem como responsabilidade converter o valor enviado pelo formulário como um texto em um objeto do tipo _BigDecimal_, respeitando o formado atribuído no parâmetro pattern.

## Repositórios

Para a camada de persistência vamos usar o Spring Data JPA que faz uso de uma série de interfaces que fornecem a implementação de alguns métodos, tanto para escrita como para leitura.

Entre esses métodos temos:
- **findAll()** para recuperar todos os dados de uma tabela;
- **findAll(Sort _sort_)** para recuperar todos os dados da tabela mas de forma ordenada por uma ou mais colunas;
- **findById(ID _id_)** para localizar um único registro a partir do seu identificador;
- **save(S _entity_)** para salvar ou alterar uma entidade;
- **deleteById(ID _id_)** para excluir uma entidade por seu identificador; entre outros.

Para fazer uso desses métodos basta estender nas interfaces do seu projeto a interface do Spring Data nomeada como JpaRepository. Para isso, vamos criar o pacote `dev.otthon.dynamicpricing.repository` e adicionar as **interfaces** `PromocaoRepository.java` e `CategoriaRepository.java`.
```java
public interface PromocaoRepository extends JpaRepository<Promocao, Long> {
}
```

```java
public interface CategoriaRepository extends JpaRepository<Categoria, Long> {
}
```

## PromocaoController

Para receber a requisição AJAX baseada no **submit** do formulário vamos ter um método no controller. Este método deve ter como argumento o objeto `Promocao`, conforme o código abaixo:
```java
@Controller
@RequestMapping("/promocao")
public class PromocaoController {  
	
    @Autowired
    private PromocaoRepository promocaoRepository;

    @Autowired
    private CategoriaRepository categoriaRepository;
	
    @PostMapping("/save")
    public ResponseEntity<?> salvarPromocao(Promocao promocao) {
	promocao.setDtCadastro(LocalDateTime.now());
	promocaoRepository.save(promocao);
	return ResponseEntity.ok().build();
    }
	
    @ModelAttribute("categorias")
    public List<Categoria> getCategorias() {    		
	return categoriaRepository.findAll(); 
    }
	
    @GetMapping("/add")
    public String abrirCadastro() {	
	return "promo-add";
    }
}
```

Neste código, a requisição para acesso ao método que recebe os dados do formulário é realizada a partir da URI `/promocao/save`, via verbo **HTTP POST**.

Ao receber a requisição o método `salvarPromocao()` terá o objeto **`promocao` com os dados do formulário**, entretanto, ainda é necessário **setar** a data em que o cadastro deste produto está sendo realizado. Para isso, usamos a classe `LocalDataTime` e seu método `now()` que recupera a data e hora atual do sistema.

Em seguida, basta passar o objeto `promocao` como parâmetro do método `save()` da camada de persistência. Por fim, realizamos como retorno uma confirmação baseada no código **HTTP 200/OK**, para que o lado cliente receba como resposta uma operação concluída com sucesso.

Na classe `PromocaoController` ainda temos outros dois métodos, o `abrirCadastro()`, para abrir a página do formulário a partir de uma URL contendo o caminho `/promocao/add`.

Outro método presente aqui é o `getCategorias()`. Esse método tem como responsabilidade popular o **combobox** de categorias presente no formulário. Para isso, realizamos uma consulta via repositório `CategoriaRepository` utilizando o método `findAll()` da JpaRepository. Ao recuperar a lista de categorias enviamos ela para a página por meio variável categorias, declarada na anotação `@ModelAttribute`.

## Submetendo o formulário via Ajax

Informamos ao jQuery que queremos ter acesso aos componentes do HTML pertencentes ao formulário com o `id=''form-add-promo"`.  Este processo pode ser visto a seguir:
```js
$("#form-add-promo").submit(function(evt) {
    	//bloquear o comportamento padrão do submit
    	evt.preventDefault();
});
```

Veja que utilizamos o método `submit()` do jQuery para esta ação. Este método imita o comportamento padrão do **submit de uma página HTML**. Por conta disso, declaramos o evento `preventDefaul()` que previne a execução desse comportamento padrão, evitando assim, que o navegador sofra uma atualização.

Em seguida, vamos declarar dentro da função de `submit()` captura dos dados do formulário e atribui estes dados em um objeto nomeado como `promo`:
```js
$("#form-add-promo").submit(function(evt) {
    //código anterior omitido nesta listagem
    
	var promo = {};
	promo.linkPromocao = $("#linkPromocao").val();
	promo.descricao = $("#descricao").val();
	promo.preco = $("#preco").val();
	promo.titulo = $("#titulo").val();
	promo.categoria = $("#categoria").val();
	promo.linkImagem = $("#linkImagem").attr("src");
	promo.site = $("#site").text();
});
```
Este objeto `promo` será o responsável por carregar os dados do formulário via requisição até o método `salvarPromocao()` da classe `PromocaoController`. Para realizar este envio usamos a função `$.ajax()` com o parâmetro `data` atribuído do objeto `promo`.
```js
$("#form-add-promo").submit(function(evt) {
    //código anterior omitido nesta listagem
    
    $.ajax({
	method: "POST",
	url: "/promocao/save",
	data: promo,
	success: function() {
		$("#alert")
			.addClass("alert alert-success")
			.text("OK! Promoção cadastrada com sucesso.");
	},
	error: function(xhr) {
		console.log("> error: ", xhr.responseText);
		$("#alert")
    		.addClass("alert alert-danger")
    		.text("Não foi possível salvar esta promoção.");
	}
});
```
Nesta operação indicamos também a URI de acesso ao servidor que será `/promocao/save` e o verbo Http que será `POST`. Se a resposta da requisição for de sucesso, o parâmetro `success` entra em ação incluindo na página **uma mensagem de sucesso para o usuário**. Caso contrário, a operação segue para o parâmetro `error`, o qual irá exibir na página **uma mensagem de falha** ou **erro**.

Na função do parâmetro `error` o argumento `xhr` é uma variável do jQuery que contém informações sobre o erro que pode ter ocorrido. Para recuperar essas informações podemos usar o método `responseText`.