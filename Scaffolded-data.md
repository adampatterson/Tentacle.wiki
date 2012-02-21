Further instructions on the scaffold data can be found here: [[Scaffolding-structure]]

Scaffolded data is saved independently from the regular post data, this is to help search-ability down the road.

To load this data from a template use the following:

```
$page = load::model ( 'page' );
$get_page_meta = $page->get_page_meta( $data->id ); ?>
```

An Object like this: 

```
Meta Object
(
    [name] => Adam Patterson
    [country] => Canada
    [twitter] => adampatterson
)
```

Can be created from the following $scaffolding_data array.

```
$scaffold_data = array(
	'display' => 'admin',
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

To display the data simply call the object node like so. `<?= $get_page_meta->name ?>` will output **Adam Patterson**.
