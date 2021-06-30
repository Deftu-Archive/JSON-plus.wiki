```java

import xyz.matthewtgm.json.util.JsonHelper;

public class ValidatorExampleApplication {

    public static ValidatorExampleApplication instance = new ValidatorExampleApplication();

    public void start() {
        System.out.println(JsonHelper.isValidJson("{\"name\": \"Matthew\"}")); // Logs true.
        System.out.println(JsonHelper.isValidJson("name: Matthew")); // Logs false.
    }

    public static void main(String[] args) {
        ValidatorExampleApplication.instance.start();
    }

}

```

The JsonHelper class has a few utilities to make your life easier as the end-user. The JSON validator is one of said utilities. It can be used as shown above.