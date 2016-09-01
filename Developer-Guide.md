# Work on the sources files from github
* To do it, clone the repository locally
* Then work on it


# Test your code
We use two ways to test our application  
## Using Unit Test with PHP Unit  
To use PHPUnit, you need to download it. The easyiest way is to use command line  
`wget https://phar.phpunit.de/phpunit.phar`  
`chmod +x phpunit.phar`  
`mv phpunit.phar /usr/local/bin/phpunit`  
Then you need the dependency PHPUnit_Story. tO add it with pear :   
`sudo ./pear install phpunit/PHPUnit_Story`  
Then you can launch a test with a command line  

## Test with composer then ant  
ebiobanques use composer as dependency manager and ant to build tests   
so first you need to get the dependencies  
`composer update`  
then you need to launch the test build  
`ant phpunit`  
  
That's all  

      
* If it's ok, you commit your files, then push them on the server