When you add this `SlideNumber` component below `Astonish`, you will get he index of each slide displayed inside. Think of this as page number.

## Component API
|Prop | Required? | Description | Default Value |
|-----|-----------|---------|---------------|
| position | false | The position of this component. Possible values are `top-left`, `top-right`, `top-center`, `bottom-left`, `bottom-right`, and `bottom-center` | `"top-right"`
| sx | false | Styles applied to this component.

## Example
```jsx
import { Astonish, Slide, SlideNumber } from "astonish";

function Presentation() {
  return (
    <Astonish slideSx={SlideStyles}>
      <Slide sx={{ background: "hotpink" }}>I'm the first slide!</Slide>

      <Slide sx={{ background: "royalblue" }}>I'm the second!</Slide>

      <Slide sx={{ background: "limegreen" }}>I'm the third!</Slide>

      <SlideNumber />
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
![ezgif-1-8b4f297a45](https://user-images.githubusercontent.com/49946791/198687088-0c64fdd8-4944-4562-983f-6bc5e4a81045.gif)

