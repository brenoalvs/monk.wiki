Follow the Page Types defined on [WP Hierarchy](https://wphierarchy.com/)

### Site Front Page
When an user try to access the homepage adding the language parameter we must filter posts by language.
- `example.com`
- `example.com/?lang=en`
- `example.com/en`

### Singular Page
When an user try to access a single post or page that is not from default language we must prefix the language on the URL of the post.
- `example.com/sobre`
- `example.com/en/about`


### Post Type Archives
When an user try to access a post type archive that is not from default language we must prefix the language on the URL and filter posts by language.
- `example.com/produtos`
- `example.com/en/products`