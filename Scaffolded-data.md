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

To display the data simply call the object node like so. `<?= $page_meta->name ?>` would output **Adam Patterson**.

The above object was created from the following Scaffolding data YAML. As you can see you wont have to extend, register or modify any code. Scaffolding simply works.

Custom data is set on the page template that you will be rendering it. 

YAML
```
/**
display: admin
paged: paged
posts_per_page: 2
name:
  name: Name
  input: input
  type: text
  notes: This is a note
password:
  name: Password
  input: input
  type: password
  notes: This is another
country:
  name: Country
  input: option
  notes: Option notes.
  options:
    - Canada
    - USA
    - UK
message:
  name: Message
  input: multiline
  type: text
  notes: Yes, more notes.
button:
  button_name: Button Name
  type: button
  input: input
*/
```