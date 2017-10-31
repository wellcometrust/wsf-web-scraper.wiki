## On Mac OS
### 1. Install Brew

First, If you're on Wellcome wifi, you may want to setup your proxies:

    $ export HTTP_PROXY=webcache.wellcomeit.com:8080
    $ export HTTPS_PROXY=webcache.wellcomeit.com:8080


Then run:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

[Full instructions on https://brew.sh/](https://brew.sh/)

### 2. Install dependencies

Python 3, textract dependencies, pip et virtualenv:

    brew install python3
    brew install caskroom/cask/brew-cask
    brew cask install xquartz
    brew install poppler antiword unrtf tesseract swig
    pip install virtualenv

### 3. Clone the project

    git clone git@github.com:wellcometrust/wsf-web-scrapper.git
    cd wsf-web-scrapper

### 4. Creating a virtualenv with our dependencies

Creating and activating a virtualenv:

    virtualenv env -p python3
    source env/bin/activate

Textract and Scrappy:

    pip install scrapy textract pybloom
    Or alternatively install from requirements
    pip install -r requirements.txt


## On Linux (Ubuntu/Debian)
### 1. Install dependencies

First, If you're on Wellcome wifi, you may want to setup your proxies:

    $ export HTTP_PROXY=webcache.wellcomeit.com:8080
    $ export HTTPS_PROXY=webcache.wellcomeit.com:8080

Python 3, textract dependencies, pip et virtualenv:

    sudo apt-get install python-dev libxml2-dev libxslt1-dev antiword unrtf poppler-utils pstotext tesseract-ocr flac ffmpeg lame libmad0 libsox-fmt-mp3 sox libjpeg-dev swig python-virtualenv python-pip
    pip install virtualenv

### 2. Clone the project

    git clone git@github.com:wellcometrust/wsf-web-scrapper.git
    cd wsf-web-scrapper

### 3. Creating a virtualenv with our dependencies

Creating and activating a virtualenv:

    virtualenv env -p python3
    source env/bin/activate

Textract and Scrappy:

    pip install scrapy textract pybloom
    Or alternatively install from requirements
    pip install -r requirements.txt


### More details about Scrapy and Textract installation can be found here:
* [Scrapy](https://docs.scrapy.org/en/latest/intro/install.html)
* [Textract](http://textract.readthedocs.io/en/stable/installation.html)
