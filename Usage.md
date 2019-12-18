# How to start the node

The node is intended to be running in a bundle with other nodes. See the [root robocar project](https://github.com/serge-m/sergem_robocar) for details

# How to start standalone node

In order to start the node, use the following commands
```
git clone -b development https://github.com/serge-m/omicron_ai_pilot_keras.git ai_pilot_keras
cd ./ai_pilot_keras/
sudo pip3 install -r requirements.txt
roslaunch launch/ai_pilot.launch
```

