# Section

**Description:** Block of content that typically includes a heading and text. May also include other relevant information in the form of images, subheadings, or lists.


## Import
```javascript
import Section from 'src/components/Section.jsx';
```

## Examples
#### Render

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

## Props
### Section
| color | `'light'` | `string` | `\| 'light' \| 'dark' \|` Color scheme |
| gap | `'normal'` | `string` | `\| 'normal' \| 'condensed' \| 'spacious' \| ` The spacing between sections. |

### Section.Heading
```
No props
```

### Section.Subheading
```
No props
```

### Section.Text
```
No props
```

### Section.Grid

### Section.List

## Notes
- Use this component with `<Aside>` to have a click-to-scroll to the relevant content.