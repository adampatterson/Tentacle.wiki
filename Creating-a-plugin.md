## Introduction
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

## Registering an event:

```
	function method_one (){
		echo 'one ';
	}

	function method_two (){
		echo 'two ';
	}

	event::on('event_chain', 'method_one', 2);
	event::on('event_chain', 'method_two', 1);

	event::trigger('event_chain');
```	

## Turning events off:
```
	event::off('event_chain');

	event::off('event_chain', 'method_two');

	event::off(null, 'method_one');
```

## Test if an event exists:
	`var_dump(event::exists('event_chain'));`

** boolean true **
	
## Trigger an event:
```
	function method_name ( )
	{
		echo 'my method name';
	}

	event::on('event_name', 'method_name');

	event::trigger('event_name');
```
** my method name **

## Trigger an event and pass data to it:

```	function method_data ( $text = '' )
	{
		echo ' 1  my method data is '.$text;
	}
	
	function method_data_two ( $text = '' )
	{
		echo ' 2 my method data is '.$text;
	}
	
	event::on('event_data', 'method_data', 1);
	event::on('event_data', 'method_data_two', 2);
	
	
	event::trigger('event_data', 'this');
```	
** 1 my method data is this 2 my method data is this **
	
## Triggering a class and passing data to the method
```	
	class my
	{
		static function method_name ( $text = '' )
		{
			echo 'my class method name is '.$text;
		}
	}
	
	event::on('event_class', 'my::method_name');
	
	event::trigger('event_class', 'Lary');
```
	
** my class method name is Lary **
	
## Event chaining
```
	function method_sad ( $text = '' )
	{
		return str_replace('blah', "sad", $text);
	}

	function method_happy ( $text = '' )
	{
		return str_replace('sad', "happy", $text);
	}

	event::on('event_mood', 'method_sad', 1);
	event::on('event_mood', 'method_happy', 2);

	echo event::filter('event_mood', 'I am blah!');
```	
** I am happy! **	