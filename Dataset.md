Object localization problems are extremely demanding by nature. For any given label, hundreds upon thousands of images are required. What's more, data augmentation becomes slightly less straight forward with the issues that images need to be altered in a way that either a) doesn't undermine the efficacy of the bounding boxes or b) can be similarly applied to the bounding boxes.

## The Original Plan
The problem of not having enough images was essentially a non-issue with the first dataset we were exploring.

[ImageNet Kaggle Competition](https://www.kaggle.com/c/imagenet-object-localization-challenge/data)

Unfortunately, it quickly became too unwieldy to manage. At 512 gb, no operation moved quickly. What's more, the only actual images provided was for the prediction set to be judged by Kaggle. Due to copyrighting reasons, Kaggle only provided the bounding boxes for the images that could then be iteratively downloaded off of ImageNet. Although having ample data was attractive, the start up costs were too high.

## The New Plan
Luckily, in the final hour, we were able to find a subset of the dataset of that original Kaggle competition.

[Tiny Image Net](https://tiny-imagenet.herokuapp.com/)

Originally a much simpler classification problem for one of Stanford's upper level CS courses, this dataset will give us the images and bounding boxes we need to classify and localize 200 different labels. Although the associated [Kaggle Competition](https://www.kaggle.com/c/tiny-imagenet/overview) is invite only, we can use comments and discussion from the originally intended [ImageNet Localization Challenge](https://www.kaggle.com/c/imagenet-object-localization-challenge) to keep us on track. 