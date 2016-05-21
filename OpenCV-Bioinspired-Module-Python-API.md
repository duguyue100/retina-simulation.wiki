This page gives a full description on `Python` API of `OpenCV`'s `bioinspired` module.
Most of contents are taken from [original post](http://docs.opencv.org/3.0-beta/modules/bioinspired/doc/retina/index.html#retina-clearbuffers).

_:tada: means checked out in `Python` module_

+ :tada: `cv2.bioinspired_Retina`: The `Retina` class, all functions are associated with this class. Once this class is initialised, the configuration is printed.

+ :tada: `cv2.bioinspired_Retina.clearBuffers()`: Clears all retina buffers (equivalent to opening the eyes after a long period of eye close ;o) whatchout the temporal transition occuring just after this method call.

+ :tada: `cv2.bioinspired_Retina.run(frame)`: Method which allows retina to be applied on an input image, after run, encapsulated retina module is ready to deliver its outputs using dedicated acccessors, see getParvo and getMagno methods
   + `frame`: the input Mat image to be processed, can be gray level or BGR coded in any format (from 8bit to 16bits)

+ :tada: `cv2.bioinspired_Retina.getParvoRAW()`: return a 1D matrix (encoding is R1, R2, ... Rn, G1, G2, ..., Gn, B1, B2, ...Bn), this output is the original retina filter model output, without any quantification or rescaling.

+ :tada: `cv2.bioinspired_Retina.getParvo()`: Accessor of the details channel of the retina (models foveal vision). Warning, getParvoRAW methods return buffers that are not rescaled within range [0;255] while the non RAW method allows a normalized matrix to be retrieved. This output is rescaled for standard 8bits image processing use in OpenCV.

+ :tada: `cv2.bioinspired_Retina.getMagnoRAW()`: return a 1D matrix (encoding is M1, M2,... Mn), this output is the original retina filter model output, without any quantification or rescaling.

+ :tada: `cv2.bioinspired_Retina.getMagno()`: Accessor of the motion channel of the retina (models peripheral vision). Warning, getMagnoRAW methods return buffers that are not rescaled within range [0;255] while the non RAW method allows a normalized matrix to be retrieved. This output is rescaled for standard 8bits image processing use in OpenCV.

+ :tada: `cv2.bioinspired_Retina.getInputSize()`: Retreive retina input buffer size.

+ :tada: `cv2.bioinspired_Retina.getOutputSize()`: Retreive retina output buffer size that can be different from the input if a spatial log transformation is applied.

+ :tada: `cv2.bioinspired_Retina.printSetup()`: Outputs a string showing the used parameters setup.

+ `cv2.bioinspired_Retina.applyFastToneMapping(frame)`: Method which processes an image in the aim to correct its luminance : correct backlight problems, enhance details in shadows.

+ `cv2.bioinspired_Retina.setColorSaturation(saturateColors=True, colorSaturationValue=4.0)`: Activate color saturation as the final step of the color demultiplexing process -> this saturation is a sigmoide function applied to each channel of the demultiplexed image.

+ `cv2.bioinspired_Retina.setup()`: Try to open an XML retina parameters file to adjust current retina instance setup => if the xml file does not exist, then default setup is applied => warning, Exceptions are thrown if read XML file is not valid

+ `cv2.bioinspired_Retina.write(fs)`: Write xml/yml formated parameters information

+ :tada: `cv2.bioinspired_Retina.setupIPLMagnoChannel()`: Set parameters values for the Inner Plexiform Layer (IPL) magnocellular channel this channel processes signals output from OPL processing stage in peripheral vision, it allows motion information enhancement. It is decorrelated from the details channel.

+ :tada: `cv2.bioinspired_Retina.setupOPLandIPLParvoChannel()`: Setup the OPL and IPL parvo channels (see biologocal model) OPL is referred as Outer Plexiform Layer of the retina, it allows the spatio-temporal filtering which withens the spectrum and reduces spatio-temporal noise while attenuating global luminance (low frequency energy) IPL parvo is the OPL next processing stage, it refers to a part of the Inner Plexiform layer of the retina, it allows high contours sensitivity in foveal vision.
