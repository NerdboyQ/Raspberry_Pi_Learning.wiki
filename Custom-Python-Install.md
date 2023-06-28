# Download Python 3.10.7 source
1. First, setup Raspberry Pi OS on your microSD card. You can read my previous blog post on how to do it.   
2. Run this command to download the latest Python source code.
`wget https://www.python.org/ftp/python/3.10.7/Python-3.10.7.tgz`   
3. Install the build tools
Run these to install the build tools:   
`sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev`   
4. Configure, make and make install
Run these commands. The configure command may take several minutes depending on your Raspberry Pi.   
```
tar -xzvf Python-3.10.7.tgz 
cd Python-3.10.7/
./configure --enable-optimizations
sudo make altinstall
```   
> NOTE : This will install Python at /usr/local/bin/python3.10. To test the version, run this:   

`/usr/local/bin/python3.10 -V`
You will get this output:
```
Python 3.10.7
```
5. When you run python, you will still get the default 3.7.3.
`/usr/bin/python3 -V`   
output:   
`Python 3.7.3`   
6. To make the default version of Python 3.10.7, run this:   
```
sudo rm /usr/bin/python
sudo ln -s /usr/local/bin/python3.10 /usr/bin/python
```
7. Test whether Python 3.10.7 is the default version:   
```
python -V
Python 3.10.7
```