Há dois sites para informações sobre a biblioteca jQuery: o [site oficial](http://api.jquery.com/jquery.ajax/) da biblioteca e também o [W3Schools](https://www.w3schools.com/jquery/jquery_ref_ajax.asp)..

Com a biblioteca usamos o método `$.ajax()`, dentre outros existentes. No código abaixo, após um clique em um botão com o `id='button'` o método `$.ajax()` será executado.
```js
$("#button").click(function(){  
    $.ajax({
        url: "/promo?id=" + 1, 
        cache: false,
        method: "get",
        success: function(result){  
            $("#titulo").html(result);  
        },
        error: function(xhr){
            console.log("Erro: " + xhr.status + " " + xhr.statusText);
        }
    });  
});
```
Nesse método temos alguns parâmetros que pode servir tanto para a requisição quando para a resposta da operação. Entre eles:

* **url** - parâmetro que recebe a URL de destino da requisição;
* **cache** - habilita ou desabilita o cache no lado cliente para próximas operações. O padrão é `true`;
* **method** - usado para definir o verbo HTTP da requisição. Poderá ser `POST`, `PUT` ou `GET`. **O padrão é `GET`**;
* **success** - a função declarada neste parâmetro irá receber o retorno do lado servidor em caso de sucesso (**`HTTP 200/OK`**);
* **error** - neste parâmetro declaramos uma função para tratar os erros ou exceções lançadas na operação. Se o servidor enviar uma resposta HTTP 404, 500, 503, entre outras na faixa de erro, a resposta não chegará em success, mas sim em error.

## SocialMetaTagController
O primeiro trabalho que teremos com Ajax será uma requisição que envie para o servidor a URL do produto que terá seus dados recuperados por meio das meta-tags. Esta requisição chegará ao controller `SocialMetaTagController`, descrito a seguir:
```java
@Controller
@RequestMapping("/meta")
public class SocialMetaTagController {
 
	@Autowired
	private SocialMetaTagService service;
	
	@PostMapping("/info")
	public ResponseEntity getDadosViaUrl(@RequestParam("url") String url) {
		
		SocialMetaTag socialMetaTag = service.getSocialMetaTagByUrl(url);
		return socialMetaTag != null ? ResponseEntity.ok(socialMetaTag) : ResponseEntity.notFound().build();
	}
}
```
1. A classe é anotada com `@Controller` para se tornar um `bean` gerenciado pelo Spring. E `@RequestMapping` tem como objetivo mapear o _path_ raiz da URI que vai acessar o controller.
1. No corpo da classe injetamos um objeto do tipo `SocialMetaTagService` para ter acesso ao método de captura das meta-tags. Para realizar o processo de injeção trabalhamos com a anotação `@Autowired` sobre a variável de instancia da classe a ser injetada.
1. O método **`getDadosViaUrl()` será aquele responsável por receber a requisição Ajax**. Sobre sua assinatura declaramos a anotação `@PostMapping()` com o _path_ `/info`. Sendo assim, a URI de acesso ao método deve ser `/meta/info`. Entretanto, é necessário que exista um parâmetro nesta requisição. Este parâmetro deve conter a URL da página que o JSoup deve capturar as meta-tags. A URL será recebida pelo método via anotação `@RequestParam` a qual vai capturar a URL pelo parâmetro `url` e atribuir o valor capturado ao objeto `String url`. Este parâmetro deverá estar presente na URI enviada ao controller: `/meta/info?url=http://www...`.
1. Já no corpo do método temos a chamada, via service, ao método que vai recuperar as meta-tags com o auxilio do JSoup. O valor retornado será atribuído a variável `socialMetaTag`.
1. O retorno ou a resposta da operação será um objeto do Spring do tipo `ResponseEntity`.  Caso a `socialMetaTag` esteja nula, o retorno conterá uma mensagem de erro do tipo `Http Status 404`, baseada no método `notFound()` da operação.
1. Se `socialMetaTag` for diferente de `null`, então a resposta enviada ao lado cliente vai conter um objeto `SocialMetaTag` com os dados das meta-tags recuperadas pelo JSoup.

## A requisição Ajax
Inicialmente a requisição enviada ao controller vai seguir o modelo apresentado abaixo. **O processo é iniciado quando o cliente colar a url do produto no campo do formulário**. Este campo deverá ter o `id='linkPromocao'`.
```js
$("#linkPromocao").on('change', function() {    
	var url = $(this).val();    	
	if (url.length > 7) {    		
		$.ajax({
			method:"POST",
			url: "/meta/info?url=" + url,
			cache: false,
			success: function( data ) {
				console.log(data);
				$("#titulo").val(data.title);
				$("#site").text(data.site);
				$("#linkImagem").attr("src", data.image);
			}
		});
	}
});
```
Com a url inserida no campo o evento `on change` do jQuery identifica esta ação e entra em operação, executando a função declarada em sua assinatura.
O primeiro passo da função será recuperar a url do campo, para isso, usamos a operação `$(this).val();`. O `$(this)` faz referencia ao componente do HTML que está sendo processado pelo jQuery no momento. Já o método `.val()` é usado para recuperar o valor do  que neste caso é a url inserida pelo usuário. O valor recuperado será atribuído a variável `url` que mais tarde será concatenada a URI da requisição no parâmetro `url` do `$.ajax()`.

A linha com o teste baseado em um **_IF_** é apenas para evitar que a função Ajax seja executada sem que haja qualquer informação na variável url.
* No método `$.ajax()` declaramos alguns parâmetros como o `method` para definir o envio como `POST`;
* No `url` temos a URI de acesso ao método do controller e ela está concatenada ao parâmetro que contém a `url do produto`;
* No `cache` usamos `false` para desabilita-lo;
* E em `success` recebemos a resposta de sucesso enviada pelo controller.

A resposta de sucesso vem com um objeto `SocialMetaTag` atribuído a variável `data`. A partir desta variável temos acesso aos atributos da classe `SocialMetaTag` para recuperar os valores das meta-tags e inseri-los nos componentes do formulário.
Para ter acesso aos componentes do HTML usamos os recursos do jQuery, selecionando cada componente pelo seu `id`. O componente  recebe o valor da meta-tag pelo método `.val()`, já o `id=site` não tem o atributo `value`, usamos então o método `text()`. E para a imagem usamos o `attr()` para incluir a url da imagem do produto no atributo `src`.

## Tratamento de erros
Caso não haja sucesso no retorno da requisição é porque algum tipo de `error` ocorreu no servidor ou mesmo a requisição pode não ter alcançado o servidor por algum motivo. Nesse caso, temos como enviar uma mensagem ao usuário por meio de dois parâmetros o `statusCode` ou o `error`.

Levando em conta o retorno do método `getDadosViaUrl()` do controller, caso o retorno a variável `socialMetaTag` seja nula a resposta será um `http status 404 (not found)`. Para situações como essas, a resposta não chegará ao parâmetro success de `$.ajax()`. Se tivermos declarado o parâmetro error, ele receberá a resposta. Este parâmetro funciona como uma espécie genérica de erros, capturando qualquer tipo de erro resultante da requisição.
Mas podemos especificar erros que sabemos que vão acontecer, como o `404`. Para isso, usamos o parâmetro `statusCode` declarando o código do erro esperado conforme a tabela de Http Status. Veja no exemplo a seguir como definir os dois casos citas:
```js
statusCode: {
    404: function() {
	$("#alert")
	    .addClass("alert alert-danger")
	       .text("Nenhuma informação pode ser recuperada dessa url.");
	}
    },
error: function() {
    $("#alert")
        .addClass("alert alert-danger")
	    .text("Ops... algo deu errado, tente mais tarde.");
    }
```
Neste exemplo o statusCode vai capturar qualquer resposta enviada com o `Http Status 404` e ao recebe-la vai incluir na página uma mensagem de erro para o usuário. Caso o código de erro seja qualquer outro como `500` ou `503`, a resposta será recebida pelo parâmetro `error`. Também é possível adicionar, por exemplo, o erro do tipo `500` no statusCode, como mostra o exemplo a seguir:
```js
statusCode: {
    404: function() {
	$("#alert")
	    .addClass("alert alert-danger")
	        .text("Nenhuma informação pode ser recuperada dessa url.");
	},
    500: function() {
        $("#alert")
	    .addClass("alert alert-danger")
	        .text("Ops... algo deu errado, tente mais tarde.");
    }
}
```

## Antes e Depois da requisição e resposta
O jQuery fornece parâmetros bastante uteis para serem usados antes de uma requisição e depois da resposta ser recuperada. 
* `beforeSend` é o parâmetro onde definimos uma função que será executada antes que a requisição seja enviada para o servidor.
* O `complete` é o parâmetro que finaliza a operação do `$.ajax()`, ou seja, será executado depois de uma resposta de sucesso ou de erro.
```js
$.ajax({
	method:"POST",
	url: "/meta/info?url=" + url,
	cache: false,
    beforeSend: function() {
    	$("#titulo").val("");
    	$("#site").text("");
    	$("#linkImagem").attr("src", "");
    },
    success: function( data ) {
	    console.log(data);
	},
    complete: function() {
    	alert("Operação concluída");
    }
});
```
No trecho de código apresentado o `beforeSend` tem como responsabilidade limpar os componentes da página. Essa ação vai acontecer antes que o jQuery faça a requisição. Já o complete, após uma resposta de erro ou sucesso, vai abrir um pop-up de alerta para exibir a mensagem Operação concluída.