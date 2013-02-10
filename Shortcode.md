## Set a short code

```
[short_code variable]
```

## Registering a shortcode:

```
add_shortcode( 'short_code', 'function_name' );
```

## Calling a shortcode

```
do_shortcode( $content );
```

## Shortcode function
```
function function_name ( $content ) 
{
   // Do something awesome with ( variable )
}
```