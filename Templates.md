The editor stores its content as JSON. To convert it to HTML you can use the `blocks` field method in your templates.

```php
<?= $page->text()->blocks() ?>
```

This will create the HTML defined in each block snippet. 

## Block collection

The `blocks` field method returns a `Blocks` collection, which can either be converted to HTML by simply echoing it (see above) or it can be used to inspect blocks individually and loop through them. The Blocks collection has the same methods as all other Kirby collections, like `first`, `last`, `nth`, `sortBy`, `filterBy`, `limit`, `offset` etc.

```php
<?php foreach ($page->text()->blocks() as $block): ?>
<!-- create some custom HTML for each block -->
<?php endforeach ?>
```

[Read more …](https://github.com/bastianallgeier/editor/wiki/Block-collection)

## Block object

Each block in the `Blocks` collection is a `Block` object, which has a set of methods you can use in your template or [custom block snippets](https://github.com/bastianallgeier/editor/wiki/Block-snippets). 

[Read more…](https://github.com/bastianallgeier/editor/wiki/Block-object)