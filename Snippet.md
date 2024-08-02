# Snippet

**Description:** Small block of content to advertise a statement. Consists of a heading, body, and link for more information.


## Import
```javascript
import Section from 'src/components/Snippet.jsx';
```

## Examples
#### Render

#### Code
```javascript
() => (
  <Snippet>
    <Snippet.Heading></Snippet.Heading>
    <Snippet.Description></Snippet.Description>
    <Snippet.PrimaryAction>Learn more</Snippet.PrimaryAction>
  </Snippet>
)
```

## Props
### Snippet
| Name | Default | Type | Description |
| ---- | ------- | ---- | ----------- |
| color | `'light'` | `string` | `\| 'light' \| 'dark' \|` Color scheme |
