1. [Collecting data](#collecting-data)
2. [Preprocessing](#preprocessing) - converting data from rosbag to CSVs + images
3. [Training neural network](#training-neural-network)

## Collecting data 
TODO

## Preprocessing
Create and activate python2 virtual environment:
```
virtualenv -p python2 py2
source py2/bin/activate 
```

Install dependencies:
```
pip install -U pandas opencv-python pyyaml pycrypto rospkg gnupg
```

For each rosbag run converter
```
./extract_from_rosbag.py -rb PATH_TO_ROSBAG -d OUTPUT_DIRECTORY
```


## Training neural network
use train_nn.ipynb for data preprocessing and network training.
Probably python3 is required.