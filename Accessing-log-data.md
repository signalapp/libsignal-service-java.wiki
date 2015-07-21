To help in debugging an application using libtextsecure-java, debug logs can be recorded.
The logs are automatically sent to a logger that needs to be registered beforehand. Register your logger by using `org.whispersystems.libaxolotl.logging.AxolotlLoggerProvider.setProvider(AxolotlLogger provider)`.

The following example logs all debug data to STDERR:

```
AxolotlLoggerProvider.setProvider(new AxolotlLogger() {
    @Override
        public void log(int priority, String tag, String message) {
        System.err.println("Priority "+priority + ": [" + tag + "] " + message);
    }
});
```