Scaffolding is a way of configuring the admin page, Each template file can have a **$scaffold_data** array.

The data from these extra inputs is saved to the data base under the **posts_meta**.

The **name** is converted from **This Input** to **this_input** and is used in the template to call the data.

## Options
* display
  * Admin
  * Front
* paged
  * singlee
  * paged
* posts_per_page
  * Per Page
* type   
  * checkbox
  * file
  * image
  * password
  * radio
  * reset
  * text
* name
* checked
* options
* notes
* required
  
## $scaffold_data
Array
```
$scaffold_data = array(
	'display' => 'admin',
	'paged' => 'paged',
	'posts_per_page' => 2,
	'name' => array(				
		'name' => 'Name',
		'input' => 'input',
		'type' => 'text',
		'notes' => 'This is a note'
		),
	'password' => array(
		'name' => 'Password',
		'input' => 'input',
		'type' => 'password',
 		'notes' => 'This is another'
		),
	'country' => array(                
		'name' => 'Countryn',
		'input' => 'option',
		'notes' => 'Option notes.',
		'options' => array ('Canada', 'USA', 'Mexico', 'UK', 'Japan')
        ),
	'message' => array(				
		'name' => 'Message',
		'input' => 'multiline',
		'type' => 'text',
		'notes' => 'Yes, more notes.'
		),
	'button' => array(				
		'button_name' => 'Button Name',
		'type' => 'button',
		'input' => 'input'
		),
	);
```

YAML
```
$scaffold_data = '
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
  input: input';
```