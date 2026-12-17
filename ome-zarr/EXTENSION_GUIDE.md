How to design an OME-Zarr extension
===================================

This document is intended as a guide for people willing to extend the
[OME-Zarr specification](https://ngff.openmicroscopy.org/specifications/index.html)
using the extension mechanism proposed by
[RFC 8](https://ngff.openmicroscopy.org/rfc/8/index.html).

Of note, this guide is based on the
[latest development version](https://github.com/ome/ngff-rfc8-revisions/blob/main/upstream/rfc8.md)
of the aforementioned RFC 8. At the time of this writing (mid-December 2026),
this version (called “RFC 8v3”) has not yeen been integrated into the main
OME-Zarr website.

## Preliminary question: Extension or new RFC?

> “I have an idea about an improvement to OME-Zarr; should I create an extension
> or propose a new RFC?”

It depends on (1) what you want to do exactly and (2) when you want to do it
(especially: before or after the release of version 1.0 of the specification).

OME-Zarr extensions allow you to do only _one_ thing: defining new _types_ of
objects, that can be used at some well-defined _extension points_. Anything else
than that cannot be achieved using an extension, and will have to be proposed as
an amendment to the specification using the normal RFC pathway. (However,
defining new types is actually quite a powerful mechanism that should already
allow you to do a lot of things, especially when taking the concept of _traits_
into account.)

Furthermore, after OME-Zarr 1.0 will have been released, you should be mindful
that the specification aims to be both _backward-compatible_ and
_forward-compatible_ between its minor versions – see
[RFC 13](https://ngff.openmicroscopy.org/rfc/13/index.html) for details. This
aim will necessarily constrain how the specification can be amended after
version 1.0, even when using the RFC pathway: amendments that would break
compatibility will be strongly discouraged, as they would require a new _major_
version of the specification – something the authors of the specification would
rather avoid unless there is a strong need for it.

If what you want to do can be done by introducing new types, then you have in
effect the choice of doing it either via an extension, or via a RFC.

## Roadmap to an extension

Creating an OME-Zarr extension involves the following steps (suggested order):

1. Figure out the new type(s) the extension should define.
2. Mint a globally unique ID for the extension.
3. Decide the data structure of the new type(s).
4. Write schemas to formally describe the type(s).
5. Document the extension.
6. Host the documentation and the schemas on a publicly available web server.
7. Preparing the extension manifest.

The rest of this document will address those steps.

## Figuring out the type(s) the extension needs to define

### What kind of types can be added by an extension?

Ultimately you will need to consult the final version of the specification, but
for the time being, with the current version of RFC 8, an extension can define:

- new types of “locator steps”;
- new types of “coordinate transformations”;
- new types of “axes”;
- new types of “nodes”;
- and new types of “traits”.

Which kind of new type your extension will need to define will depend on what
you are trying to do.

Locator steps, coordinate transformations, and axes are the easiest ones to
consider. If you have already found yourself looking at the list of available
coordinate transformations (as defined in the current version of the spec), and
thinking “hum, none of those do what I need”, that’s a strong sign that you need
a new type of coordinate transformations. Ditto for locator steps and axes.

Nodes are basically the fundamental brick of the new OME-Zarr architecture
introduced by RFC 8. Two of the most important objects in “post-RFC-8” OME-Zarr,
collections and multiscales, are nodes:

- a `collection` node is essentially a container for other nodes;
- a `multiscale` node is essentially an individual image.

New node types defined by your extension may allow you to introduce a completely
new kind of data, or a completely new way to represent an image.

Lastly, traits are used to add arbitrary metadata, either to the OME-Zarr
envelope (the top-level object, directly under the `ome` key in a `zarr.json`
file), or to a node of any kind (`collection`, `multiscale`, or any other type
defined in either future revisions of the specification or in other extensions).

### Do I need a custom trait or a custom node type?

Rule of thumb: When in doubt, use a custom trait.

Defining a custom type of node gives you a lot of power and flexibility (it’s
your node type, you decide everything about what’s going in there), but comes at
the price of reduced interoperability: an implementation that does not
explicitly support your extension will know nothing about your custom node type,
and will not know what to do with it.

Using a custom trait carried by a standard type of node will not prevent the
node from being recognised for what it is (e.g. a `multiscale` or a
`collection`) even by an implementation that knows nothing about your trait
(that implementation will simply ignore – but preserve! – the unknown trait, and
treat the rest of the node normally).

That does not mean you should never create a custom type of node: valid reasons
to do so include, as mentioned above, representing a new kind of data (maybe
something that is not even an image, but that you still want to represent in
OME-Zarr alongside actual images) or representing images in a way that is
completely different from what `multiscale` is doing. Just be careful not to do
it whenever a custom trait would do what you need just as well.

## Minting the extension ID

This should be done early on since the extension ID will be an intrinsic part of
the name of any type defined by the extension.

As stated in RFC 8, we strongly recommend that the extension ID should be a
**URI**. You are free to use any URI scheme you want, as long as you follow the
rules intended to ensure uniqueness of in whichever scheme you choose. For
example, if you use a DNS-based scheme (e.g. `http:` or `https:`), you should
only mint an ID based on a domain name that you control; if you use the
`urn:oid:` scheme, you should only mint an ID in an arc under an OID that has
been allocated to you (or your organisation). Do _not_ use namespaces explicitly
reserved for “documentation” or “experimental” purposes, such as
`http://example.com/` or `urn:oid:2.999`.

Even if you use a URI scheme that is resolvable (e.g. `https:`), the extension
ID does _not_ have to resolve to anything. In particular, it does _not_ need to
point to the web server that is hosting the documentation and/or the schemas for
the extension – the extension manifest has explicit fields to provide links to
the documentation and the schemas, the extension ID is not a substitute for
those, even when it happens to be a resolvable URL.

So if you have control over the `incenp.org` domain for example (you don’t,
because the author of those lines already has), it’s perfectly fine to mint
OME-Zarr extension IDs under a `https://ome.incenp.org/` namespace, even without
updating the `incenp.org` DNS zone to explicitly declare the `ome` subdomain.

There is a URI scheme for DOIs (`doi:`), so if you have (or can obtain) a DOI,
that’s an option as well. For example, you could reserve a DOI from
[Zenodo](https://zenodo.org/), upload the schemas and the documentation for your
extension to it once they are ready, and use the DOI as the ID for your
extension.

Can’t be bothered to deal with namespace concerns? Generate a UUID and embed it
into a `urn:uuid:` URI.

## Designing the types

### Respect the extension point’s interface

You have a lot of freedom when designing your custom type (it’s your type after
all), but it must follow the interface of the extension point where it is
intended to be used. That is, a custom type of node must follow the `Node`
interface, a custom type of coordinate transformation must follow the
`Coordinate Transformation` interface, etc.

“Following an interface” means that the custom type must have, at least, the
same fields as the interface, with the same requirement levels. For example, a
custom type of node must have the same `type`, `id`, `name`, and `traits` fields
as the `Node` interface, with `type` and `id` being required. The custom type
may of course have other fields as needed for its specific purpose but it cannot
remove any field from its corresponding interface.

### Design your extension as if it were a part of the specification

Regardless of whether you intend to submit your extension as a candidate for
promotion into the specification, you should design it as if it were an integral
part of the specification.

This includes reasonably “minor” details such as ensuring you follow the casing
convention proposed by RFC 15 (essentially, all field names should be in
`snake_case`), and much more important considerations such as sharing the same
concerns about interoperability across versions as the rest of the spec (as per
RFC 13).

This also includes reusing types from the specification whenever possible,
rather than “reinventing the wheel”. For example, if you need, somewhere in one
of your custom types, to reference another node anywhere in the fileset, you
should use a Locator object (as defined by RFC 8) rather than coming up with an
independent way of addressing nodes.

### Custom types can be arbitrarily complex

Depending on what your extension is intended to do, its custom type(s) can be as
simple as having just one or two fields (beyond the fields “inherited” from its
interface), or as complex as having dozens or hundreds of fields (though if it
does have _hundreds_ of fields, you should probably question your design).

Nesting of objects is perfectly fine (and in fact recommended if your data is
complex). That is, not all your extension’s data need to live _directly_ under
your extension’s custom type. You can break down your data in as many smaller
objects as you need, as long as all those objects are ultimately attached to
your custom type.

### Extensions can be extensible themselves

An extension can define its own extension points. If you have a complex data
structure with nested objects, any of the nested object can (but does not _have_
to – it’s your decision) be an extension point, allowing other extensions (or
future versions of your own extension) to add more object types that can be used
at that point.

If you want to allow any extension to add arbitrary data to one of your objects,
make that object accept a `traits` field.

## Formalizing the description of types

All OME-Zarr extensions are required to come up with at least one formal schema
that describes the extension’s custom type(s) in a machine-readable way.
Currently, the specification allows [LinkML schemas](https://linkml.io/) and
[JSON Schemas](https://json-schema.org/).

We recommend that extensions be described primarily with a LinkML schema, since
LinkML schemas

- are more readable;
- allow to express relationships between objects that can’t easily be expressed
  with JSON Schemas;
- can be used as source to generate JSON Schemas.

> Full disclosure: the author of those lines is a contributor to the LinkML
> project.

## Documenting the extension

The documentation of the extension should be primarily addressed to developers
– the developers who will have to implement explicit support for your extension
into their OME-Zarr libraries or applications. Essentially, the documentation
should read as a fragment of the OME-Zarr specification itself.

Depending on the scope and complexity of the extension, it can be as simple as a
small Markdown-formatted README or as complex as a DocBook document of 100
pages. In any case, it should explain every type defined by the extension,
including what is the expected data structure, what are the possible values for
every field, what are the extension points (if any), etc. For a _trait_ type, it
should also indicate, if needed, on which kind of objects (e.g. OME-Zarr
envelope or node) the trait should be used.

## Publishing the extension’s documentation and schema(s)

Once the [documentation](#documenting-the-extension) and the
[schema(s)](#formalizing-the-description-of-types) are ready, they must be made
publicly available somewhere on the Internet.

_Where_ they are hosted does not really matter (as long as they are accessible),
but you should keep in mind that they should remain available for as long as
possible, because links in the extension manifest of an OME-Zarr fileset will
exist for as long as the fileset itself exists – anyone reading that fileset,
possibly 10 years after it was initially created, might need to access the
documentation and/or the schema(s).

Therefore, the files should be hosted in such a way that their URLs are stable
for as long as possible, following the principles that
[“Cool URIs don’t change”](https://www.w3.org/Provider/Style/URI). We recognise
that sometimes, moving the hosting from one place to another, in a way that
won’t necessarily allow for HTTP redirections to be put in place, will be
necessary, but such moves should be avoided as much as possible.

## Preparing the extension manifest

The last step is to make sure that potential implementers of your extension have
all the informations they need to fill the extension manifest. At this point,
you should already have the [extension ID](#minting-the-extension-id) and the
[links](#publishing-the-extensions-documentation-and-schemas) to the
[documentation](#documenting-the-extension) and the
[schema(s)](#formalizing-the-description-of-types).

You still need:

- a human-readable name and description for your extension;
- a version number;
- to decide whether your extension is `important` or not.

There are no specific requirements regarding the version number, which can be of
any form (e.g. `X.Y`, date-based, etc.). There is also no prescribed meaning to
a version number (e.g., when to bump the “minor” version number and when to bump
the “major” version, if you use a `major.minor` scheme).

We do strongly recommend to follow a versioning policy similar to the one used
by OME-Zarr itself (see RFC 13), in that a new “minor” version of your extension
should not introduce any breaking change compared to any previous “minor”
version from the same major branch. Furthermore, any new “major” version (a
version that does introduce breaking changes) should have a distinct extension
ID (making the new major version _de facto_ a new extension).

Whatever versioning policy you use, it should be clearly announced in the
extension’s documentation, so that implementers know what to expect (again,
similarly to what OME-Zarr itself does).

As for the `important` flag, its effect (if you set it to `true`) will be to
mandate an OME-Zarr reader that does not explicitly support your extension to
emit a warning upon reading an OME-Zarr fileset in which your extension is used,
so that users are aware that an “important” extension is unsupported. Do use
that flag sparingly.
