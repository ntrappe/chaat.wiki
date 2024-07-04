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
  <Section>
    <Section.Heading>Problem</Section.Heading>
    <Section.Grid></Section.Grid>
    <Section.Text>The problem we wanted to solve...</Section.Text>
  </Section>
)
```

## Props
### Section
| Name | Default | Type | Description |
| ---- | ------- | ---- | ----------- |
| color | `'light'` | `string` | `\| 'light' \| 'dark' \|` Color scheme |
| gap | `'normal'` | `string` | `\| 'normal' \| 'condensed' \| 'spacious' \| ` The spacing between sections. |
| index | `'-1'` | `string` | Provide an index if you would like this section to correspond to a heading in `<Aside>`. The index **should match** the one [generated for the heading](https://github.com/ntrappe/chaat/wiki/Aside). No matching heading in `<Aside>`? Then, do **not provide** an index. |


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