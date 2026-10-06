# Features API

The Features API provides an extensible system for storing custom data associated with a `Couple`.

Features are independent components that define their own:

* Identifier
* Value type
* Storage type
* Default value
* Serialization
* Deserialization
* Validation

A feature does not need to modify the `Couple` class or create additional database tables.

---

## Architecture

The feature system is composed of four main components:

```text
Feature<T>
    │
    ▼
FeatureRegistry
    │
    ▼
FeatureManager
    │
    ▼
FeatureRepository
    │
    ▼
Database
```

### `Feature<T>`

Defines the behavior and type of a feature.

### `FeatureRegistry`

Contains all features available to the application.

### `FeatureManager`

Manages feature values for a specific `Couple`.

### `FeatureRepository`

Handles persistence.

Feature implementations should generally only interact with the `Feature` API and should not access the database directly.

---

# Creating a Feature

A feature is created by implementing:

```java
public interface Feature<T> {

    String getId();

    String getType();

    Class<T> getValueType();

    T getDefaultValue();

    String serialize(T value);

    T deserialize(String value);

    default void validate(T value) {
    }

    default T cast(Object value) {
        return getValueType().cast(value);
    }
}
```

The generic parameter `T` represents the Java type of the feature value.

For example:

```java
Feature<Integer>
```

represents an integer feature.

```java
Feature<String>
```

represents a string feature.

---

# Example: Integer Feature

```java
public final class HeartsFeature implements Feature<Integer> {

    @Override
    public String getId() {
        return "hearts";
    }

    @Override
    public String getType() {
        return "INTEGER";
    }

    @Override
    public Class<Integer> getValueType() {
        return Integer.class;
    }

    @Override
    public Integer getDefaultValue() {
        return 0;
    }

    @Override
    public String serialize(Integer value) {
        return value.toString();
    }

    @Override
    public Integer deserialize(String value) {
        return Integer.parseInt(value);
    }

    @Override
    public void validate(Integer value) {
        if (value < 0) {
            throw new IllegalArgumentException(
                    "Hearts cannot be negative"
            );
        }
    }
}
```

This feature stores an integer value and defaults to `0`.

---

# Feature ID

`getId()` returns the unique identifier of the feature.

```java
@Override
public String getId() {
    return "hearts";
}
```

The ID is used by the `FeatureManager`:

```java
couple.features().get("hearts");
```

and is also stored in the database.

## Rules

Feature IDs must:

* be unique;
* remain stable;
* not depend on the Java class name;
* not be changed after the feature has been released.

Changing:

```text
hearts
```

to:

```text
couple_hearts
```

creates what the system considers a different feature.

Existing data will remain under the old ID.

---

# Feature Type

`getType()` defines the logical storage type.

```java
@Override
public String getType() {
    return "INTEGER";
}
```

The type is stored alongside the serialized value.

Common types include:

```text
STRING
INTEGER
LONG
DOUBLE
BOOLEAN
```

Custom types are allowed.

For example:

```text
LOCATION
COLOR
JSON
UUID
```

The type should describe the serialization format rather than the feature's purpose.

For example:

```text
hearts -> INTEGER
```

is preferable to:

```text
hearts -> PLAYER_HEARTS
```

---

# Value Type

`getValueType()` specifies the Java class represented by the feature.

```java
@Override
public Class<Integer> getValueType() {
    return Integer.class;
}
```

This must match the generic type:

```java
Feature<Integer>
```

Therefore:

```java
Feature<Integer>
```

should use:

```java
Integer.class
```

and:

```java
Feature<String>
```

should use:

```java
String.class
```

Do not intentionally return a different class from the generic type.

---

# Default Values

`getDefaultValue()` specifies the value returned when no stored value exists.

Example:

```java
@Override
public Integer getDefaultValue() {
    return 0;
}
```

Then:

```java
int hearts = couple.features().get("hearts");
```

returns:

```text
0
```

even if no `hearts` row exists in the database.

A default value does not automatically create a database entry.

---

# Serialization

All feature values are persisted as strings.

