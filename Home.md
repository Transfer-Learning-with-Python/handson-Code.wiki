버전 문제로 의견 주신 내용!

Dog_Breed_EDA.ipynb, 
CIFAR10_VGG16_Transfer_Learning_Classifier.ipynb

수정전
X_train = np.array([sp.misc.imresize(x, (48, 48)) for x in X_train])
X_val = np.array([sp.misc.imresize(x, (48, 48)) for x in X_val])
X_test = np.array([sp.misc.imresize(x, (48, 48)) for x in X_test])


수정후
from skimage.transform import resize

X_train = np.array([resize(x, (48, 48)) for x in X_train])
X_val = np.array([resize(x, (48, 48)) for x in X_val])
X_test = np.array([resize(x, (48, 48)) for x in X_test])