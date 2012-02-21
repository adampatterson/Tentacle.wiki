```
page = load::model ( 'page' );
$get_page_meta = $page->get_page_meta( $data->id ); ?>
```

```
$scaffold_data = array(
	'display' => 'admin',
	'paged' => 'paged',
	'posts_per_page' => 2,
	'name' => array(				
		'name' => 'Name',
		#'label_name' => 'first_name', // Humanixe the name
		'input' => 'input',
		'type' => 'text',
		'notes' => 'This is a note'
		),
	'country' => array(
		'name' => 'Country',
		#'label_name' => 'first_name', // Humanixe the name
		'input' => 'input',
		'type' => 'text',
		'notes' => 'This is a note'
		),
	'twitter' => array(
		'name' => 'Twitter',
		#'label_name' => 'first_name', // Humanixe the name
		'input' => 'input',
		'type' => 'text',
		'notes' => 'This is a note'
		),
	);
```

```
Meta Object
(
    [name] => Adam Patterson
    [country] => Canada
    [twitter] => adampatterson
)
```