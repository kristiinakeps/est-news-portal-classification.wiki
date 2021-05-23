# Models

Two types of models were used for classification: CNN and EstBERT. Both gave promising results, however CNN was mostly used due to training time and memory constraints.

## CNN

CNNs are mostly used in image analysis, but they can also be used for processing text. The main idea behind convolutional layers is that they act as feature extractors by using filters that learn to pay attention to specific features. The CNN model was based on one of the models used in the labs of the LTAT.01.001 Natural language processing course, which in turn was based on [this](https://github.com/bentrevett/pytorch-sentiment-analysis/blob/master/4%20-%20Convolutional%20Sentiment%20Analysis.ipynb) tutorial.

The first step was preprocessing ang extracting vectors. Stanza’s pipeline was used to tokenize the text and then the tokens were mapped to pretrained vectors from [here](https://dl.fbaipublicfiles.com/fasttext/vectors-crawl/cc.et.300.vec.gz). Only the 50000 most frequent vectors were used. The CNN model consists of an embedding layer, convolutional layer, pooling layer, dropout and a linear layer followed by the softmax function (figure 1). Adam was used as the optimizer and cross entropy was used for loss.

![CNN architecture](https://github.com/kristiinakeps/est-news-portal-classification/blob/master/images/cnn_architecture.png)

_Figure 1. CNN architecture_

The data was split to training and testing set so that 20% was used for testing and 80% for training out of which in turn 30% was used for validation. Since the dataset was quite large, only a small sample was used to try out different models, namely up to 1000 articles from each news portal. Different models were created that used different parts of the article as inputs. For example the title, the first 100 words of an article and the whole article itself. The authors also tested two different vocabulary sizes (25 000 and 50 000) and two different sets of stop words. The first set was created by the authors by taking the 200 most frequent words from a dataset of around 60 000 articles and the second set of stop-words was a general one for Estonian from [here](https://datadoi.ee/handle/33/78). The accuracies, F1-scores and losses of these models on a test-set are presented on figure 2.

![Accuracies, F1-scores and losses](https://github.com/kristiinakeps/est-news-portal-classification/blob/master/images/model_acc_f1_loss.png)

_Figure 2. Accuracies, F1-scores and losses of different models_

As can also be seen from the figure, predicting the portal based on just the title didn't give good results. The first 100 words as input achieved accuracy 61%. Using the most frequent words from the articles as stop-words also brought down the accuracy to 55%. Using general stop-words got the best accuracy on the test-set, around 79%, but it was very close to using no stop-words at all (accuracy 78%). There didn't seem to be much difference between the used vocabulary size, the difference in accuracy was less than 1% for vocabulary sizes 25 000 and 50 000. The model with no stop-words and a vocabulary of 50 000 words was chosen as the final model, which was trained on a larger dataset with up to 10 000 articles from each news portal (around 60 000 in total). A graph of training and validation accuracies and losses is presented on figure 3.

![Training accuracy and loss](https://github.com/kristiinakeps/est-news-portal-classification/blob/master/images/training_accuracy_loss.png)

_Figure 3. Training accuracy and loss_