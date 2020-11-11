# How to Install:
Simply clone or download the src folder and include in your html project:<br>

    <script src="jsProgressGauge.min.js"></script>
    <link rel="stylesheet" href="jsProgressGauge.css">

*jsProgressGauge depends of **jQuery** to fully work.*

# How to Use:
Instantiate the gauge by selecting a node element and calling `JsProgressGauge()`, passing an options object, like this:

    let options = {};
    let myProgressGauge = $("#gaugeHolder").JsProgressGauge(options);

if done correctly, `myProgressGauge` will receive an object with `{options, jQueryElement, setValue()}` and the progress gauge will be rendered.

***

## _**Options:**_
**type**:<br> 
_datatype:_ `string` ("line" or "column")<br>
_default:_ `"line"`<br>

Used to specify if the gauge is vertical (column) or horizontal (line)
***
**value**:<br> 
_datatype:_ `int` (0 to 100)<br>
_default:_ `0`<br>

It's the value in percentage to specify the progress and fill the gauge.
***
**showLabel**:<br> 
_datatype:_ `boolean`<br>
_default:_ `true`<br>

If the label containing the value and/or display should be shown.
***
**showTitle**:<br> 
_datatype:_ `boolean`<br>
_default:_ `true`<br>

If the label containing the title should be shown.
***
**title**:<br> 
_datatype:_ `string`<br>
_default:_ `""`<br>

The progress gauge title
***
**duration**:<br> 
_datatype:_ `int`<br>
_default:_ `1000`<br>

How many miliseconds the filling animation will last
***
**labelUnit**:<br> 
_datatype:_ `string`<br>
_default:_ `"%"`<br>

The unit suffix to show after the value label
***
**animated**:<br> 
_datatype:_ `boolean`<br>
_default:_ `true`<br>

If the gauge would be animated
***
**fillBackgroundColor**:<br> 
_datatype:_ `string`<br>
_default:_ `"#3498db"`<br>

the color string to paint the filling part of the gauge (the progress bar). Also accepts linear gradient.
***
**backgroundColor**:<br> 
_datatype:_ `string`<br>
_default:_ `"#eeeeee"`<br>

the color string to paint the background part of the gauge (the bar). Also accepts linear gradient.       
***
**barRadius**:<br> 
_datatype:_ `int`<br>
_default:_ `4`<br>

border radius of the background part of the gauge (the bar)
***
**fillRadius**:<br> 
_datatype:_ `int`<br>
_default:_ `0`<br>

border radius of the filling part of the gauge (the progress bar)
***
**labelAlignment**:<br> 
_datatype:_ `string` (left,center or right)<br>
_default:_ `"right"`<br>

the horizontal alignment of the display/value label (only works if showTitle is false)         
***
**labelPosition**:<br> 
_datatype:_ `string` (top,center or bottom)<br>
_default:_ `"top"`<br>

the vertical alignment of the display/value and title labels        
***
**labelFontSize**:<br> 
_datatype:_ `int`<br>
_default:_ `14`<br>

display/value font size (in px)              
***
**titleFontSize**:<br> 
_datatype:_ `int`<br>
_default:_ `null`<br>

title label font size (in px), if null, will use the same as `labelFontSize`
***
**labelColor**:<br> 
_datatype:_ `string`<br>
_default:_ `"#000000"`<br>

display/value font color (accepts rgb, rgba, hex or color name)   
***
**titleColor**:<br> 
_datatype:_ `string`<br>
_default:_ `"#000000"`<br>

title label font color (accepts rgb, rgba, hex or color name)         
***
**barHeight**:<br> 
_datatype:_ `string`<br>
_default:_ `"15px"`<br>

the entire bar height, use a bigger value when using `type='column'`. 
***
**fillSize**:<br> 
_datatype:_ `string`<br>
_default:_ `"15px"`<br>

the filling part of the bar. When `type='line'` this refers to the height, when `type='column'` this refers to width. Set this smaller than `barHeight` to create borders.  
***
**width**:<br> 
_datatype:_ `string`<br>
_default:_ `"100%"`<br>

the entire bar width, use a bigger value when using `type='line'` (usually 100%).             
***
**boldLabels**:<br> 
_datatype:_ `boolean`<br>
_default:_ `false`<br>

if the labels of the gauge should be bold.              
***
**rotateLabels**:<br> 
_datatype:_ `boolean`<br>
_default:_ `false`<br>

if the labels of the gauge should be vertical instead of horizontal (only works if `type=column`) 
***
**labelFormatter**:<br> 
_datatype:_ `function`<br>
_default:_ `null`<br>
_arguments_: `(percent, htmlDisplayElement)`

set a function here to override the default value label and show whatever HTML you want in the display label. this function will be called each time the label would be updated or created. 
***
**onFinish**:<br> 
_datatype:_ `function`<br>
_default:_ `null`<br>
_arguments_: `(percent, options)`

If you are updating the gauge using `setValue()`, when the gauge value reaches `100`, this function will be called as callback.           
***
## _**Methods**_:
`setValue(newValue)`<br>
Use this to update the gauge value and display at runtime: `myJsProgressGauge.setValue(99)`

***
Explore some example codes here: <https://github.com/Calvin-2DWeb/jsProgressBar/wiki/examples>