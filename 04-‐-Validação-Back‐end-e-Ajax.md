# Regras de Validação
Usamos a especificação _**Bean Validation**_ para criar as regras de validação back-end do formulário de cadastro de promoções. Este recurso **usa anotações sobre os atributos da classe** e cada anotação tem um objetivo especifico dentro da validação, vejamos algumas dessas regras:

- **@NotNull** - usada para campos que não são do tipo texto, como valor monetário, datas, enums e objetos complexos;
- **@NotEmpty** - o campo **não** pode ser **nulo nem** estar **vazio**, os tipos avaliados são _String_, _Collection_, _Map_ e _Array_.
- **@NotBlank** - o campo deve conter pelo menos um caractere para passar na validação. Um espaço em branco não é tido como um caractere;
- **@Size** - avalia o tamanho máximo e mínimo de um campo texto.;
- **@Positive** - o campo deve ter um valor positivo para tipo _Integer_, _Float_, _BigDecimal_, _Long_, _Double_, etc.

Validamos a classe `Promocao.java` conforme o código abaixo. É importante destacar que alguns atributos dessa classe não necessitam validação como descricao, likes, site, linkImagem e dtCadastro.
```java
public class Promocao implements Serializable {
 
	@Id @GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	
	@NotBlank(message = "Um título é requerido")
	@Column(name = "titulo", nullable = false)
	private String titulo;
	
	@NotBlank(message = "O link da promoção é requerido")
	@Column(name = "link_promocao", nullable = false)
	private String linkPromocao;
	
	@Column(name = "site_promocao", nullable = false)
	private String site;
	
	@Column(name = "descricao")
	private String descricao;
	
	@Column(name = "link_imagem", nullable = false)
	private String linkImagem;
	
	@NotNull(message = "O preço é requerido")
	@NumberFormat(style = Style.CURRENCY, pattern = "#,##0.00")
	@Column(name = "preco_promocao", nullable = false)
	private BigDecimal preco;
	
	@Column(name = "total_likes")
	private int likes;
	
	@Column(name = "data_cadastro", nullable = false)
	private LocalDateTime dtCadastro;
	
	@NotNull(message = "Uma categoria é requerida")
	@ManyToOne
	@JoinColumn(name = "categoria_fk")
	private Categoria categoria;
 
	//getters/setters omitidos nessa listagem
}
```
# Validação e o Controller

Com as anotações de validação já atribuídas a classe `Promocao.java` é necessário informar ao _controller_ que ele deve usar essas regras ao receber a requisição no _submit_ do formulário.

Esse processo é bem simples e dividido em duas partes. A primeira é incluir a anotação **`@Valid`** junto ao argumento `Promocao` do método `salvarPromocao()`.

A segunda parte é retornar a informação ao usuário de que alguns campos **não** passaram na validação. Esse processo é realizado com o objeto `BindingResult`, que deve ser adicionado como argumento do método `salvarPromocao()`. Veja a classe `PromocaoController.java`:
```java
@PostMapping("/save")
public ResponseEntity<?> salvarPromocao(@Valid Promocao promocao, BindingResult result) {
	
	if (result.hasErrors()) {
		
		Map<String, String> errors = new HashMap<>();
		for (FieldError error : result.getFieldErrors()) {
			errors.put(error.getField(), 
		    		   error.getDefaultMessage());
		}
		
		return ResponseEntity.unprocessableEntity().body(errors);
	}
	
	log.info("Promocao {}", promocao.toString());
	promocao.setDtCadastro(LocalDateTime.now());
	promocaoRepository.save(promocao);
	return ResponseEntity.ok().build();
}
```

Basicamente a `@Valid` é quem vai realizar a validação do campos, se qualquer campo não passar nessa validação a informação referente será capturada pelo objeto `BindingResult`. Desta forma, no corpo do método, podemos alterar o fluxo de execução para que o retorno enviado como resposta não seja de sucesso e sim de erro.

Para isso, usamos o método `hasErrors()`, de `BidingResult`, para verificar se existe algum campo que não passou na validação. Em caso positivo, vamos criar um objeto `Map`, **onde iremos inserir uma chave com o nome do campo e um valor com a mensagem de validação desse campo**. Para recuperar essas informações da variável `result` trabalhamos com o método `getFieldErrors()`, o qual vai retornar uma lista com todos os campos que **não** passaram na validação.

Basta então, inserir os valores recuperados na variável do tipo `Map` e envia-la como resposta ao cliente. Porém, essas resposta deve ser enviada com algum HTTP Status de erro, como o `BadRequest (400)` ou `UnprocessableEntity (422)`.

# Exibindo as mensagens de validação com JQuery

Com o lado back-end pronto para lidar com a validação do formulário é o momento de preparar o lado cliente para exibir as mensagens de validação ao usuário.

No processo que vamos trabalhar teremos duas etapas. A primeira será colocar uma borda avermelhada no componente de _**input**_ ou _**select**_ que não passou na validação. Esse é um recurso fornecido pela classe de CSS `is-invalid` do Bootstrap 4.

