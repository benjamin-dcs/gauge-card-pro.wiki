Starting from [v1.6.0](https://github.com/benjamin-dcs/gauge-card-pro/releases/tag/v1.6.0) Gauge Card Pro supports two different calculation methods for (gradient) segments. The difference is made by either configuring segments using `pos:` or `from:`. The change is implemented for the `from`-segments. `pos`-segments work as the card always has. Severity gauges (main gauge without needle or inner gauge with `mode: severity`) are also affected by this change.

For `from`-segments, the colour that you configure is rendered/calculated at the **midpoint** with the next segment (or `max`).

The images below are created using this configuration: 

**pos - segments**

```yaml
min: 0
max: 60
segments:
  - pos: 0
    color: green
  - pos: 20
    color: yellow
  - pos: 40
    color: red
```

**from - segments**

```yaml
min: 0
max: 60
segments:
  - from: 0
    color: green
  - from: 20
    color: yellow
  - from: 40
    color: red
```

***

At **10** the `pos`-segments gauge already started transitioning from green towards yellow. For `from`-segment gauges the first part is kept solid. So 0 to 10 is solid green.

<img src="https://github.com/user-attachments/assets/7b4ca9a0-d5fe-422c-a8c9-be29c50f115e" />

***

At **20** the `pos`-segments gauge shows solid yellow (as configured). The `from`-segments gauge is halfway between green and yellow.

<img src="https://github.com/user-attachments/assets/62fccda9-56f0-44a9-b9ff-0779e13e2a2c" />

***

At **30** the `pos`-segments gauge is halfway between yellow and red and thus showing orange. The `from`-segments gauge is now at the midpoint of the yellow segments and thus showing solid yellow.

<img src="https://github.com/user-attachments/assets/b0c84c02-49d2-499c-a362-9a831c3f044b" />

***

At **40** the `pos`-segments gauge has reached the red segment. The `from`-segments gauge is just halfway between yellow and red and thus showing orange.

<img src="https://github.com/user-attachments/assets/ae78dbe6-655c-4360-b329-455121054630" />

***

At **50** the `pos`-segments gauge is far into red. The `from`-segments gauge has now reached its red colour as well.

<img src="https://github.com/user-attachments/assets/4699be0f-fe30-4710-b069-6984dbcd39e7" />


