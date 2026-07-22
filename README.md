<h2>TensorFlow-FlexUNet-Tiled-Image-Segmentation-Breast-Micro-Calcifications (2026/07/22)</h2>
Sarah T. Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b> Tiled-Breast-Micro-Calcifications </b> 
based on our 
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
TensorFlowFlexUNet Model </a>(TensorFlow Flexible UNet Image Segmentation Model for Multiclass) , 
and a 512x512 pixels 
<a href="https://drive.google.com/file/d/1MkkY3V4kT0qyQdbmqcJjoOzi0Chbf3th/view?usp=sharing">
<b>Tiled-Breast-Micro-Calcifications-ImageMask-Dataset-V2.zip</b></a> 
(<a href="https://creativecommons.org/licenses/by/4.0/legalcode">Creative Commons Attribution 4.0 International</a>) which was derived by us from <br><br>
<b>Suspicious_cases</b> of  
<a href="https://zenodo.org/records/5036062#.Y7XQB3bMLyY">
<b>Breast Micro-Calcifications Dataset with Precisely Annotated Sequential Mammograms</b> </a> on zenodo.org.
<br><br>
<hr>
<b>Actual Image Segmentation for Tiled-Breast-Micro-Calcifications Images of 512x512 pixels </b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear
 similar to the ground truth masks.
<br>
<br>
<table border=1 style='border-collapse:collapse;' cellpadding='5'>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/images/10011.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/masks/10011.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test_output/10011.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/images/10040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/masks/10040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test_output/10040.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/images/10237.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/masks/10237.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test_output/10237.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1  Dataset Citation</h3>
The dataset used here was derived from <br><br>
<b>Suspicious_cases</b> of  
<a href="https://zenodo.org/records/5036062#.Y7XQB3bMLyY">
<b>Breast Micro-Calcifications Dataset with Precisely Annotated Sequential Mammograms</b> </a> on zenodo.org.
<br><br>
The following explanation was taken from the above web site.
<br><br>
<b>Citing the Dataset</b><br>
The dataset is released under a Creative Commons Attribution license, so please cite the dataset 
if it is used in your work in any form. Published academic papers should use the academic paper citation for our paper. 
 Personal works, such as projects or blog posts, 
should provide a URL to this Zenodo page, though a reference to our paper would also be appreciated.
<br><br>
<b>Academic paper citation</b><br>
Loizidou, K., Skouroumouni, G., Pitris, C. et al. Digital subtraction of temporally sequential mammograms 
for improved detection and classification of microcalcifications.<br>
 Eur Radiol Exp 5, 40 (2021). https://doi.org/10.1186/s41747-021-00238-w
<br><br>
<b>General Information</b><br>
This dataset consists of 100 pairs of mammograms, from two temporally sequential rounds. 
Specifically, this dataset includes the prior and recent mammograms of CC and MLO view of each patient. <br>
This is a complete dataset for the detection and BI-RADS classification of breast micro-calcifications,
 using digital mammograms.<br>
  It contains normal (BI-RADS 1), benign (BI-RADS 2), and suspicious (BI-RADS 4-5) cases, and for 
  each mammogram, an image with precise annotation of each individual micro-calcification, 
  by two expert radiologists, is provided. In 32 suspicious cases, the biopsy results are also available.
<br><br>
<b>Citation</b><br>
Kosmia Loizidou, Galateia Skouroumouni, Christos Nikolaou& Costas Pitris. (2021).<br>
 Breast Micro-Calcifications Dataset with Precisely Annotated Sequential Mammograms (Version v1) [Dataset]. <br>
Zenodo. https://doi.org/10.5281/zenodo.5036062
<br><br>
<b>License</b><br>
<a href="https://creativecommons.org/licenses/by/4.0/legalcode">Creative Commons Attribution 4.0 International</a>
<br>
<br>
<h3>
2 Tiled-Breast-Micro-Calcifications ImageMask Dataset
</h3>
<h3>2.1 Download </h3>
 If you would like to train this Tiled-Breast-Micro-Calcifications Segmentation model by yourself,
please down load our dataset <a href="https://drive.google.com/file/d/1MkkY3V4kT0qyQdbmqcJjoOzi0Chbf3th/view?usp=sharing">
<b>Tiled-Breast-Micro-Calcifications-ImageMask-Dataset-V2.zip</b>
</a> (<a href="https://creativecommons.org/licenses/by/4.0/legalcode">Creative Commons Attribution 4.0 International</a>)

