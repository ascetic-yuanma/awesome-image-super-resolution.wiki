[1] Dong C, Loy C C, He K, et al. Image super-resolution using deep convolutional networks[J]. IEEE transactions on pattern analysis and machine intelligence, 2015, 38(2): 295-307. [[paper]](http://mmlab.ie.cuhk.edu.hk/projects/SRCNN.html)[[official project]](http://mmlab.ie.cuhk.edu.hk/projects/SRCNN.html)  
<u>***For training and testing:***</u>

```
python main.py -opt options\\train\\train_SRCNN.yml
python main.py -opt options\\test\\test_SRCNN.yml
```
<u>***Testing results:***</u>	[google drive](to be filled)

| algorithms & PSNR/SSIM |     Set5     |    Set14     |     B100     |   Urban100   |   Manga109   |
| :--------------------: | :----------: | :----------: | :----------: | :----------: | :----------: |
|    reported results    | 30.48/0.8628 | 27.50/0.7513 | 26.90/0.7103 | 24.52/0.7226 | 27.66/0.858  |
|     implementation     | to be filled | to be filled | to be filled | to be filled | to be filled |