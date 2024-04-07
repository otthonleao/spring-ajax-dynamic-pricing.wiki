# MetaTags

A ideia é o usuário copiar a URL da página de um produto qualquer e depois cole em uma campo do formulário de cadastro de nossa aplicação. Assim, alguns dados desse produto como o título ou a imagem do produto sejam automaticamente preenchidos nos campos do formulário.

Para que isso aconteça, vamos **capturar essas informações a partir de meta tags que estarão incluídas** nessas páginas (no código fonte). Essas meta tags devem seguir dois padrões que são o [TwitterCard](https://developer.twitter.com/en/docs/tweets/optimize-with-cards/guides/getting-started.html) do Twitter/X e o OpenGraph.

Um exemplo pratico dessa meta tags pode ser visualizado a seguir:
```html
<meta name="twitter:title" content="Curso Java"/>
<meta name="twitter:site" content="@udemy"/>
```
Essas duas meta tags possuem um atributo `name` e como valor esse atributo tem o identificador da meta tag referente ao `TwitterCard`. O primeiro identificador tem como objetivo armazenar o título da página, de uma postagem em um blog ou mesmo de um produto que está sendo divulgado. E no atributo `content` é onde o texto contendo o titulo será armazenado.
Já a segunda meta tag vai ter armazenado o nome do site que a página pertence.
Existem diversos tipos de meta tags para o TwitterCard, as quais se pode encontrar mais detalhes na [documentação oficial](https://developer.twitter.com/en/docs/tweets/optimize-with-cards/guides/getting-started.html).

Já o [OpenGraph](http://ogp.me/) é um recurso usado pelo Facebook com o mesmo intuito, ou seja, ter acesso as informações de sites de terceiros. Entretanto, o OpenGraph tem um sistema diferente de meta tags, como pode ver a seguir:
```html
<meta property="og:title" content="Curso Java"/>
<meta property="og:site_name" content="udemy.com"/>
```
Observe que diferente do TwitterCard **o atributo identificador é `property`** e não `name`. Assim como, temos também uma diferença no **valor do atributo que será `og:`** seguido do tipo de instrução que a meta tag vai armazenar.
Para saber mais, acesse a documentação do [OpenGraph](http://ogp.me/).

Alguns sites de venda que possuem as meta tags do TwiiterCard ou do OpenGraph, assim, será mais pratico cadastrar os produtos durante o desenvolvimento.

* [Udemy](https://www.udemy.com/)
* [Pichau Informática](https://www.pichau.com.br/)
* [Guerra Digital](https://www.guerradigital.com.br/)
* [TeraByte Shop](https://www.terabyteshop.com.br/)
* [Walmart](https://www.walmart.com.br/)
* [Lojas Colombo](https://www.colombo.com.br/)
* [Cissa Magazine](https://www.cissamagazine.com.br/)
* [Carrefour](https://www.carrefour.com.br/)
* [Mobly](https://www.mobly.com.br/)

Algumas páginas de comércio eletrônico não possuem estas meta tags, desta forma, não vamos conseguir capturar as informações desejadas para nossa aplicação. Você pode verificar analisando o código fonte das páginas.

## JSoup HTML Parser
Para que possamos capturar as informações desejadas das meta tags vamos trabalhar com a biblioteca [JSoup](https://jsoup.org/). Esta biblioteca é uma excelente **ferramenta para a captura de dados em páginas HTML**. A documentação é bastante completa e existe uma larga quantidade de métodos disponíveis para este fim.

Vamos então, incluir a dependência do JSoup no arquivo `pom.xml` do projeto e assim ter acesso a seus recursos:
```xml
<dependency>  
     <groupId>org.jsoup</groupId>
     <artifactId>jsoup</artifactId> 
     <version>1.11.3</version>
</dependency>
```

No exemplo a seguir, extraído da página oficial, podemos verificar como funciona este processo:
```js
Document doc = Jsoup.connect("http://en.wikipedia.org/").get();
Elements newsHeadlines = doc.select("#mp-itn b a");
for (Element headline : newsHeadlines) {  
    log("%s\n\t%s", 
        headline.attr("title"), headline.absUrl("href"));
}
```
O código postado acessa uma página via URL adicionada como parâmetro ao método `JSoup.connect()`. Usando o método `get()`, o código HTML da página é retornado e armazenado na variável do tipo `Document`.
Tendo o código armazenado é possível, através de instruções, localizar partes especificas do código. No exemplo postado, o método `select()` vai localizar no código o componente HTML que tem o atributo `id` setado com o valor `#mp-itn b a`.
Ao encontrar o componente, todo seu conteúdo é extraído e armazenado na variável do tipo `Elements`, que funciona como uma lista de elementos do HTML. Fazendo um `foreach` nesta lista é possível capturar os valores de atributos desejados, usando métodos do JSoup como o `attr()` ou `absUrl()`.

## A classe SocialMetaTag
Os dados que vamos capturar das meta tags são o título, a url de acesso a página, a url da imagem destacada na página e o nome do site. Sendo assim, vamos criar a classe SocialMetaTag com os atributos que vão representar os dados capturados:
```java
public class SocialMetaTag implements Serializable {    
     private String site;
     private String title;
     private String url;
     private String image;
     //métodos get/set omitidos
}
```
## A classe SocialMetaTagService
A classe que vai ser usada para captura das informações desejadas é a SocialMetaTagService. Nela teremos os métodos responsáveis por este processo. Vamos agora examinar o método que captura as informações via TwitterCard:
```java
@Service
public class SocialMetaTagService {
     	
     private SocialMetaTag getTwitterCardByUrl(String url) {
          SocialMetaTag tag = new SocialMetaTag();
          try {
               Document doc = Jsoup.connect(url).get();
                    tag.setTitle(doc.head().select("meta[name=twitter:title]").attr("content"));
                    tag.setSite(doc.head().select("meta[name=twitter:site]").attr("content"));
                    tag.setImage(doc.head().select("meta[name=twitter:image]").attr("content"));
                    tag.setUrl(doc.head().select("meta[name=twitter:url]").attr("content"));
          } catch (IOException e) {
               e.printStackTrace();
          }
          return tag;
     }
}
```

Este método recebe como parâmetro a URL da página que terá os dados capturados. Para selecionar quais dados o JSoup deve nos retornar, vamos usar o método `head()` para ir diretamente ao conteúdo da tag `<head>` do HTML. **É nessa tag que as meta tags são adicionadas**.
Para selecionar o que queremos, vamos usar a instrução `meta[name=twitter:site]` no método `select()`. Essa instrução vai procurar pela meta tag twitter:site.  E para recuperar o valor da propriedade content, a qual vai conter o nome do site, usamos o método `attr("content")` informando como parâmetro o nome do atributo que queremos recuperar o valor.
Depois de recuperar o valor, podemos adicioná-lo ao objeto `SocialMetaTag`.  O mesmo processo deve ser realizado para as outras meta tags, assim como, para o OpenGraph, alterando apenas os dados específicos de cada meta tag.

## Acessos Restritos
Alguns sites podem usar de um recurso que identifica quem está realizando a requisição, ou navegador ou outro sistema que não seja um navegador, como um bot.
Esse tipo de sistema bloqueia o acesso de bots para evitar ataques, já que podem disparar uma grande quantidade de requisições e derrubar o site ou mesmo o bot pode ser usado para tentativa de invasão.
Como nosso sistema realiza as requisições por meio da biblioteca JSoup, nossas requisições podem vir a serem interpretadas como um bot e o acesso ser bloqueado.
Caso você tenha analisado a página de um site, que contenha todas as tags necessárias e mesmo assim, seu acesso lança um exceção e não consegue recuperar os dados, pode ser por conta desse bloqueio.
Por conta disso, a biblioteca JSoup disponibiliza um recurso simples que simula a requisição sendo realizada por navegador e grande parte das vezes consegue não ter o acesso bloqueado.
Para configura-lo, substitua a linha:
```java
Document doc = Jsoup.connect(url).get();
```
Por:
```java
Document doc = Jsoup.connect(url)  
        .userAgent("Mozilla")  
        .get();
```