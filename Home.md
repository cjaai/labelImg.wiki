Welcome to the labelImg wiki!

# Windows + Anaconda
## Download and install Anaconda (Python 3+)

## Open the Anaconda Prompt and go to the labelImg directory

## run the following
conda install pyqt=5
pyrcc5 -o libs/resources.py resources.qrc
python labelImg.py
python labelImg.py [IMAGE_PATH] [PRE-DEFINED CLASS FILE]

# UI(.ui)を.pyへ変換
Windows Shell
PS D:\anaconda3\Library\bin> .\pyuic5 -x 1.ui -o 1.py

refer to https://qiita.com/zack0828/items/d71c7123a518bb6cfb56

