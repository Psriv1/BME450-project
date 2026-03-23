# Classification of EMG signals to certain gestures

## Team members:
- Prithvi Srivastava (Psriv1)
- David Manuel (David-m-code)

## Project description:

The project goal is to categorize EMG signals corresponding to hand gestures and use them to output certain arduino script commands to a prototype prosthesis.

The project will utilize an EMG linked to the forearm order to obtain data from the muscles in the hand. This system will be fed into a convolutional neural network that will enable it to distinguish between gestures using a provided dataset. Once the system classifies a hand gesture it will be able to output a premade arduino script that commands a prototype prosthesis to perform a series of functions depending on the hand gesture.

The goal is to classify at least 5 gestures. Some examples of possible gestures could be:
- Fist 
- Flat hand
- Wave in 
- Wave out
- Peace sign (index and middle finger being opened)

These gestures can then be paired with arduino scripts that are tailored to either mimic the gesture. 

### Requirements:
- Myoware muscle sensor
- A system to normalize the data obtained from the muscle sensor and feed it into the convolutional neural network (a pre-processing raw EMG data phase)
- A convolutional neural network architecture that can be fed the pre-processed data and classify the gestures.
- A database of different variations of a set of hand gestures that the CNN can draw on to make inferences.
- A prototype prosthesis that performs certain output gestures (example: peace sign)

### Dataset:
We plan to utilize datasets from kaggle or to use our hands and EMG to train the computational neural network to classify gestures (we have the Thalmic labs Myo Armband which has 8 EMGs). 

### Application:
The output functions of the arm prosthesis could be applied to arm amputees. This could be a useful system to decide which set of commands the prosthesis needs to run for different situations. This model could be embedded into a myoelectric prosthesis.



