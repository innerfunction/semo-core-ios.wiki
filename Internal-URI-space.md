# Internal URI space

## Overview

## Concepts

### URIs
A URI is simply a string used to reference or identify a value or resource. In PTRN, all internal URIs conform to the compound URI format described below. They are called _internal URIs_ because the values to which they refer are resolved internally of the system, as opposed to e.g. an HTTP URL, which must be resolved externally, over the network.

### Resources
A thing a URI identifies or refers to is called a _resource_. PTRN provides a standard Resource object type which can be used to wrap the underlying data being referenced, and provides methods for accessing standard representations of that data; however, most URIs resolve to the bare data value.

## Compound URIs
PTRN uses a compound URI format to describe internal URIs. This format allows URIs to be nested within other URIs, in order to provide references to URI parameter values. (The format is a variation of the compound URI format originally described by [1060 Research Limited](http://docs.1060.org/docs/1.1.1/docxter/doc_guide_compoundURI.html)).

The general format of a compound URI is:
>scheme:name#fragment+parameter1=simple_value+parameter2@uri_value

Where each of these parts are the following:
* **scheme**: The name of the URI scheme to use to dereference the remainder of the URI. Scheme handlers for each scheme name are registered with the PTRN container before the configuration is loaded.
* **name**: The main name of the resource being referenced. (Note that in the standard URI format, this part is normally referred to as the _path_; and in file based internal URI schemes, the URI name is indeed a file path).
* **fragment**: This is an optional identifier suffix appearing after the URI name. It's interpretation is heavily dependent on the URI scheme in scope, and many scheme's don't make use of fragment identifiers.
* _parameters_: An optional list of URI parameters. Each parameter is composed of a name/value pair, and separated from the preceding URI portion using a + symbol. There are two types of parameter mappings:
  * _simple_: These take the form of _name=value_ (i.e the 'equal' symbol is used as the name/value separator). In this case, the parameter value is interpreted as the literal value.
  * _uri_: These take the form of _name@value_ (i.e. the 'at' symbol is used as the pair separator). In this case, the parameter value is interpreted as a URI which should be dereferenced to yield the actual parameter value.

### Nesting
If a compound URI contains parameter values which themselves are URIs with parameters, then it can become ambiguous about where a nested URI parameter list ends and the surrounding URI parameter list continues. For example, in the following URI...
> uri:outer+p1@uri:inner+p2=other+p3=thing

...it's not clear whether _p2_ and _p3_ belong to _uri:inner_ or _uri:outer_. In fact, in such a case the URI parser will assign all trailing parameters to the inner-most URI, but this isn't always what is desired. To solve this problem and to make URIs less ambiguous, the URI format allows URI parameter values to be wrapped in square brackets so that the beginning and end of the parameter's value URI is clearly demarcated; so for example, the URI above can be rewritten as...
> uri:outer+p1@[uri:inner+p2=other]+p3=thing

...and it can be clearly seen now that _p2_ belongs to _uri:inner_, whilst _p3_ belongs to _uri:outer_.

## Schemes
Each URI scheme provides a different mechanism for resolving resource values from a URI string. Core PTRN provides a small number of standard schemes. The PTRN app container provides a number of additional schemes, which are described in the app container documentation.

### Standard schemes
The standard core URI schemes are described below.

#### s:
The _s:_ scheme stands for _string_ scheme, and is one of the simplest schemes possible. The scheme simply returns the _name_ portion of a URI as the URI value, e.g.:
> s:abc => "abc"

The scheme also supports more complex behaviour, allowing the URI name to define a string template whose placeholder values are populated from the URI parameter values. For example (note that URI character escaping is removed for legibility):
> s:{abbr}day+abbr=sun => "sunday"

#### app:
The _app:_ scheme is what is called a _file based_ scheme as it used to reference the contents of a file. In this case, the app: scheme allows any files packaged with the app to be accessed. The scheme interprets the URI name as the path to a file on the app's filesystem.

#### local:
This scheme allows values within the app's local storage (i.e. user defaults on iOS) to be referenced by name.

