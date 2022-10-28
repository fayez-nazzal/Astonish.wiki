`Pane` is a low level component that allows you to add components to the Astonish layout, the `Preview` component is built on top of this.

## Component API
|Prop | Required? | Description | Default Value |
|-----|-----------|-------------|---------------|
| id  | true | A unique identifier for this pane component | N/A
| name | true | The display name of this pane component | N/A
| width | true | The width of this pane component ( When it is on the left/right position ) | N/A
| height | true | The height of this pane component ( When it is on the top/bottom position ) | N/A
| widthHorizontal | false | The width of this pane component ( When it is on the top/bottom position ) | N/A
| heightVertical | false | The height of this pane component ( When it is on the left/right position ) | N/A
| sx | false | Styles applied to this pane component


## Example
```jsx
import {
  Astonish,
  Slide,
  FullScreen,
  Preview,
  Pane,
} from "astonish";

function Presentation() {
  return (
    <Astonish slideSx={SlideStyles}>
      <Slide sx={{ background: "hotpink" }}>I'm the first slide!</Slide>

      <Slide sx={{ background: "royalblue" }}>I'm the second!</Slide>

      <Slide sx={{ background: "limegreen" }}>I'm the third!</Slide>

      <Preview />
      <FullScreen />
      <Pane
        id="test-pane"
        name="Test Pane"
        defaultPosition="right"
        width="320px"
      >
        <div>You can JSX children :)</div>
      </Pane>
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
![image](https://user-images.githubusercontent.com/49946791/198697046-5de1e220-3f1c-4f3b-ba0d-1e0e0323526c.png)

