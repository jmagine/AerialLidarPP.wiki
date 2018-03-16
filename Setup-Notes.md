The following is for Ubuntu-16.04 VM installation of the project on 03-16-18:

Get project from GitHub:
First navigate to where you would like to install the project files. Then run:
* `git clone https://github.com/ThisChessPlayer/AerialLidarPP.git`

Ensure python3 is installed by running the following. If not, install it.
* `python3`

Get pip:
* `sudo apt-get install python3-pip`
* `python3 -m pip install --upgrade pip`

Install dependencies:
* `sudo python3 -m pip install numpy`
* `sudo python3 -m pip install scipy`
* `sudo apt-get install gdal-bin`
* `sudo apt-get install libgdal-dev`
* `sudo python3 -m pip install rasterio`
* `sudo apt-get install python3-tk`
* `sudo python3 -m pip install PyQt5`

Navigate to requirements file under AerialLidarPP/pathplan/requirements.txt and install it using:
* `sudo python3 -m pip install -r requirements.txt`

You are (hopefully) ready to go!
TODO update this section as appropriate when gui.py or stuff inevitably moves.
* `python3 gui.py`