# Monk Tutorials

## How To
+ Get the site's default language
+ Know the current active idioms

***
### Getting the default language
Você pode descobrir em qual idioma está o site a qualquer momento. Monk usa a arquitetura de options para guardar dados, então use a função [`get_option()`](https://developer.wordpress.org/reference/functions/get_option/) assim:

	$default_language = get_option( 'monk_default_language', false );

Lembre-se de passar um valor padrão( no caso, `false`) para verificar e evitar problemas.
O valor da variável será o locale do idioma, como viria se usasse o `get_locale()` do WordPress.

***
### The active idioms of your site
Assim que ativar o Monk, você vai dizer em quais línguas quer seu conteúdo, para que alcance o público máximo. Uma forma eficiente de saber quais idiomas estão ativos é:

	$languages = get_option( 'monk_active_languages', false );

O retorno será um array com todos os locales ativos no site, algo assim:

	1 => 'en_US',
	2 => 'pt_BR',
	3 => 'fr_FR',
	4 => 'es_ES'

