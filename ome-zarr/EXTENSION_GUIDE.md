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

## Preliminary questions

### Extension or new RFC?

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

## Roadmap to an extension

Creating an OME-Zarr extension involves the following steps (suggested order):

1. Figure out the new type(s) the extension should define.
2. Mint a globally unique ID for the extension.
3. Decide the data structure of the new type(s).
4. Write schemas to formally describe the type(s).
5. Document the extension and its new type(s).
6. Host the documentation and the schemas on a publicly available web server.

For (1), refer to the [previous section](#preliminary-questions).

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

## Designing and formalizing the types

(This corresponds to steps 3 and 4 in the
[suggested roadmap](#roadmap-to-an-extension).)

You should keep in mind a few things when designing your custom type(s).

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
