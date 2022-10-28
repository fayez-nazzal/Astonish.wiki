The `Slide` component represents a slide in your presentation, only one `Slide` will be active in a given time.

## Component API
|Prop | Required? | Description | Default Value |
|-----|-----------|-------------|---------------|
|transition | false | The default transition applied to the slide, check the [Transitions](https://github.com/fayez-nazzal/astonish/wiki/Transitions) page for more info. | Defaults to the `defaultSlideTransition` prop given to the wrapper `Astonish` component.
| sx | false | Styles applied to this component. | N/A

## Examples

```jsx
import { ArrowControls, Astonish, FullScreen, Preview, Slide } from "astonish";

function Presentation() {
  return (
    <Astonish slideSx={SlideStyles}>
      <Slide sx={{ background: "hotpink" }}>I'm the first slide!</Slide>

      <Slide sx={{ background: "royalblue" }}>I'm the second!</Slide>

      <Slide sx={{ background: "limegreen" }}>I'm the third</Slide>

      <Preview />
      <ArrowControls />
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

![slide](https://user-images.githubusercontent.com/49946791/198686325-28a8f39d-0892-4720-af6a-0eebbf406636.gif)
