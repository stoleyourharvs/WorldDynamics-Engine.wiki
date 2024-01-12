**WorldDynamics Engine** is an improvement from Towny-Politics, a now deprecated and archived old project from me. Towny-Politics used a class called GovernmentManager, this was forked into WDE and is seen in **some** versions such as pre-releases and old betas of WDE. In newer versions, you'll see NationManager, the structure that these classes produce for files are different, and they are not in any way cross-compatible.

**government.yml**
```yaml
Government:
   Example_Nation: MONARCHY
```
**nation.yml**
```yaml
nations:
   Example_Nation:
      Example_Property_1: EXAMPLE1
      Example_Property_2: EXAMPLE2
      Example_Property_3: EXAMPLE3
      Example_Property_4: EXAMPLE4
```

Below are comparisons on how you use both of them, don't get them confused, the GovernmentManager is obsolete and legacy, and may not even be available in the version you are using. **ALWAYS** use NationManager unless you're making for backwards compatibility.

### GovernmentManager (Deprecated)
```java
// Example usage of GovernmentManager (now deprecated)

GovernmentManager governmentManager = new GovernmentManager(plugin); // 'plugin' is your main plugin instance

// Set the government type for a nation
String nationName = "ExampleNation";
GovernmentType newGovernmentType = GovernmentType.DEMOCRACY;
governmentManager.setGovernment(nationName, newGovernmentType);

// Save the changes
governmentManager.saveGovernments();

// Retrieve and print the government type
GovernmentType currentType = governmentManager.getGovernment(nationName);
System.out.println("Current government type of " + nationName + " is: " + currentType.name());
```

### NationManager
```java
// Example usage of NationManager, which replaces GovernmentManager

NationManager nationManager = new NationManager(plugin); // 'plugin' is your main plugin instance

// Set the government type for a nation using NationManager
String nationName = "ExampleNation";
GovernmentType newGovernmentType = GovernmentType.DEMOCRACY;
NationProperties properties = nationManager.getNationProperties(nationName);
if (properties == null) {
    properties = new NationProperties(newGovernmentType); // Assuming a constructor that sets the government type
} else {
    properties.setGovernmentType(newGovernmentType);
}
nationManager.setNationProperties(nationName, properties);

// Save the changes
nationManager.saveNations();

// Retrieve and print the government type using NationManager
NationProperties currentProperties = nationManager.getNationProperties(nationName);
if (currentProperties != null) {
    GovernmentType currentType = currentProperties.getGovernmentType();
    System.out.println("Current government type of " + nationName + " using NationManager is: " + currentType.name());
} else {
    System.out.println("Nation not found or no properties set.");
}
```
