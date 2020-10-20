# How to Install:
Simply clone or download the src folder and include in your html project:<br>

    <script src="jsprogressgauge.min.js"></script>
    <link rel="stylesheet" href="jsprogressgauge.css">

# How to Use:
Instantiate the gauge passing a parent element and an options object, like this:

    let myProgressGauge = new JsProgressGauge(document.getElementById("gaugeHolder"), {});

### Options:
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
**animation**:<br> 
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

the horizontal alignment of the display/value label (only works if showTitle = false)         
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
            
            
            labelColor: '#000',
            titleColor: '#000',
            labelFormatter: null,
            barHeight: '10px',
            fillSize: '10px',
            width: '100%',
            boldLabels: !1,
            rotateLabels: !1

### Methods:
`setValue()`