`serialize()` converts the Java value into the database representation.

Example:

```java
@Override
public Integer serialize(Integer value) {
    return value.toString();
}
```

For a string:

```java
@Override
public String serialize(String value) {
    return value;
}
```

For a boolean:

```java
@Override
public String serialize(Boolean value) {
    return value.toString();
}
```

Serialization should be deterministic.

Given the same value, `serialize()` should produce the same representation.

---

# Deserialization

`deserialize()` converts the database representation back into the Java value.

Example:

```java
@Override
public Integer deserialize(String value) {
    return Integer.parseInt(value);
}
```

The serialization and deserialization methods must be compatible.

For example:

```text
Java value
    ↓
serialize()
    ↓
"10"
    ↓
deserialize()
    ↓
Java value
```

The following should generally hold:

```text
deserialize(serialize(value)) == value
```

for valid values.

---

# Validation

Validation is optional.

Override `validate()` when a feature has restrictions.

Example:

```java
@Override
public void validate(Integer value) {
    if (value < 0) {
        throw new IllegalArgumentException(
                "Hearts cannot be negative"
        );
    }
}
```

Validation is executed by `FeatureManager` before persistence.

Do not perform database operations inside `validate()`.

Validation should only validate the value.

---

# Creating a String Feature

A simple string feature:

```java
public final class SurnameFeature implements Feature<String> {

    @Override
    public String getId() {
        return "surname";
    }

    @Override
    public String getType() {
        return "STRING";
    }

    @Override
    public Class<String> getValueType() {
        return String.class;
    }

    @Override
    public String getDefaultValue() {
        return null;
    }

    @Override
    public String serialize(String value) {
        return value;
    }

    @Override
    public String deserialize(String value) {
        return value;
    }
}
```

Usage:

```java
couple.features().set("surname", "Silva");

String surname = couple.features().get("surname");
```

---

# Creating a Boolean Feature

```java
public final class EnabledFeature implements Feature<Boolean> {

    @Override
    public String getId() {
        return "enabled";
    }

    @Override
    public String getType() {
        return "BOOLEAN";
    }

    @Override
    public Class<Boolean> getValueType() {
        return Boolean.class;
    }

    @Override
    public Boolean getDefaultValue() {
        return false;
    }

    @Override
    public String serialize(Boolean value) {
        return value.toString();
    }

    @Override
    public Boolean deserialize(String value) {
        return Boolean.parseBoolean(value);
    }
}
```

Usage:

```java
couple.features().set("enabled", true);

boolean enabled = couple.features().get("enabled");
```

---

# Creating a Custom Value Type

Features are not limited to primitive wrapper types.

For example:

```java
public record CoupleColor(int red, int green, int blue) {
}
```

A feature can use it:

```java
public final class ColorFeature implements Feature<CoupleColor> {

    @Override
    public String getId() {
        return "color";
    }

    @Override
    public String getType() {
        return "COLOR";
    }

    @Override
    public Class<CoupleColor> getValueType() {
        return CoupleColor.class;
    }

    @Override
    public CoupleColor getDefaultValue() {
        return new CoupleColor(255, 255, 255);
    }

    @Override
    public String serialize(CoupleColor value) {
        return value.red()
                + "," + value.green()
                + "," + value.blue();
    }

    @Override
    public CoupleColor deserialize(String value) {
        String[] parts = value.split(",");

        return new CoupleColor(
                Integer.parseInt(parts[0]),
                Integer.parseInt(parts[1]),
                Integer.parseInt(parts[2])
        );
    }
}
```

The storage format is completely controlled by the feature.

---

# Registering a Feature

Features must be registered in the `FeatureRegistry`.

```java
FeatureRegistry registry = Core.getInstance().getFeatureRegistry();

registry.register(new HeartsFeature());
registry.register(new SurnameFeature());
```

Normally, registration should happen during plugin initialization.

```java
@Override
public void onEnable() {
    featureRegistry.register(new HeartsFeature());
    featureRegistry.register(new SurnameFeature());
}
```

The same registry should be shared by all `Couple` instances.

