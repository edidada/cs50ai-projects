# Traffic experiments

The initial full-data experiment ran remotely in GitHub Actions run
47128846757, commit 81e4f8d. Both architectures used the official 43-category
GTSRB distribution, 30x30 OpenCV images, in-model rescaling by 1/255, Adam,
categorical cross-entropy, ten epochs, and the same stratified 60/40 split
(random_state=1203). TensorFlow's seed was also 1203. Images retain OpenCV's
BGR channel order consistently in training and inference.

I first tried one Conv2D(32,3) and MaxPooling2D(2), followed by Flatten,
Dense(128,relu), and 43-way softmax, with no dropout. It learned quickly:
reported final training accuracy was 99.25% and test accuracy was 97.62%,
with test loss 0.1234. Training took about 2 seconds per epoch after setup.
I then tried two convolution/pooling stages (32 then 64 filters), a
128-unit dense layer, and dropout 0.5 before the output. This trained more
slowly (about 3 seconds per epoch), with final training accuracy 95.48%,
but reached 98.59% test accuracy and test loss 0.0551. This is the architecture
returned by get_model. Dropout makes online training accuracy less directly
comparable with evaluation accuracy because it is disabled at evaluation.

The second experiment changed both depth and dropout, so the improvement
cannot be attributed to either change alone. The baseline's larger train/test
gap suggests overfitting in this particular run, while the second architecture
has a better held-out result. One seed and a random image split do not prove
robustness on new cameras, countries, lighting, or independent sign tracks.
The held-out split was inspected for this comparison, so it is not an untouched
final benchmark. No hyperparameter sweep or deployment safety claim is made.
The original traffic.py command line separately completed ten epochs and saved
its model, with reported test accuracy 98.32%; its unstratified split differs
from the experiment split, so those results should not be treated as identical.

These values are rounded figures from the initial completed Actions log;
full history, exact metrics, predictions and model files are retained in the
traffic-results artifact. A subsequent validation workflow additionally reloads
saved models and compares predictions; its outcome must be checked separately.
All model training and execution takes place in Actions, not locally.
