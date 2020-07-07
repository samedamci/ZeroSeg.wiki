# Using `pip` (stable)
```shell
pip install --user ZeroSeg-Improved
```

# From source (development)
+ Install required dev dependencies to build package. \
**Debian**
```shell
sudo apt install git build-essential python-dev python-pip
```
+ Clone repository.
```shell
git clone https://github.com/samedamci/ZeroSeg && cd ZeroSeg
```
+ Install dependencies from PyPI.
```shell
pip install --user spidev
```
+ Build package.
```shell
sudo python3 setup.py install
```