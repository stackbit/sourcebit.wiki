Sourcebit's [interactive setup process](https://github.com/stackbithq/create-sourcebit) allows users to choose plugins from a public repository, which lives in [GitHub](https://github.com/stackbithq/create-sourcebit/blob/master/plugins.json).

It consists of an array of objects with the following properties:

- `module` (String): The name of the plugin's npm module
  - _Example_: `sourcebit-source-contentful`
- `description` (String): A human-friendly description of the plugin
  - _Example_: `A Contentful source plugin for Sourcebit`
- `author` (String): The name/handle of the plugin's author
  - _Example_: `John Doe <john.doe@example.com>`
- `type` (enum: `source|target`): The type of plugin
  - _Example_: `source`

### Local plugin registry

You can create your own `plugins.json` file and tell the setup process to use it. This is useful when you're developing a plugin locally and you want it to appear on the list of available plugins without having to publish it to the official registry.

To use a local plugin registry, create a file with the structure above and start the setup process with the `--plugins` flag pointing to its path.

```shell
npx create-sourcebit --plugins=./my-plugins.json
```

<details>
  <summary><em>✏️ Example</em></summary>

```json
[
  {
    "module": "/Users/johndoe/sourcebit-source-contentful",
    "description": "A Contentful source plugin for Sourcebit",
    "author": "Stackbit",
    "type": "source"
  },
  {
    "module": "/Users/johndoe/sourcebit-target-jekyll",
    "description": "A Sourcebit plugin for Jekyll",
    "author": "Stackbit",
    "type": "target"
  }
]
```
</details>

### Adding plugins to the registry

If you'd like your plugin to appear as an option within the interactive setup process, please add it to the [registry file](https://github.com/stackbithq/create-sourcebit/blob/master/plugins.json) by submitting a pull request.