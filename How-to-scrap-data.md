## If you don't have a functional dev environment

Refer to [How to set up guide](https://github.com/wellcometrust/wsf-web-scrapper/wiki/Set-up-dev-environment)

## If you have your dev environment ready

The project actually have two working spiders:
* who_iris: Search articles and get all documents until the last page
* who_iris_single_page : Get all document of a single research page

### Activate the virtual env and run a spider:

    source env/bin/activate
    scrapy crawl [name]

    (e.g. scrapy crawl who_iris)

### Outputting a .json file:
   
    scrapy crawl [name] -o [file name and path].json

### Changing the settings:
  
    scrapy crawl [name] -s [setting to change]

Examples:

    # Changes Results per page number:
    scrapy crawl who_iris_single_page -s WHO_IRIS_RPP = 1000
