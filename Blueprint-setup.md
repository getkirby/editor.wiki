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

## Replacing a textarea

You can switch a textarea field to the new editor field and the content should be converted to blocks automatically. 