---

# Duplicate IDs

Two features cannot use the same ID.

This is invalid:

```java
registry.register(new HeartsFeature());
registry.register(new AnotherHeartsFeature());
```

if both return:

```text
hearts
```

The registry will reject the second feature.

---

# Using Features

Features are accessed through the `Couple`.

```java
Couple couple = ...;
```

## Get

```java
Integer hearts = couple.features().get("hearts");
```

## Set

```java
couple.features().set("hearts", 10);
```

## Remove

```java
couple.features().remove("hearts");
```

## Check stored value

```java
if (couple.features().has("hearts")) {
    // The couple has a stored value
}
```

---

# Registered vs Stored

These are two different concepts.

A feature can be registered without having a stored value.

```text
Registry
    │
    └── hearts

Database
    │
    └── no hearts row
```

In this situation:

```java
registry.isRegistered("hearts");
```

returns:

```text
true
```

while:

```java
couple.features().has("hearts");
```

returns:

```text
false
```

However:

```java
couple.features().get("hearts");
```

still returns the feature's default value.

---

# Removing Values

Calling:

```java
couple.features().remove("hearts");
```

removes the stored value.

It does not unregister the feature.

After removal:

```java
couple.features().get("hearts");
```

returns:

```java
new HeartsFeature().getDefaultValue();
```

---

# Loading

When a couple is loaded from the database:

```java
couple.features().load();
```

The manager retrieves all persisted features for that couple.

For each database row:

```text
StoredFeature
      │
      ▼
FeatureRegistry
      │
      ▼
Feature
      │
      ▼
deserialize()
      │
      ▼
Runtime value
```

Unknown feature IDs are ignored.

This allows old feature data to remain in the database without breaking the application.

---

# Database Storage

All features use the same table:

```sql
CREATE TABLE IF NOT EXISTS couples_features (
    couple_id VARCHAR(36) NOT NULL,
    feature TEXT NOT NULL,
    type TEXT NOT NULL,
    value TEXT,
    PRIMARY KEY (couple_id, feature)
);
```

A feature implementation must **not** create its own table unless there is a specific architectural reason to do so.

For normal features, the generic table is sufficient.

Example:

```text
couple_id                             feature     type       value
--------------------------------------------------------------------------------
c8d...                                hearts      INTEGER    10
c8d...                                surname     STRING     Silva
c8d...                                enabled     BOOLEAN    true
```

---

# Persistence Rules

Feature implementations should never directly access:

```java
Connection
PreparedStatement
ResultSet
```

The feature should only be responsible for:

```text
Java value
    ↕
serialization
```

Persistence belongs to:

```text
FeatureRepository
```

This keeps feature implementations independent from SQLite/MySQL.

---

# Database Independence

A feature should not contain database-specific code.

Avoid:

```java
if (database.isMySql()) {
    // SQL
}
```

inside a feature.

Instead:

```text
Feature
   │
   ▼
FeatureManager
   │
   ▼
FeatureRepository
   │
   ├── SQLite
   │
   └── MySQL
```

The feature only knows that its value can be serialized and deserialized.

---

# Asynchronous Persistence

Database operations should not block the Bukkit main thread.

Feature implementations must therefore not perform blocking database operations themselves.

The repository/storage layer is responsible for handling database I/O.

A repository implementation may execute:

```java
Bukkit.getScheduler().runTaskAsynchronously(
        plugin,
        () -> {
            // Database operation
        }
);
```

However, asynchronous behavior must be reflected in the repository API.

If:

```java
features.set("hearts", 10);
```

returns before the database operation completes, callers must not assume that persistence has already finished.

For operations where completion matters, prefer an asynchronous API such as:

```java
CompletableFuture<Void>
```

---

# Cross-Server Synchronization

The database should be treated as the source of truth when multiple Minecraft servers share the same database.

Do not use:

```java
int value = features.get("hearts");
features.set("hearts", value + 1);
```

for operations that can happen concurrently on different servers.

Example:

```text
Server A reads 10
Server B reads 10

Server A writes 11
Server B writes 11
```

