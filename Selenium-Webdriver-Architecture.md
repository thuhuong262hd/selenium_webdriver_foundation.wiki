Welcome to the selenium_webdriver_foundation wiki!

# Selenium Components
<img width="748" alt="image" src="https://github.com/thuhuong262hd/selenium_webdriver_foundation/assets/22976405/265f3524-9e4d-44d7-a232-cef7a45e1c5e">

1. Selenium IDE: record/ run tool
2. Selenium RC: require coding (deprecated)
3. Selenium Webdriver: an enhanced version of Selenium RC with completely architecture. This tool for automation Web-base application
4. Selenium Grid: is a tool that is used for concurrent of execution testcases on different browsers, machines, OS stimunously


# Selenium Webdriver Architecture
<img width="802" alt="image" src="https://github.com/thuhuong262hd/selenium_webdriver_foundation/assets/22976405/c31b3e97-6bb1-4499-b5ad-0cbcee9384c0">

Selenium Webdriver Architectire is made up of four major components 
<img width="808" alt="image" src="https://github.com/thuhuong262hd/selenium_webdriver_foundation/assets/22976405/19b03dd9-f0ea-4802-9171-4d4eebdb158d">

1. Selenium Client Library 
2. JSON wire protocol over HTTP: is an acronym for JavaScript Object Notation. It is an open standard that provides a transport mechanism for transferring data between client and server on the web. JSON serves as a REST (Representational State Transfer) API that exchanges information between HTTP servers.
3. Browser Drivers 
4. Browsers

# Internal working of Selenium WebDriver

1. A tester writes an automation test script targeting a specific browser driver.
2. When they click the “Run” button, the script is converted to the API format with data in JSON format. 
3. This data is then transferred to a browser driver using JSON Wire protocol over an HTTP network as a RESTful API.
4. The browser driver receives the data and if validation is successful, it communicates those actions to the browser via HTTP.
5. If the validation is rejected, the errors are communicated back to the client.
6. Once the browser initializes, the driver performs the actions one by one, hence performing the testing like a manual tester through automation.
7. The commands are sent through HTTP and the response is received via the same protocol to the driver.
8. Once all the actions are performed, the browser shuts down and the driver communicates the results to the client.
 

