    let options = {
        animated: true,
        backgroundColor: "rgba(0,0,0, 0.7)",
        barHeight: "24px",
        barRadius: 4,
        boldLabels: false,
        duration: 1000,
        fillBackgroundColor: "linear-gradient(90deg,  #ff3311 50%, #88ff22 90%, #11ff55 100%)",
        fillRadius: 4,
        fillSize: "20px",
        labelAlignment: "center",
        labelColor: "#555",
        labelFontSize: 14,
        labelPosition: "top",
        labelUnit: "%",
        showLabel: true,
        showTitle: true,
        title: "Sales Target",
        titleColor: "#555",
        titleFontSize: null,
        type: "line",
        value: 62,
        width: "100%",
    }
    let lineProgress = $("#gaugeBox").JsProgressGauge(options);

The above code will produce this Progress Gauge:<br>
![gauge1](https://github.com/Calvin-2DWeb/jsProgressBar/blob/main/JsProgressGauge/gauge1.PNG)
***
    let options = {
        animated: true,
        backgroundColor: "rgba(0,0,0, 0.25)",
        barHeight: "320px",
        barRadius: 4,
        boldLabels: true,
        duration: 1000,
        fillBackgroundColor: "linear-gradient(0deg,  #0055ac 30%, #117ada 70%, #1199ff 100%)",
        fillRadius: 4,
        fillSize: "25px",
        labelAlignment: "center",
        labelColor: "#555",
        labelFontSize: 18,
        labelFormatter: (val, elem) => {return "US$ 93.280,00"},
        labelPosition: "center",
        showLabel: true,
        showTitle: false,
        titleColor: "#889",
        titleFontSize: null,
        type: "column",
        value: 64,
        width: "6px",
    }
    let lineProgress = $("#gaugeBox").JsProgressGauge(options);

The above code will produce this Progress Gauge:<br>
![gauge2](https://github.com/Calvin-2DWeb/jsProgressBar/blob/main/JsProgressGauge/gauge2.PNG)

***
    let options = {
        backgroundColor: "rgba(0, 0, 40, 0.5)",
        barHeight: "25px",
        barRadius: 15,
        boldLabels: true,
        duration: 1000,
        fillBackgroundColor: "linear-gradient(90deg,  #990099 10%, #aa2299 80%, #dd44aa 100%)",
        fillRadius: 15,
        fillSize: "25px",
        labelAlignment: "center",
        labelColor: "#990099",
        labelFontSize: 14,
        labelPosition: "top",
        labelUnit: "%",
        showLabel: true,
        showTitle: true,
        title: "Loading...",
        titleColor: "#990099",
        type: "line",
        value: 94,
        width: "100%",
    }
    let lineProgress = $("#gaugeBox").JsProgressGauge(options);

The above code will produce this Progress Gauge:<br>
![gauge3](https://github.com/Calvin-2DWeb/jsProgressBar/blob/main/JsProgressGauge/gauge3.PNG)