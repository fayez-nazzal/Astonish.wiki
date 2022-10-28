`FullScreen` component allow you to toggle full screen mode while in the presentation, the current slide will also be focused.

## Component API
|Prop | Required? | Description | Default Value |
|-----|-----------|---------|---------------|
| icon | false | A JSX element for the icon of the fullscreen button | pre-included icon

## Example
```jsx
import { Astonish, Slide, ArrowControls, FullScreen, Preview } from "astonish";

function Presentation() {
  return (
    <Astonish slideSx={SlideStyles}>
      <Slide sx={{ background: "hotpink" }}>I'm the first slide!</Slide>

      <Slide sx={{ background: "royalblue" }}>I'm the second!</Slide>

      <Slide sx={{ background: "limegreen" }}>I'm the third!</Slide>

      <Preview />
      <FullScreen />
    </Astonish>
  );
}

export default Presentation;

const SlideStyles = {
  display: "flex",
  flexDirection: "column",
  justifyContent: "center",
  alignItems: "center",
  fontSize: "32px",
  fontFamily: "Arial, Helvetica, Ubuntu, sans-serif",
};
```
Result:
<br />

[arrow_controls.webm](https://user-images.githubusercontent.com/49946791/198693464-85d94184-115a-4f97-8e77-f10439ae1d84.webm)
