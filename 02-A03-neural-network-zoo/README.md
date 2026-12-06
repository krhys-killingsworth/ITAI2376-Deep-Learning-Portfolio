# A03: The Neural Network Zoo, the CNN Dragonfly

**Task:** present one neural network architecture as an animal whose traits match how it works.
**Files:** `A03_CNN_Dragonfly_Slides_KrhystopherKillingsworth_ITAI2376.pdf`

## Why a dragonfly
A dragonfly's compound eye is a grid of thousands of tiny lenses, each seeing one small patch. A CNN does the same: small filters tile the image, each firing for one pattern such as an edge, a curve or a texture.

## Key ideas in the deck
* Convolution, ReLU and pooling repeat as a block; early layers find edges, deeper layers find parts and whole objects.
* **Weight sharing:** 1,728 weights in a 64-filter 3x3x3 convolution layer vs 150,528,000 in one fully connected layer of 1,000 neurons over a 224x224 colour image (biases not counted).
* Family tree: Neocognitron (1980), LeNet-5 (1998), AlexNet (2012), VGGNet (2014), ResNet (2015), YOLO (2016).
* Weak spots and fixes: data hunger (transfer learning), compute cost (lightweight models), tunnel vision (attention, Vision Transformers), adversarial fragility (Grad-CAM, adversarial training).

## Reflection
Match the animal to the habitat; one skeleton, many species; the zoo is mixing. References are listed on the final slide of the PDF.
