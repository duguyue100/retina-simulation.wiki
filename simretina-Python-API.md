This page is the documentation of `simretina` package.

### `dataset` Module

+ `dataset.get_image(image_path, color=True, size=True)`
   ```
    Get image by given image path.

    Parameters
    ----------
    image_path : string
        target image absolute path
    color : bool
        if color is True then return a color frame with BGR encoding.
        if color is False then return a grey scale frame.
    size : bool
        if size is True then return the size of the frame.
        if size is False then just return the frame.

    Returns
    -------
    frame : numpy.ndarray
        a frame that contains target image.
    size : tuple
        size of the frame (optional).
   ```

+ `dataset.get_lenna(color=True, size=True)`
   ```
    Get Lenna image.

    Parameters
    ----------
    color : bool
        if color is True then return a color frame with BGR encoding.
        if color is False then return a grey scale frame.
    size : bool
        if size is True then return the size of the frame.
        if size is False then just return the frame.

    Returns
    -------
    frame : numpy.ndarray
        a frame that contains Lenna image.
    size : tuple
        size of the frame (optional).
   ```

+ `dataset.get_dog(color=True, size=True)`
   ```
    Get dog image.

    The picture of dog is retrieved from Caltech-256 datasets which
    you can find from [here](www.vision.caltech.edu/Image_Datasets/Caltech256/)

    Parameters
    ----------
    color : bool
        if color is True then return a color frame with BGR encoding.
        if color is False then return a grey scale frame.
    size : bool
        if size is True then return the size of the frame.
        if size is False then just return the frame.

    Returns
    -------
    frame : numpy.ndarray
        a frame that contains dog image.
    size : tuple
        size of the frame (optional).
   ```

+ `dataset.get_yuhuang(color=True, size=True)`
   ```
    Get Yuhuang Hu's photo.

    Parameters
    ----------
    color : bool
        if color is True then return a color frame with BGR encoding.
        if color is False then return a grey scale frame.
    size : bool
        if size is True then return the size of the frame.
        if size is False then just return the frame.

    Returns
    -------
    frame : numpy.ndarray
        a frame that contains Yuhuang Hu's photo.
    size : tuple
        size of the frame (optional).
   ```