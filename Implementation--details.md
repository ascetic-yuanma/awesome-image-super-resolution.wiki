# awesome-image-super-resolution
Implementation (training and testing codes & results) in a unified project of CNN-based single image super-resolution algorithms.

If you have any suggestions, please kindly send an e-mail to yuan.ma@whut.edu.cn.

## Requirements
Python = 3.6  
PyTorch = 1.1  
***Notice:*** This project is based on [[EDSR]](https://github.com/thstkdgus35/EDSR-PyTorch) and [[MMSR]](https://github.com/open-mmlab/mmsr).

## Training
***example:***

```
python main.py -opt options\\train\\train_SRCNN.yml
```

## Testing
***example:***

```
python main.py -opt options\\test\\test_SRCNN.yml
```