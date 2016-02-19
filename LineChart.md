


# LineChart ([demo](http://ajaxcontroltoolkit.devexpress.com/LineChart/LineChart.aspx))

 The LineChart control enables you to render a line chart from one or more series of values. This control is compatible with any browser that supports SVG including Internet Explorer 9 and above. This control can display two types of LineCharts: Basic and Stacked. 



## Properties

| Name | Description |
| --- | --- |
| AreaDataLabel |  Enables you to set text/label that will be shown in the tooltip and describe an area data value <br> |
| BaseLineColor |  Enables you to set the color of the chart's base lines <br> |
| CategoriesAxis |  Provides a set of values for the category axis to create a line chart <br> |
| CategoryAxisLineColor |  Enables you to set the color of the category axis lines <br> |
| ChartType |  Enables you to render two types of line charts: Basic or Stacked <br> |
| ClientSeries |  Provides a list of series to the client side <br>_**Remarks:**_ _The Series property is required for designer experience support because the editor always prevents the property's capability to provide values to the client side as ExtenderControlProperty at runtime_ |
| DisplayValues |  Whether or not show series values. <br> |
| Series |  Provides a list of series <br> |
| TooltipBackgroundColor |  Enables you to set a background color of the tooltip box <br> |
| TooltipBorderColor |  Enables you to set a border color of the tooltip box <br> |
| TooltipFontColor |  Enables you to set a font color of the tooltip box <br> |
| ValueAxisLineColor |  Enables you to set a color of a value axis line <br> |
| ValueAxisLines |  Enables you to set interval size for a value axis line <br> |


## Client properties

