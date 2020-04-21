## Description

Storybook/AEM supports a hybrid mode for rendering components. Hybrid mode combines the rendering and processing from AEM with the display in Storybook.

### Use Cases

- Third party libraries
- Backend logic manipulates the raw data
- Discrepancies between raw data and the data needed by the templates
- Test content for QA, Authors, Documentation

---

## Tech Design

> This tech design is a work in progress, and not finalized

### Proxy
- For hybrid mode to work properly, we need a proxy so that we can perform CORS operations from the sb/aem port to the aem port
- **Proposed Design:**
  - Provide a list and support for default proxy settings
  - Support a proxy object in the sb/aem config object that extends the default proxy settings

<details>
  <summary>Notes</summary>

- There needs to exist a middleware configuration for the proxy
  - Options
    - User manually creates the file + configurations
    - We create the file and manage it behind the scenes
    - We create the file for the user, populate it with our best guess, they can adjust as needed
</details>

---

### Mode
- We need a switch to toggle between standalone vs hybrid modes
- **Proposed Design:**
  - Extend the `aemMetadata` decorator
  - Supports global or story specific usage
  - Possible Names:
```
// Use one of these keys - or another to be proposed
addDecorator(aemMetadata({
  renderMode: 'standalone' || 'hybrid',
  displayMode: 'standalone' || 'hybrid',
  mode: 'standalone' || 'hybrid',
}));
```

<details>
  <summary>Notes</summary>

- Could be a story-by-story setting as well,
  - Some stories in hybrid mode
  - Some stories in standalone mode
</details>

---

### Configuration Object
- Hybrid mode requires the storybook-aem configuration object


<details>
  <summary>Notes</summary>

- Would need to halt startup, and flag the user in the console if they don't have the configuration, but are using hybrid mode configurations?
</details>
