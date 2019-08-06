Once the plugin is installed, you can use the new `editor` field type in your blueprints:

```yaml
fields:
  text:
    label: Editor
    type: editor
```

## Options

### `allowed`

You can configure the allowed block types with the `allowed` option: 

```yaml
fields:
  text:
    label: Editor
    type: editor
    allowed: 
      - h1
      - paragraph
      - image
```
