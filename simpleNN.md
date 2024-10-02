# simpleNN

```javascript
const { TFJSModel } = await import("https://episphere.github.io/tfjs/modelBuilder.js")const model = new TFJSModel({})await model.loadData({    "datasetURL": "https://episphere.github.io/ai/data/irisOHE.json",    "labelFieldName": "species",        "trainTestRatio": 0.8})await model.build()await model.train()await model.test()
```