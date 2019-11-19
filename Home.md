Kirby Editor is a new type of WYSIWYG editor for Kirby. It's a mixture between a regular WYSIWYG and a block editor to bring together the best parts of both worlds in a user-friendly interface.

## How does it look like? 

![Editor Screencast](https://user-images.githubusercontent.com/24532/68209079-e8797600-ffd2-11e9-9d91-0b786e041d19.gif)

## Installation

### Manual

[Download](https://github.com/bastianallgeier/editor/releases) and copy this repository to `/site/plugins/editor`.

### Composer

```
composer require getkirby/editor
```

## Requirements

You must use Kirby 3.3.0 or newer in combination with the Kirby Editor. 

## Blueprint setup

Once the plugin is installed, you can use the new `editor` field type in your blueprints:

```yaml
fields:
  text:
    label: Editor
    type: editor
```

[Read more …](./Blueprint-setup)

## In your templates

The editor stores its content as JSON. To convert it to HTML you can use the `blocks` field method in your templates.

```php
<?= $page->text()->blocks() ?>
```

[Read more …](./Templates)

## Block types

The Kirby Editor comes with a set of default block types to create rich content.

- [Code](./Block-types#code)
- [Heading 1](./Block-types#heading-1)
- [Heading 2](./Block-types#heading-2)
- [Heading 3](./Block-types#heading-3)
- [Image](./Block-types#image)
- [KirbyText](./Block-types#kirbytext)
- [Line](./Block-types#line)
- [Numbered list](./Block-types#numbered-list)
- [Unordered list](./Block-types#unordered-list)
- [Quote](./Block-types#quote)
- [Text](./Block-types#text)
- [Video](./Block-types#video)

[Read more …](./Block-types)

## Block snippets

You can customize the HTML output of each block individually with custom block snippets. All snippets for editor blocks must be located in `/site/snippets/editor`. 

[Read more …](./Block-snippets)

## Block extensions

The editor can be extended with custom block plugins. 

[Read more …](./Block-extensions)