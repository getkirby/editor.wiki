The editor stores its content as JSON. To convert it to HTML you can use the `blocks` field method in your templates.

```php
<?= $page->text()->blocks() ?>
```

This will create the HTML defined in each block snippet. 

## Working with blocks

The `blocks` field method returns a `Kirby\Editor\Blocks` collection, which can either be converted to HTML by simply echoing it (see above) or it can be used to inspect blocks individually and loop through them. The Blocks collection has the same methods as all other Kirby collections, like `first`, `last`, `nth`, `sortBy`, `filterBy`, `limit`, `offset` etc.

### Looping through blocks

```php
<?php foreach ($page->text()->blocks() as $block): ?>
<!-- create some custom HTML for each block -->
<?php endforeach ?>
```

### Filtering blocks

```php
<?= $page->text()->blocks()->filterBy('type', 'h1')->html() ?>
```

## The Block object

Each block in the Blocks collection is a Block object, which has a set of methods you can use in your template or custom block snippets. 

### `$block->attrs()`

Returns an object of all attributes that are stored in the block. Each attribute is a Kirby content field and has access to all of Kirby's field methods. 

```php
<?= $block->attrs()->caption()->upper() ?>
```

### `$block->content()`

Returns a Kirby field object with the main content stored in the block. 

```php
<?= $block->content()->kirbytext() ?>
```

### `$block->hasNext()`

Checks if there's a next block

### `$block->hasPrev()`

Checks if there's a previous block

### `$block->id()`

Returns the unique block ID. This can be used to create hashed links to each block for example.

### `$block->indexOf()`

Returns the index of the block. The index starts at 0 for the first block.

### `$block->isFirst()`

Checks if the current block is the first block

### `$block->isLast()`

Checks if the current block is the last block

### `$block->isNth($nth)`

Checks if the current block has the given index

### `$block->kirby()`

Returns the parent Kirby instance

### `$block->next()`

Returns the next block if available. 

### `$block->nextAll()`

Returns a `Blocks` collection of all next blocks

### `$block->parent()`

Returns the parent `Site`, `Page`, `User` or `File` object

### `$block->prev()`

Returns the previous block if available

### `$block->prevAll()`

Returns a `Blocks` collection with all previous blocks

### `$block->siblings()`

Returns the `Blocks` collection with all siblings

### `$block->type()`

Returns the block type. This also refers to the loaded snippet in `/site/snippets/editor`
