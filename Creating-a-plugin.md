## Intorcuction
Tentacle has a really great event and trigger system based off the code by the guys at [Fuel](http://fuelphp.com/). Plugins can take full advantage of all core features in Tentacle.

## Minimum required files
Every plugin must have these two files to start, there must be a php file with the same name as the folder its in.

* {plugin_name}/info.yaml
* {plugin_name}/{plugin_name}.php

The info.yaml file must contain valid YAML and should have the following meta data.

## info.yaml
```
name: Plugin Name
url: http://tentaclecms.com
version: 1.0
description: Tentacles core Plugin
author:
  name: Adam Patterson
  url: http://adampatterson.ca
```

This information is displayed in the **admin/settings_plugin/** page

## {plugin_name}.php
This is the brains of the whole operation, Everything your plugin does will be controlled here.

A bare bones plugin will be comprised of two elements, The registration of an event, and the actual event that is triggered.

**Registering an event:**

`event::register('event_name', 'function_name');`

It is also possible to set a priority on your registered events, 1-9 where 9 is the least important.

```
<?php
# Register an event
event::register('event_name', 'example::call_one', 9);
event::register('event_name', 'example::call_two', 8);

# Event to be triggered
class example
{
	static function call_one($data = '')
    {
        echo 'one ';
    }

    static function call_two()
    {
        echo 'two ';
    }
}
```

**Triggering an event**
The above example would be called as such `event::trigger('event_name');` and output **two one**.

Read more on the triggers available [[Triggers]].

## Callback
These are more or less from the Fuel PHP documentation but show other examples.

```
// Define two even calbacks
function callback_one()
{
    echo 'callback one ';
}

function callback_two()
{
    echo 'callback two <br />';
}

// Register the events to "event_one"
event::register('event_one', 'callback_one');
event::register('event_one', 'callback_two');

// Unregister callback one
event::unregister('event_one', 'callback_one');

// Trigger the event
event::trigger('event_one');
// This will only echo "callback two"

// Unregister all callbacks from "event_one";
event::unregister('event_one');

event::trigger('my_event');
// Will output nothing.
```

## Trigger with Data
```
$data = 'boom';

event::register('event_two', 'callback_one');

// Trigger the event
event::trigger('event_two', $data);
```

## Test if an event exists
`var_dump(event::has_events('event_two'));`

## Trigger a method inside a class
```
class test_plugin{
    static function call_me(){
        echo 'maybe';
    }
}
event::register('event_three', 'test_plugin::call_me');

event::trigger('event_three');
```