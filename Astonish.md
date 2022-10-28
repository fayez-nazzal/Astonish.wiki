`Astonish` component is the only required component of all, it simply gives it's children the power in order to Astonish!

## Component API
|Prop | Required? | Description | Default Value |
|-----|-----------|-------------|---------------|
|theme| false      | The global theme of your presentation, accepts `theme-ui` theme object. | ```{colors: {primary: "#3ec3c5" ,background: "#fafbfc","preview-background": "#fafbfc","previewbox-shadow": "0 0 8px #0000001a","fullscreen-icon": "#3ec3c5","arrow-icon":"#3ec3c5","slide-number": "#3ec3c5",overlay: "#44444425","overlay-border": "",}}```
| sx | false | Styles for the wrapper component | N/A
| innerSx | false | Styles for the inner wrapper of your slides. | N/A
| slideSx | false | Default styles appliead to each `Slide` component | N/A
| paneSx  | false | Styles applied to the Layout Panes, e.p: `Preview` component pane. | N/A
| infiniteControls | false | When enabled, going `next` when you are on the last slide will bring you back to the first one, and vise versa. | false
| defaultSlideTransition | false | The default `Transition` object applied to `Slide` components | ```SlideToLeftTransition```