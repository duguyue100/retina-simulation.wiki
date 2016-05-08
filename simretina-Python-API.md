This page is the documentation of `simretina` package.

### `__init___`

Public variables:
+ `package_path`: current absolute path of the package
+ `package_data_path`: absolute path to builtin data directory.

### `dataset` Module

This module contains APIs that call builtin testing images and videos.
Some utility functions are on the way.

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

+ `dataset.get_video(vid_path, color=True, size=True)`
   ```
    Get video by given video path.

    Parameters
    ----------
    image_path : string
        target image absolute path
    color : bool
        if color is True then return color frames with BGR encoding.
        if color is False then return grey scale frames.
    size : bool
        if size is True then return the size of the frame.
        if size is False then just return the frame.

    Returns
    -------
    frames : list
        a list of frames that contains the video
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

+ `dataset.get_horse_riding(color=True, size=True)`
   ```
    Get Horse Riding video sequence.

    The video is retrieved from UCF-101 dataet which is
    available from [here](crcv.ucf.edu/data/UCF101.php)

    Parameters
    ----------
    color : bool
        if color is True then return color frames with BGR encoding.
        if color is False then return grey scale frames.
    size : bool
        if size is True then return the size of the frame.
        if size is False then just return the frame.

    Returns
    -------
    frame : list
        list of frames that contains Horse Riding video.
    size : tuple
        size of the frame (optional).
   ```

+ `dataset.get_taichi(color=True, size=True)`
   ```
    Get Tai Chi video sequence.

    The video is retrieved from UCF-101 dataet which is
    available from [here](crcv.ucf.edu/data/UCF101.php)

    Parameters
    ----------
    color : bool
        if color is True then return color frames with BGR encoding.
        if color is False then return grey scale frames.
    size : bool
        if size is True then return the size of the frame.
        if size is False then just return the frame.

    Returns
    -------
    frame : list
        list of frames that contains Tai Chi video.
    size : tuple
        size of the frame (optional).
   ```