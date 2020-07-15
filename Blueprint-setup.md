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

### `disallowed`

Instead of specifying allowed blocks, you can also set a list of `disallowed` blocks. **Both options (allowed and disallowed) cannot be mixed though**

```yaml
fields:
  text:
    label: Editor
    type: editor
    disallowed: 
      - h1
      - paragraph
      - image
```

## Replacing a textarea

You can switch a textarea field to the new editor field and the content should be converted to blocks automatically. 
