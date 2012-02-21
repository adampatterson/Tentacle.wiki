Page meta is save with every entry, this includes [[Scaffolded Data]].

_Categories and Tags are stored independently from page meta due to their relations to content._

At the moment Breadcrumb title, Meta Keywords, Meta Description are standard and can be called much the same way you would as scaffolded data.

**Using:**
```
$page = load::model ( 'page' );
$get_page_meta = $page->get_page_meta( $data->id ); ?>
```

The out put of **$get_page_meta** would be:

```
Meta Object
(
    [bread_crumb] => 
    [meta_keywords] => 
    [meta_description] => 
)
```

To access the data you can use:
`<?= $get_page_meta->bread_crumb ?>`

