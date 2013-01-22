Assets makes it easy to load you style sheets and JavaScript files while maintaining minimal asset requests.

The best example would be pages that don't require the WYSIWYG code should not load it.

```
load::library('assets');

script::on('wysiwyg', 'admin/js/editor/compressed.js', '0.2.0', FALSE);

style::on('wysiwyg-css', 'admin/js/editor/editor.css','screen',FALSE);
style::on('wysiwyg-theme', 'admin/js/editor/theme/default.css','screen',FALSE);

script::queue('wysiwyg', ASSET_BACK);

style::queue('wysiwyg-css', ASSET_BACK);
style::queue('wysiwyg-theme', ASSET_BACK);

script::get_backend();
style::get_backend();
```