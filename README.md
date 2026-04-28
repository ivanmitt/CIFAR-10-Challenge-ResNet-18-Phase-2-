# CIFAR-10-Challenge-ResNet-18-Phase-2-
My ResNet-18 architecture that won my class's CIFAR-10 competition.

For Phase 2, we weren allowed to use transfer learning. All the code was initially run on Google Colab using a T-4 GPU.
My methodology behind Phase 2 was to essentially "fit" the CIFAR-10 dataset to the standard ResNet-18 architecture given the weights were trained on ImageNet's 224x224 resolution.

QOL Functions:
In the initial mounting of the CIFAR-10 dataset I added a copy command for the GPU's to download the data locally, when I initially ran these models I had poor network connection and didn't want to wait for each image to be passed back and forth over the network.
Secondly, when I set the device to use the GPU, I added a failsafe to default to CPU in case the GPU's VRAM ran out.

Data Augmentation Summary:
To adjust the training set to the standard ImageNet format, I resized all 32x32 images to 224x224: failing to do so would've made the transfer learning essentially useless. I omitted my original cropping function to off-center images, but kept the horizontal flip to double my dataset.

Label Smoothing Summary:
I set the model's label smoothing to 90% sure of the image, at 100% the model would've overfit to the training set and underperformed in the testing portion.

ResNet-18 Summary:
As opposed to Phase 1, I kept the kernel size at 7x7 and stride at 2 pixels. Additionally, I didn't nullify the MaxPool function since the ResNet-18 needed to run exactly as it did when it was trained on ImageNet.

Learning Summary:
In class we implemented Adam optimizers to adjust weights, I used an AdamW optimizer as it's objectively better at preventing overfitting. Next, for Phase 2 I set a relatively low learning rate since the model already could identify characteristics, it just needed to fine-tune to the CIFAR-10 dataset. Additionally, I ommitted any features from ImageNet that weren't present in CIFAR-10. To prevent a small, linear learning function causing my model to skip over more profound learning curves, I applied a Cosine Annealing function. This changes the learning rate to decrease over time cosinusoidally, allowing the model to settle into a local minimum. Lastly, I set the learning rate optimizer to one fifth of epochs being run, meaning the model would reset it's learning rate back to the max after every 10th epoch. The idea behind this was to cause the model to jump over any local minima it would otherwise settle in.

Training Summary:
After 50 epochs, the model finished with an accuracy of 100% (initially achieved in epoch 30), each epoch taking roughly 143 seconds to train (over triple the time of Phase 1).

Testing Summary:
As a result, the model finished with an F-1 score of 95%, the highest for my class' Phase 2.

Further Optimizations:
Across all the documentation I read about ResNet-18's, I think my model did fairly well. The only adjustments I could make are more data augmentations to add to the training dataset, slightly adjusted learning rates, or a potentially better-suited optimizing function for the weights.
