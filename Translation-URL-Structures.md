Follow the Page Types defined on [WP Hierarchy](https://wphierarchy.com/)

### Archive Page
When an user try to access a post type archive that is not from default language we must prefix the language on the URL and filter posts by language.

#### Author Archive
- `example.com/autor/adminmonk/`
- `example.com/en_US/author/adminmonk/`

#### Category Archive
- `example.com/categoria/termo`
- `example.com/en_US/category/term`

#### Custom Post Type Archive
- `example.com/produtos`
- `example.com/en_US/products`

#### Custom Taxonomy Archive
- `example.com/tipo/termo`
- `example.com/en_US/type/term`

#### Date Archive
##### If it's only year.
- `example.com/2016`
- ` example.com/en_US/2016`

##### If it's year and mounth.
- `example.com/2016/12`
- ` example.com/en_US/2016/12`

##### If it's full date.
- `example.com/2016/12/13`
- ` example.com/en_US/2016/12/13`

#### Tag Archive
- `example.com/tag/termo`
- `example.com/en_US/tag/term`


### Singular Page
When an user try to access a single post or page that is not from default language we must prefix the language on the URL of the post.
- `example.com/sobre`
- `example.com/en_US/about`


### Site Front Page
When an user try to access the homepage adding the language parameter we must filter posts by language.
- `example.com`
- `example.com/?lang=en_US`
- `example.com/en_US`


### Search Result Page
When an user try to access the search page adding the language parameter we must filter posts results by language.
- `example.com/?s=Teste`
- `example.com/en_US/?s=Test`