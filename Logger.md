By default logging is only displaid to site administrators who are actively logged in. Logging is instance based meaning that data is not persistent from page to page.

## Set a logg event
```
logger::set( 'Name', 'Message', level=int );
```

### Logging levels
**Level**
* **0** null
* **1** info
* **2** success
* **3** warning
* **4** error

## Render log

```
logger::render();
```

**To return an array of all collected data call:**
```
logger::get();
```