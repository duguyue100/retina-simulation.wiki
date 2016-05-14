This page gives a full description on `Python` API of `OpenCV`'s `bioinspired` module.
Most of contents are taken from [original post](http://docs.opencv.org/3.0-beta/modules/bioinspired/doc/retina/index.html#retina-clearbuffers).

_:tada: means checked out in `Python` module_

+ :tada: `cv2.bioinspired_Retina`: The `Retina` class, all functions are associated with this class. Once this class is initialised, the configuration is printed.

+ :tada: `cv2.bioinspired_Retina.clearBuffers()`: Clears all retina buffers (equivalent to opening the eyes after a long period of eye close ;o) whatchout the temporal transition occuring just after this method call.

+ :tada: `cv2.bioinspired_Retina.run(frame)`: Method which allows retina to be applied on an input image, after run, encapsulated retina module is ready to deliver its outputs using dedicated acccessors, see getParvo and getMagno methods
   + `frame`: the input Mat image to be processed, can be gray level or BGR coded in any format (from 8bit to 16bits)

+ `cv2.bioinspired_Retina.getParvoRAW()`: return a 1D matrix (encoding is R1, R2, ... Rn, G1, G2, ..., Gn, B1, B2, ...Bn), this output is the original retina filter model output, without any quantification or rescaling.

+ :tada: `cv2.bioinspired_Retina.getParvo()`: Accessor of the details channel of the retina (models foveal vision). Warning, getParvoRAW methods return buffers that are not rescaled within range [0;255] while the non RAW method allows a normalized matrix to be retrieved. This output is rescaled for standard 8bits image processing use in OpenCV.

+ `cv2.bioinspired_Retina.getMagnoRAW()`: return a 1D matrix (encoding is M1, M2,... Mn), this output is the original retina filter model output, without any quantification or rescaling.

+ :tada: `cv2.bioinspired_Retina.getMagno()`: Accessor of the motion channel of the retina (models peripheral vision). Warning, getMagnoRAW methods return buffers that are not rescaled within range [0;255] while the non RAW method allows a normalized matrix to be retrieved. This output is rescaled for standard 8bits image processing use in OpenCV.

+ `cv2.bioinspired_Retina.getInputSize()`: Retreive retina input buffer size.

+ :tada: `cv2.bioinspired_Retina.getOutputSize()`: Retreive retina output buffer size that can be different from the input if a spatial log transformation is applied.

+ :tada: `cv2.bioinspired_Retina.printSetup()`: Outputs a string showing the used parameters setup.

+