The system under test - https://www.demoblaze.com

***

To run the test:
1. Download required web drivers
2. Specify path to the folder with webdrivers in Path environment variable
3. Perform `mvn clean -Dbrowser=<browser_name> test` (chrome or firefox)
4. To generate report: `allure serve target/allure-results`
