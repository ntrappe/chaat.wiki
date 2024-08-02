# Preview

**Description:** A preview is used to entice the user to learn more about a topic or project. It contains a video that plays automatically, a placeholder image when the video is not playing, and corresponding text about the preview.

## Import
```javascript
import Preview from 'src/components/Preview.jsx';
```

## Examples
```javascript
() => {
  <Preview>
    <Preview.Video placeholder={'/museum.png'} media={'/museum.mp4'}></Preview.Video>
    <Preview.Content background='#222'>
      Explore the origins of the avant-garde.
    </Preview.Content>
  </Preview>
}
```

<img width="200" alt="Rounded box with top half showing an icon and control to play a video and bottom half with title and description" src="https://github.com/user-attachments/assets/0ecbf855-d0c5-4400-af09-cd9cdde19faa">

## Props
### Preview
| Name  | Default  | Type | Description |
| ----- | -------- | ---- | ----------- |
| color | `'dark'` | `string` | `\| 'dark' \| 'light' \|` Color scheme.  |

### Preview.Video
| Name  | Default  | Type | Description |
| ----- | -------- | ---- | ----------- |
| placeholder |  | `string` | Path to img/png/jpeg. |
| media |  | `string` | Path to mp4. |

### Preview.Content
| Name  | Default  | Type | Description |
| ----- | -------- | ---- | ----------- |
| background |  | `string` | Color for the background. |