| Name | Description |
| --- | --- |
| [areaDataLabel](#areadatalabel) |  Enables you to set text/label that will be shown in the tooltip and describe a area data value <br> |
| [baseLineColor](#baselinecolor) |  Enables you to set a color of the chart's base lines <br> |
| [categoriesAxis](#categoriesaxis) |  Provides a set of values for the category axis to create a line chart <br> |
| [categoryAxisLineColor](#categoryaxislinecolor) |  Enables you to set a color of category axis lines <br> |
| [chartHeight](#chartheight) |  Enables you to customize chart height <br> |
| [chartTitle](#charttitle) |  Enables you to set the chart's title <br> |
| [chartTitleColor](#charttitlecolor) |  Enables you to set a font color of the chart's title <br> |
| [chartType](#charttype) |  Enables you to render two types of line charts: Basic or Stacked <br> |
| [chartWidth](#chartwidth) |  Enables you to customize chart width <br> |
| [clientSeries](#clientseries) |  Provides a list of series <br> |
| [displayValues](#displayvalues) |  Whether or not show series values. <br> |
| [theme](#theme) |  Enables you to control the appearance of a line chart with a CSS file <br> |
| [tooltipBackgroundColor](#tooltipbackgroundcolor) |  Enables you to set a background color of the tooltip box <br> |
| [tooltipBorderColor](#tooltipbordercolor) |  Enables you to set a border color of the tooltip box <br> |
| [tooltipFontColor](#tooltipfontcolor) |  Enables you to set a font color of the tooltip box <br> |
| [valueAxisLineColor](#valueaxislinecolor) |  Enables you to set a color of a value axis line <br> |
| [valueAxisLines](#valueaxislines) |  Enables you to set interval size for a value axis line <br> |


## Client methods

| Name | Description |
| --- | --- |
| [calculateInterval()](#calculateinterval) |  Calculates a distance interval for the value axis <br> |
| [calculateMinMaxValues(chartType)](#calculateminmaxvaluescharttype) |  Calculates minimum and maximum values of specified data <br> |
| [calculateValueAxis()](#calculatevalueaxis) |  Calculates label values for the value axis to display on the chart <br> |
| [drawAxisValues()](#drawaxisvalues) |  Writes horizontal and vertical axis values of the chart <br> |
| [drawBackgroundHorizontalLines()](#drawbackgroundhorizontallines) |  Draws background horizontal lines of the chart <br> |
| [drawBackgroundVerticalLines()](#drawbackgroundverticallines) |  Draws background vertical lines of the chart <br> |
| [drawBaseLines()](#drawbaselines) |  Draws base lines of the chart <br> |
| [drawLegendArea()](#drawlegendarea) |  Draws legends of the chart <br> |
| [drawLines()](#drawlines) |  Draws lines on the chart <br> |
| [initializeSVG()](#initializesvg) |  Creates SVG and its initial content <br> |


## Client properties

### displayValues

 Whether or not show series values. 

_Getter name:_ get_displayValues()<br>_Setter name:_ set_displayValues(value)

### chartWidth

 Enables you to customize chart width 

_Getter name:_ get_chartWidth()<br>_Setter name:_ set_chartWidth(value)

### chartHeight

 Enables you to customize chart height 

_Getter name:_ get_chartHeight()<br>_Setter name:_ set_chartHeight(value)

### chartTitle

 Enables you to set the chart's title 

_Getter name:_ get_chartTitle()<br>_Setter name:_ set_chartTitle(value)

### categoriesAxis

 Provides a set of values for the category axis to create a line chart 

_Getter name:_ get_categoriesAxis()<br>_Setter name:_ set_categoriesAxis(value)

### clientSeries

 Provides a list of series 

_Getter name:_ get_clientSeries()<br>_Setter name:_ set_clientSeries(value)

### chartType

 Enables you to render two types of line charts: Basic or Stacked 

_Getter name:_ get_chartType()<br>_Setter name:_ set_chartType(value)

### theme

 Enables you to control the appearance of a line chart with a CSS file 

_Getter name:_ get_theme()<br>_Setter name:_ set_theme(value)

### valueAxisLines

 Enables you to set interval size for a value axis line 

_Getter name:_ get_valueAxisLines()<br>_Setter name:_ set_valueAxisLines(value)

### chartTitleColor

 Enables you to set a font color of the chart's title 

_Getter name:_ get_chartTitleColor()<br>_Setter name:_ set_chartTitleColor(value)

### valueAxisLineColor

 Enables you to set a color of a value axis line 

_Getter name:_ get_valueAxisLineColor()<br>_Setter name:_ set_valueAxisLineColor(value)

### categoryAxisLineColor

 Enables you to set a color of category axis lines 

_Getter name:_ get_categoryAxisLineColor()<br>_Setter name:_ set_categoryAxisLineColor(value)

### baseLineColor

 Enables you to set a color of the chart's base lines 

_Getter name:_ get_baseLineColor()<br>_Setter name:_ set_baseLineColor(value)

### tooltipBackgroundColor

 Enables you to set a background color of the tooltip box 

_Getter name:_ get_tooltipBackgroundColor()<br>_Setter name:_ set_tooltipBackgroundColor(value)

### tooltipFontColor

 Enables you to set a font color of the tooltip box 

_Getter name:_ get_tooltipFontColor()<br>_Setter name:_ set_tooltipFontColor(value)

### tooltipBorderColor

 Enables you to set a border color of the tooltip box 

_Getter name:_ get_tooltipBorderColor()<br>_Setter name:_ set_tooltipBorderColor(value)

### areaDataLabel

 Enables you to set text/label that will be shown in the tooltip and describe a area data value 

_Getter name:_ get_areaDataLabel()<br>_Setter name:_ set_areaDataLabel(value)

## Client methods

### calculateInterval()

 Calculates a distance interval for the value axis 

### calculateMinMaxValues(chartType)

 Calculates minimum and maximum values of specified data 

_Params:_

* **chartType**
    * _Type:_ Sys.Extended.UI.LineChartType
    * _Description:_ Chart type


### calculateValueAxis()

 Calculates label values for the value axis to display on the chart 

### drawBackgroundHorizontalLines()

 Draws background horizontal lines of the chart 

### drawBackgroundVerticalLines()

 Draws background vertical lines of the chart 

### drawBaseLines()

 Draws base lines of the chart 

### drawLegendArea()

 Draws legends of the chart 

### drawAxisValues()

 Writes horizontal and vertical axis values of the chart 

### initializeSVG()

 Creates SVG and its initial content 

### drawLines()

 Draws lines on the chart 

# LineChartSeries ([demo](http://ajaxcontroltoolkit.devexpress.com/LineChartSeries/LineChartSeries.aspx))





## Properties

| Name | Description |
| --- | --- |
| Data |  Provides data for a particular series <br> |
| LineColor |  Enables you to set a line color for a particular series <br> |
| Name |  The name of the LineChart series <br> |
