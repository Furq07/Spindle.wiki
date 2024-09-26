# Spindle Wiki

Welcome to the Spindle Wiki! This document provides detailed information about using the Spindle library.

## Table of Contents

1. [Configuration Setup](#configuration-setup)
2. [Loading Configurations](#loading-configurations)
3. [Accessing Configuration Values](#accessing-configuration-values)
4. [Working with Nested Structures](#working-with-nested-structures)
5. [Text Component Serialization](#text-component-serialization)
6. [Advanced Usage](#advanced-usage)

## Configuration Setup

To set up your configuration files:

```java
File configFolder = new File("config");
List<String> configNames = Arrays.asList("config.yml", "messages.yml");
Config.setupConfig(configFolder, configNames);
```

## Loading Configurations

To load a configuration file:

```java
Parser parser = Config.load("config.yml");
```

## Accessing Configuration Values

Spindle provides methods to access various types of configuration values:

```java
String value = parser.getString("key");
int number = parser.getInt("number.key");
boolean flag = parser.getBoolean("feature.enabled");
List<Object> items = parser.getList("items");
Map<String, Object> section = parser.getMap("section");
```

You can also provide default values:

```java
String value = parser.getString("key", "default");
int number = parser.getInt("number.key", 0);
boolean flag = parser.getBoolean("feature.enabled", false);
```

## Working with Nested Structures

Spindle supports nested configuration structures. You can access nested values using dot notation:

```java
String nestedValue = parser.getString("parent.child.grandchild");
```

## Text Component Serialization

Spindle integrates with the Adventure API to support text component serialization. You can set the serializer type:

```java
Config.setSerializerType(SerializerType.MINIMESSAGE);
```

Available serializer types are:
- `SerializerType.LEGACY`: Uses legacy color codes (e.g., `&c` for red)
- `SerializerType.MINIMESSAGE`: Uses MiniMessage format
- `SerializerType.NONE`: No serialization, returns raw strings

### Deserializing Strings

You can deserialize strings directly using the static `deserializeString` method:

```java
String deserialized = Parser.deserializeString("&cHello &bWorld");
```

You can also specify a serializer type:

```java
String deserialized = Parser.deserializeString("<red>Hello <blue>World", SerializerType.MINIMESSAGE);
```

## Advanced Usage

### Custom Configuration Loading

You can load configuration data from custom sources:

```java
Map<String, Object> customData = // ... load data from custom source
Parser customParser = new Parser(customData);
```

### Working with Maps

You can get nested maps from your configuration:

```java
Map<String, Object> nestedMap = parser.getNestedMap(parentMap, "nested.key");
```

### Changing Serializer Type

You can change the global serializer type:

```java
Config.setSerializerType(SerializerType.MINIMESSAGE);
```

This will affect all subsequent calls to `getString()` and `deserializeString()` methods.

For more advanced usage and examples, please refer to the source code and JavaDocs.