One increment is lost.

For atomic operations, the repository should expose an operation that is performed atomically by the database.

For example, an implementation may provide an operation equivalent to:

```text
increment("hearts", 1)
```

rather than:

```text
get("hearts")
set("hearts", oldValue + 1)
```

Redis/pub/sub may be used to propagate changes between servers, but Redis notifications should not be relied upon as the mechanism that guarantees atomicity.

---

# Feature Design Guidelines

When creating a feature, follow these rules.

## 1. Keep the ID stable

Do not change:

```text
hearts
```

to:

```text
heart_count
```

after release unless a migration is intentionally performed.

## 2. Keep serialization compatible

Changing the serialization format can make existing database values impossible to deserialize.

If the format must change, implement a migration or compatibility layer.

## 3. Validate values

If a value has restrictions, enforce them in `validate()`.

```java
@Override
public void validate(Integer value) {
    if (value < 0) {
        throw new IllegalArgumentException();
    }
}
```

## 4. Do not access the database

Features define values.

Repositories handle persistence.

## 5. Do not depend on a specific couple

A feature definition should be reusable by every couple.

Avoid storing couple-specific state inside the feature instance.

Bad:

```java
public class HeartsFeature implements Feature<Integer> {

    private UUID coupleId;
}
```

Good:

```java
public class HeartsFeature implements Feature<Integer> {
}
```

The couple-specific value belongs to `FeatureManager`.

---

# Feature Instances Should Be Stateless

A registered feature is a definition, not a container for a couple's value.

This is important.

There should be one feature definition:

```text
HeartsFeature
```

and many managers:

```text
Couple A → FeatureManager
Couple B → FeatureManager
Couple C → FeatureManager
```

All managers can use the same:

```text
HeartsFeature
```

but each manager has its own value.

```text
HeartsFeature
      │
      ├── Couple A → 10
      ├── Couple B → 25
      └── Couple C → 3
```

Do not store runtime couple data inside the feature definition.

---

# Complete Feature Checklist

Before registering a feature, verify:

* [ ] The feature implements `Feature<T>`.
* [ ] `getId()` returns a unique, stable ID.
* [ ] `getType()` correctly identifies the storage format.
* [ ] `getValueType()` matches `T`.
* [ ] `getDefaultValue()` is appropriate.
* [ ] `serialize()` produces a stable representation.
* [ ] `deserialize()` can read all valid stored values.
* [ ] `validate()` is implemented when necessary.
* [ ] The feature does not contain couple-specific state.
* [ ] The feature does not access the database directly.
* [ ] The feature does not depend on SQLite/MySQL.
* [ ] Existing persisted values remain compatible with the implementation.

---

# Minimal Feature Template

Use this template when creating a new feature:

```java
public final class ExampleFeature implements Feature<ExampleType> {

    @Override
    public String getId() {
        return "example";
    }

    @Override
    public String getType() {
        return "EXAMPLE";
    }

    @Override
    public Class<ExampleType> getValueType() {
        return ExampleType.class;
    }

    @Override
    public ExampleType getDefaultValue() {
        return /* default value */;
    }

    @Override
    public String serialize(ExampleType value) {
        return /* serialized value */;
    }

    @Override
    public ExampleType deserialize(String value) {
        return /* deserialized value */;
    }

    @Override
    public void validate(ExampleType value) {
        // Optional validation
    }
}
```

Register it:

```java
featureRegistry.register(
        new ExampleFeature()
);
```

Use it:

```java
couple.features().set("example", value);

ExampleType value = couple.features().get("example");
```

---

# Summary

A feature is a self-contained definition of a value that can be attached to any `Couple`.

The feature implementation is responsible for:

```text
ID
Type
Java type
Default value
Serialization
Deserialization
Validation
```

The framework is responsible for:

```text
Registry
Runtime values
Couple association
Persistence
Database access
```

The database is responsible for:

```text
Persistent storage
Atomic operations
Cross-server consistency
```

The fundamental rule is:

> **Features define data. FeatureManager manages data. FeatureRepository persists data.**
