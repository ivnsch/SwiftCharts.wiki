The main component to create content in SwiftChart are layers. Layers conform to the protocol [ChartLayer](https://github.com/i-schuetz/SwiftCharts/blob/master/SwiftCharts/Layers/ChartLayer.swift). It's probably helpful to think about layers like view controllers - they manage the model data and the presentation. The chart itself is only a lightweight container that iterates through the layers, calling methods like `chartInitialized` on them, when it's ready to display data, or broadcasting zooming and panning events, which each layer can decide to handle individually.

Everything that is displayed in a chart is part of a layer. The axes as well as the different content types are implemented using layers. Here is a quick diagram of the current layer hierarchy <TODO image>:

You of course can implement your own layers if you need a special kind of chart or high-level functionality not currently supported by SwiftCharts. An example of functionality where it would make sense to create a new layer would be a crosshair for the scatter chart. This requires special logic, and possibly state (e.g. a quadtree to optimize the search behaviour), which involves all the chart points. Things where you don't need a new layer, on the other side, is for example to customize the appearance or interactivity of individual chart points. In most of these cases you only have to use `ChartPointsViewsLayer` with a custom view generator or customize / extend one of the existing layers.