A segunda parte será exibir a mensagem de validação abaixo do campo apropriado. Estes dois passos citados serão realizados junto ao parâmetro `statusCode` do jQuery, que estará esperando pelo `Http Status 422`.
```js
statusCode: {
	422: function(xhr) {
		var errors = $.parseJSON(xhr.responseText);
		$.each(errors, function(key, val) {
			$("#" + key).addClass("is-invalid");
			$("#error-" + key)
				.addClass("invalid-feedback")
				.append("<span class=''>" + val + "</span>")
		});
	}
}
```
É por meio do o argumento `xhr` que vamos capturar o objeto `Map` enviado como resposta pelo **_controller_**. Para ter acesso a seu conteúdo vamos usar o método `parseJSON()` do jQuery.

Como **o objeto `Map` é transformado em um JSON pela biblioteca Jackson**, que trabalhar em parceria com o Spring MVC em requisições AJAX, o método `parseJSON()` vai realizar o _parser_ do JSON e transformá-lo em uma lista, onde cada chave do JSON será uma linha na lista. Mas para recuperar o JSON na resposta usamos o método `responseText` do argumento `xhr`.

Com a lista recuperada, basta realizar um loop para ter acesso a cada linha isoladamente. Para isso, usamos o método `each()` do jQuery com dois argumentos, o `key` para recuperar a chave e o `val` para recuperar o valor da chave. Lembrando que a chave será o nome do campo e o valor a mensagem de validação.

Para colocar a borda vermelha nos campos trabalhamos com o seguinte processo
```js
$("#categoria").removeClass("is-invalid");
$("#preco").removeClass("is-invalid");
$("#linkPromocao").removeClass("is-invalid");
$("#titulo").removeClass("is-invalid");
```
Aqui, estamos dizendo ao jQuery que vamos acessar o campo no formulário a partir de seu `id`. Como `key` é o nome do campo, ao concatena-lo com o sustenido (#) estamos especificando o `id` para o jQuery (`'#' + key == '#' + 'categoria'`). Já a operação com o método `addClass()` vai então inserir a classe `is-invalid` no campo do `id` referente e assim o componente no formulário ficará com a borda vermelha.

Já para a inclusão da mensagem, usamos as instruções a seguir:
```js
$("#error-" + key)
    .addClass("invalid-feedback")
    .append("<span class=''>" + val + "</span>")
```
Novamente estamos trabalhando com o `id` de um campo baseado no parâmetro `key`. Porém, dessa vez, o campo no formulário é um `div` com o `id` iniciado por `error-`. Ao concatenar a chave completamos o nome do campo.
```html
<div id="error-categoria"></div>
```

Incluímos nesse `div` uma classe do Bootstrap 4 para formatar a fonte e a cor da mensagem. Assim, trabalhamos com o método `addClass()` setado com a classe de CSS `invalid-feedback`. Entretanto, a mensagem será inserida em outro componente Html, que será um `span`. Esse componente será criado dinamicamente dentro do `div` com o método `append()` do jQuery. E como valor do campo inserimos a mensagem.

## Removendo a validação após o sucesso

Quando o usuário tentar inserir uma promoção e pelo menos um campo não respeitar a validação, a resposta será a mensagem de validação e o campo com a borda vermelha. Instruindo assim, o usuário a preencher corretamente este campo.

Porém, depois disso, quando a operação for reenviada com a correção sugerida pela mensagem de validação e o retorno for de sucesso, será preciso remover a mensagem e a cor vermelhar do formulário. Esse processo é bastante simples e pode ser realizado no parâmetro `beforeSend`.

### Para remover as mensagens de validação dos campos, usamos a instrução:
```js
$("span").closest('.error-span').remove();
```
Essa instrução vai remover todos os componentes do tipo span que tenham a classe `error-span` e assim, as mensagens desaparecem.

Já para remover as bordas dos campos podemos trabalhar de duas formas. A primeira é remover campo a campo as bordas, para isso, declaramos o `id` de todos os campos que podem precisar dessa remoção:
```js
$("#categoria").removeClass("is-invalid");
$("#preco").removeClass("is-invalid");
$("#linkPromocao").removeClass("is-invalid");
$("#titulo").removeClass("is-invalid");
```

Veja que a exclusão das bordas vermelhas é realizada ao remover a classe que colocou essas bordas no componente. A segunda forma de realizar esse processo é mais simples, e vai ocupar apenas uma linhas:
```js
$(".is-invalid").removeClass("is-invalid");
```

Essa instrução remove dos componentes a classe `is-invalid`, como na instrução anterior. Porém aqui, ao invés de acessar cada campo pelo seu `id`, tendo que declarar individualmente essa instrução para cada um deles, o jQuery vai localizar todos os campos que contém a classe `is-invalid`. Ao encontrar esses campos, ele já remove a classe.