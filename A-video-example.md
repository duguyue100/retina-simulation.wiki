This page shows a concrete video example of OpenCV bio-inspired model.

|Horse Riding               |Horse Riding Parvo               |Horse Riding Magno               |
|:-------------------------:|:-------------------------------:|:-------------------------------:|
|[[images/horse-riding.gif]]|[[images/horse-riding-parvo.gif]]|[[images/horse-riding-magno.gif]]|

This video example is taken from [UCF-101 Action Recognition Dataset](http://crcv.ucf.edu/data/UCF101.php).
The first column is original video, the second column shows Provo frames,
and the third column presents Magno frames.

The `retina` model settings are as follows:

```json
Current Retina instance setup :
OPLandIPLparvo{
	 colorMode : 1
	 normalizeParvoOutput :1
	 photoreceptorsLocalAdaptationSensitivity : 0.75
	 photoreceptorsTemporalConstant : 0.9
	 photoreceptorsSpatialConstant : 0.53
	 horizontalCellsGain : 0.01
	 hcellsTemporalConstant : 0.5
	 hcellsSpatialConstant : 7
	 parvoGanglionCellsSensitivity : 0.75}
Current Retina instance setup :
IPLmagno{
	 normaliseOutput : 1
	 parasolCells_beta : 0
	 parasolCells_tau : 0
	 parasolCells_k : 7
	 amacrinCellsTemporalCutFrequency : 2
	 V0CompressionParameter : 0.95
	 localAdaptintegration_tau : 0
	 localAdaptintegration_k : 7}
```