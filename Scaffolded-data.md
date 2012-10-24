Further instructions on the scaffold data can be found here: [[Scaffolding Structure]]

Scaffolded data is saved independently from the regular post data, this is to help search-ability as this data is stored as a serialized array.

To load this data in a template we can use the following:

```
$post = load::model ( 'page' );
$page_meta = $post->get_page_meta( $post->id ); ?>
```

An Object like this is returned: 

```
Meta Object
(
    [name] => Adam Patterson
    [country] => Canada
    [twitter] => adampatterson
)
```

To display the data simply call the object node like so. `<?= $page_meta->name ?>` will output **Adam Patterson**.

The above object was created from the following $scaffolding_data YAML. As you can see we are not extending any functionality, or registering and new content.

Custom data is set on the page that you will display it.

```
$scaffold_data = '
display: admin
name:
  name: Name
  input: input
  type: text
  notes: Full Name
country:
  name: Country
  input: option
  notes: Option notes.
  options:
    - Canada
    - USA
    - UK
twitter:
  name: Twitter
  input: input
  type: text
  notes: Twitter username, without the @ symbol.';
```