on the google drive,
expand the downloaded , and put it under <b>./dataset/</b> to be.
<pre>
./dataset
└─Tiled-Breast-Micro-Calcifications
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>Tiled-Breast-Micro-Calcifications Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/Tiled-Breast-Micro-Calcifications_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is not enough to use for a training set of our segmentation model.
<br><br>
<h3>2.2 Derivation of Tile-ImageMask-Dataset</h3>
The folder structure of the orignal <b>Suspicious_cases</b> is the following.<br>
<pre>
./Suspicious_cases
 ├─1
 │   ├─CC_prior_GT.jpg
 │   ├─CC_prior.dcm
 │   ├─CC_recent_GT.jpg
 │   ├─CC_recent.dcm
 │   ├─MLO_prior_GT.jpg
 │   ├─MLO_prior.dcm
 │   ├─MLO_recent_GT.jpg
 │   ├─MLO_recent.dcm
... 
 └─50
      ├─CC_prior_GT.jpg
      ├─CC_prior.dcm
      ├─CC_recent_GT.jpg
      ├─CC_recent.dcm
      ├─MLO_prior_GT.jpg
      ├─MLO_prior.dcm
      ├─MLO_recent_GT.jpg
      └─MLO_recent.dcm
</pre>
<b>Divide-and-Conquer Strategy</b><br>
Since the pixel size of the DICOM images of the original dataset is very large, from 3K to 4K,
we adopted the following <b>Divide-and-Conquer Strategy</b> for building our segmentation model.
<br><br>
<b>Step 1</b><br>
We generated a 512*6 x 512*6 pixels cropped ImageMask dataset with red colorized masks from the orignal DICOM and 
JPG GT files in all subfolders of <b>Suspicious_cases</b>.
<br>As shown below, the red calcification regions in the right mask pane are very small.<br>
<br>
<b>Sample Cropped Image and Mask of 3,072 x 3,072 pixels</b>
<table>
<tr>
<td><img src="./cropped/images/1_1.png" with="512" height="512"></td>
<td><img src="./cropped/masks/1_1.png" with="512" height="512"></td>
</tr>
</table>
<br><br>
<b>Step 2</b>. 
We generated a 512x512 pixels tiledly-split Breast-Micro-Calcifications ImageMask Dataset 
from the cropped one.
<br><br>
<b>Step 3</b>. 
We generated an augmented Breast-Micro-Calcifications ImageMask Dataset 
from the tiledly-split one by using the following offline augmentation tools<br>
<a href="https://github.com/sarah-antillia/Image-Deformation-Tool">Image-Deformation-Tool</a><br>
<a href="https://github.com/sarah-antillia/Image-Distortion-Tool">Image-Distortion-Tool</a><br>
<br>
<b>Step 4</b><br>
We trained and validated our FlexUNet model by the augmented Tiled-ImageMask-Dataset.
<br><br>
<b>Step 5</b><br>
We applied an inference (segmentation) method of the pretrained FlexUNet model to 
generate our own <b>simulated masks</b>, not annotated by human experts, to all 512x512 pixels tiled images.
<br><br>
<b>Step 6</b><br>
We generated our own 512x512 pixels 
<a href="https://drive.google.com/file/d/1MkkY3V4kT0qyQdbmqcJjoOzi0Chbf3th/view?usp=sharing">
<b>Tiled-Breast-Micro-Calcifications-ImageMask-Dataset-V2</b>
</a> from all pairs of the simulated masks and their corressponding tiled images.<br>
<br>
<h3>2.3 Train Sample ImageMask</h3>
<b>Train sample images</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train sample masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3 Train TensorflowFlexUNet Model
</h3>
 We trained Tiled-Breast-Micro-Calcifications TensorflowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters=16</b> and a large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorflowUNet.py">TensorflowUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3
input_normalize = True
normalization  = False
num_classes    = 2
base_filters   = 16
base_kernels  = (11,11)
num_layers    = 8
dropout_rate   = 0.03
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>

