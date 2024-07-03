# Aside

**Description:** An aside is a table of contents for each section in the main content of a page. It is a list of the headings for each section. When a section heading is clicked, the main content scrolls to that section.


## Import
```javascript
import Aside from 'src/components/Aside.jsx';
```

## Examples
#### Render
<img width="650" alt="Section research with aside shows that the research item is selected" src="https://github.com/ntrappe/chaat/assets/33298966/9a96dfe5-6c78-475a-8b3f-3c013015975a">

#### Code
```javascript
() => (
  <Aside>
    <Aside.Item>Overview</Aside.Item>
    <Aside.Item>Problem</Aside.Item>
    <Aside.Item>Background</Aside.Item>
    <Aside.Item>Research</Aside.Item>
    <Aside.Item>Approach</Aside.Item>
    <Aside.Item>Design</Aside.Item>
    <Aside.Item>Final Result</Aside.Item>
    <Aside.Item>Insights</Aside.Item>
  </Aside>
)
```

## Props
### Aside
| Name | Default | Type | Description |
| ---- | ------- | ---- | ----------- |
| ~color~ | ~`'light'`~ | ~`string`~ | `\| 'light' \| 'dark' \|` **In Progress** |
| verticalOffset | `130px` | `string` | Size of gap between the top of the page and the top of the aside. Can be in `px`, `em`, or `rem`. |
| width | `'narrow'` | `string` | `\| 'narrow' \| 'wide' \|` Amount of horizontal space it takes up. |

### Aside.Item
```
No props
```

## Notes
- Currently, there is no option to choose the default selected item. It will always be the first one in the list. 
- Ensure that you're using the `<Section>` component on your page. It will fire off the appropriate events for `<Aside>` and listen to for section heading clicks.