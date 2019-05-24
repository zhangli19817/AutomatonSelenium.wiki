
    public static void main(String[] args){
        System.out.println("start automation testing11");

        System.setProperty("webdriver.gecko.driver","/Users/luffy/Downloads/geckodriver");
        WebDriver driver=new FirefoxDriver();
        driver.get("http://www.qq.com");
        driver.quit();

        System.setProperty("webdriver.chrome.driver","/Users/luffy/Downloads/chromedriver");
        WebDriver driverChrome=new ChromeDriver();
        driverChrome.get("http://www.oracle.com");
        driverChrome.quit();


    }
