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
    pip install virtualenv

### 3. Clone the project

    git clone git@github.com:wellcometrust/wsf-web-scrapper.git
    cd wsf-web-scrapper
    # Switching into the dev branch if set up is for dev purposes
    git checkout dev

### 4. Creating a virtualenv with our dependencies

Creating and activating a virtualenv:

    virtualenv env -p python3
    source env/bin/activate

Textract and Scrappy:

    pip install scrapy pdfminer.six pybloom_live requests
    Or alternatively install from requirements
    pip install -r requirements.txt


## On Linux (Ubuntu/Debian)
### 1. Install dependencies

First, If you're on Wellcome wifi, you may want to setup your proxies:

    $ export HTTP_PROXY=webcache.wellcomeit.com:8080
    $ export HTTPS_PROXY=webcache.wellcomeit.com:8080

Python 3, textract dependencies, pip et virtualenv:

    sudo apt-get install python3 python3-dev gcc python-pip
    pip install virtualenv

### 2. Clone the project

    git clone git@github.com:wellcometrust/wsf-web-scrapper.git
    cd wsf-web-scrapper
    # Switching into the dev branch if set up is for dev purposes
    git checkout dev

### 3. Creating a virtualenv with our dependencies

Creating and activating a virtualenv:

    virtualenv env -p python3
    source env/bin/activate

Textract and Scrappy:

    pip install scrapy pdfminer.six pybloom_live requests
    Or alternatively install from requirements
    pip install -r requirements.txt


### More details about Scrapy and PDFMiner installation can be found here:
* [Scrapy](https://docs.scrapy.org/en/latest/intro/install.html)
* [PDFMiner](https://euske.github.io/pdfminer/)