<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and "dice_coef_multiclass".<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b >Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>Infer section</b><br>
<pre>
[infer] 
images_dir    = "./mini_test/images/"
output_dir    = "./mini_test_output/"
</pre>
<br>
<b>RGB color map</b><br>
rgb color map dict for Tiled-Breast-Micro-Calcifications 2 classes.<br>
<pre>
[mask]
mask_file_format = ".png"
;Tiled-Breast-Micro-Calcifications 2
rgb_map={(0,0,0):0,(255,0,0):1,}
</pre>
<b>Epoch change inference callbacks</b><br>
Enabled epoch_change_infer callback.<br>
<pre>
[train]
epoch_change_infer     = True
epoch_change_infer_dir =  "./epoch_change_infer"
epoch_change_tiled_infer     = False
epoch_change_tiled_infer_dir =  "./epoch_change_tiled_infer"
</pre>
By using this epoch_change_tiled_infer callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder specified by <b>infer</b> section. 
 This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 
<b>Epoch_change_inference output at starting (1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (21,22,23)</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (43,44,45)</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>

<br>
In this experiment, the training process was stopped at epoch 45 by EarlyStoppingCallback.<br><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/train_console_output_at_epoch45.png" width="880" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>4 Evaluation</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications</b> folder,<br>
and run the following bat file to evaluate TensorflowFlexUNet model for Tiled-Breast-Micro-Calcifications.<br>
<pre>
>./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py  ./train_eval_infer.config
</pre>
Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/evaluate_console_output_at_epoch45.png" width="880" height="auto">
<br><br>Image-Segmentation-Tiled-Breast-Micro-Calcifications

<a href="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to this Tiled-Breast-Micro-Calcifications/test was very low, 
and dice_coef_multiclass very high as shown below.
<br>
<pre>
categorical_crossentropy,0.0009
dice_coef_multiclass,0.9996
</pre>
<br>
<h3>5 Inference</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorflowFlexUNet model for Tiled-Breast-Micro-Calcifications.<br>
<pre>
>./3.infer.bat
</pre>
This simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/mini_test_masks.png" width="1024" height="auto"><br>
<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Tiled-Breast-Micro-Calcifications  Images of 512x512 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks
, but lack precision in some areas.
<br><br>
<table border=1 style='border-collapse:collapse;' cellpadding='5'>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/images/10003.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/masks/10003.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test_output/10003.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/images/10010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/masks/10010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test_output/10010.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/images/10069.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/masks/10069.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test_output/10069.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/images/10186.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/masks/10186.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test_output/10186.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/images/10224.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/masks/10224.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test_output/10224.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/images/10330.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test/masks/10330.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/mini_test_output/10330.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>6 Tiled Inference</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorflowFlexUNet model 
for Tiled-Breast-Micro-Calcifications.<br>
<pre>
>./4.tiled_infer.bat
</pre>
This simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetTiledInferencer.py ./train_eval_infer.config
</pre>
<b></b><br>
<b>Tiled Infer section</b><br>
<pre>
[tiledinfer] 
overlapping = 64
images_dir    = "./cropped_mini_test/images/"
output_dir    = "./cropped_mini_test_output/"
</pre>
<br>
<b>Tiled Image Segmentation for Cropped-Breast-Micro-Calcifications Images of 3,072 x 3,072 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks
 except the second case.
<br><br>
<table border=1 style='border-collapse:collapse;' cellpadding='5'>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/images/1_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/masks/1_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test_output/1_1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/images/1_2.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/masks/1_2.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test_output/1_2.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/images/1_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/masks/1_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test_output/1_3.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/images/1_4.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/masks/1_4.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test_output/1_4.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/images/19_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/masks/19_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test_output/19_3.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/images/19_4.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test/masks/19_4.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Breast-Micro-Calcifications/cropped_mini_test_output/19_4.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. A Review of Computer-Aided Breast Cancer Diagnosis Using Sequential Mammograms</b><br>
Kosmia Loizidou, Galateia Skouroumoun,Christos Nikolaou and Costas Pitris<br>
<a href="https://www.mdpi.com/2379-139X/8/6/241">https://www.mdpi.com/2379-139X/8/6/241</a>
<br><br>

<b>2. TensorFlow-FlexUNet-Tiled-Image-Segmentation-IDRiD-HardExudates</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-IDRiD-HardExudates">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-IDRiD-HardExudates</a>
<br><br>

<b>3. TensorFlow-FlexUNet-Tiled-Image-Segmentation-FIVES-Retinal-Vessel</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-FIVES-Retinal-Vessel">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-FIVES-Retinal-Vessel</a>
<br><br>
<b>4. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model</a>
<br><br>


