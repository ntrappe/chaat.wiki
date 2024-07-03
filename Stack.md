# Stack

**Description:** A stack is a list of text elements. The first element is the heading. The remaining elements can be pure text or text that links to an internal page or external website.


## Import
```javascript
import Stack from 'src/components/Stack.jsx';
```

## Examples
### Using Internal Page
#### Render
<img width="154" alt="Light background with title Sitemap and text for pages on the site" src="https://github.com/ntrappe/chaat/assets/33298966/70b67b62-d3bd-4992-ae2e-b5ed08ffe979">

#### Code
```javascript
() => (
  <Stack color={'light'}>
    <Stack.Heading>Sitemap</Stack.Heading>
    <Stack.InternalPage page={'projects'}>Design Case Studies</Stack.InternalPage>
    <Stack.InternalPage page={'career'}>Work Experience</Stack.InternalPage>
    <Stack.InternalPage page={'visual'}>Visual Portfolio</Stack.InternalPage>
  </Stack>
)
```

### Using External Page
#### Render
<img width="121" alt="Dark background with title Tech Used and items React, Vite, and Cypress linked" src="https://github.com/ntrappe/chaat/assets/33298966/634eea06-5b63-4d6e-aaa8-bf1484f20320">

#### Code
```javascript
() => (
  <Stack color={'dark'}>
    <Stack.Heading>Tech Used</Stack.Heading>
    <Stack.ExternalLink page={'https://react.dev'}>React</Stack.ExternalLink>
    <Stack.ExternalLink page={'https://vitejs.dev'}>Vite</Stack.ExternalLink>
    <Stack.ExternalLink page={'https://www.cypress.io'}>Cypress</Stack.ExternalLink>     
  </Stack>
)
```

## Props
### Stack
| Name | Default | Type | Description |
| ---- | ------- | ---- | ----------- |
| color | `'light'` | `string` | `\| 'light' \| 'dark' \|` Color scheme |

### Stack.Heading
```
No props
```

### Stack.Text
```
No props
```

### Stack.InternalPage
| Name | Default | Type | Description |
| ---- | ------- | ---- | ----------- |
| page |         | `string` | Name of an internal page |

### Stack.ExternalLink
| Name | Default | Type | Description |
| ---- | ------- | ---- | ----------- |
| link |         | `string` | Url of an external website |