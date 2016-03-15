This page describes the details of the JSON format used to describe Pttn configurations.

# Overview
The Pttn JSON format is used to describe an object graph which the Pttn container should build by loading and parsing the configuration. It does this by using each object in the JSON as a description of a component that should be built and inserted into the runtime object graph. Each property of of the JSON object (with the exception of _reserved words_) should map to a property of the same name on the component object. Property values may be simple primitive values (booleans, numbers, strings); or may be other component objects; or may be collections (maps or arrays) of values.

# Reserved words
A small number of reserved words are used to indicate special values used by the Pttn container to build the object graph. An asterisk `*` at the start of a property name is used to indicate a reserved word.

The following sections describe the currently supported reserved words.

## *type
This indicates the type of component that the container should instantiate when building an object from a configuration. Types are common names that can be used cross-platform. The container must be configured with mappings from type names to platform specific classnames.

## *ios- and *and- prefixes
These prefixes are used to indicate properties which should only be interpreted by a container which is running on a specific platform (i.e. `*ios-` prefixed properties should only be interpreted by a container running on iOS). This provides a mechanism for mapping property values in a platform specific way. When the container handles such a property, it first strips the platform prefix from the name before attempt to map the remainder of the name; e.g. a property named `*ios-color` will be mapped to a property named `color`, but only on iOS systems.

## *ios-class
This specifies the name of an Objective-C class which should be instantiated when building an object. It is provided as a platform-specific alternative to the `*type` property, and is used in preference to `*type`, when both are present.

(Note that the Android equivalent is `*and-class`. It is possible to use both class reserved names on the same configuration, and each will be used as appropriate on each platform).

## *factory
This is used to specify a factory object which should be used to instantiate and configure the required object.

## *extends
This allows a full object configuration to be described as an extension of a base configuration. This means that, given two JSON objects `A` and `B`, representing two configurations, then the operation `A <= B` (_B extends A_) derives a new configuration `C'` by copying all of the properties on `B` over the properties defined on `A`.

For example, if configuration `A` is an object `{ a: 1, b: 2 }`; and `B` is an object `{ b: 'b', c: 'c' }` then `A <= B` gives a final configuration `{ a: 1, b: 'b', c: 'c' }`. Note that the operation overwrites any properties in `A` that are also defined in `B`, but preserves values only defined in one or the other object. Note that the operation only performs a top-level merge of the two objects, i.e. it doesn't attempt to merge nested object values.

The configuration extension mechanism also supports _configuration parameters_. Properties can be defined in the parent configuration using parameter values; the values for these parameters can then be defined in the child configuration. See below for more details.

## *mixin
If `*extends` is thought of as describing a vertical parent/child relationship between two configuration objects, then `*mixin` is a horizontal version of the same operation. It is used to describe an object whose properties should be copied over (or _mixed-in_ with) the client object.

## *config
The `*config` name is a synonym for `*mixin`.

# Value modifier prefixes
Pttn configurations supports a small number of value prefixes which are used at the very start of a value string to modify the interpretation of the rest of the value.

## $ (parameter references)
Used to indicate that the rest of the value should be interpreted as a reference to a named configuration parameter (see below).

## ? (templates)
Indicates that the rest of the value is a string template which should be evaluated to yield the property value (see below).

## @ (URI references)
Indicates that the remained of the value is an internal URI reference to the property value.

## # (hash references)
Used to reference after portion of the JSON configuration file. The remainder of the value is interpreted as a JSON key path to the required value. For example, a hash reference `"#a.b.c"` will be try to resolve the key path `a.b.c` from the root of the JSON document which the current configuration has been loaded from.

## \` (backtick escape)
The `` ` `` character is used at the start of a string value to disable interpretation of any of the value modifiers described above, so is useful if the actual property value begins with one of the modifier prefixes described above.

# Value templates
Property values prefixed with `?` are interpreted as a string template. The template format is a very basic format that uses curly braces `{ }` to demarcate value placeholders, for example `"?Put value {here}"`. (Note that the template format does not support conditionals, loops or other structures).

Template placeholder values are taken from the configuration parameters, described in the next section. This means that the property values `"?{parameter}"` and `"$parameter"` are equivalent.

# Configuration parameters
A powerful feature of Pttn configurations is the ability to parameterize a configuration; that is, the ability to define configuration values using parameters that are provided by another configuration. The purpose of this feature is to allow commonly used configuration patterns to be easily captured and reused by varying the parameter values in specific use cases.

A parameterized configuration value is defined by mapping a configuration property to a string with the `$` prefix. So for example, the property configuration `"title": "$ScreenTitle"` resolves to the value of the `$ScreenTitle` parameter when the configuration is loaded. Note that parameters can be mapped to any possible configuration value, and are not confined to simple or string values. This means that it is possible to insert whole object sub-graphs as property values using parameters. Property values can be inserted at any point in a configuration, and are not confined to top-level property values.

Configuration parameters are provided by child configurations which use the `*extends` reserve name to extend the parameterized configuration. The parameter values are specified in the child configuration by using parameter names with a `$` prefix. When the extend operation is applied to the pair of configurations, andy top-level property names in the child configuration with the `$` prefix are removed from the child configuration and are used to populate any property values mapped to the same property name in the parent configuration.

This can be more clearly understood from the following example.

A parameterized configuration is defined for a standard webview:
```json
    "StandardWebView": {
      "*type":    "WebView",
      "title":    "$Title",
      "content":  "$Content"
    }
```
This configuration contains two parameters, `$Title` and `$Content`. These parameter values can be provided in a child configuration which extends the _StandardWebView_:
```json
    "HelpView": {
      "*extends":  "#StandardWebView",
      "$Title":    "Help",
      "$Content":  "@app:help.html"
    }
```
