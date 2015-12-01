## What's the purpose of your library? Why I may be interested in using it?

GDXNet provides you the convenient way to interact with network via different protocols such as REST, sockets and web-sockets through common interface via special adapters. You can organize your application's network core with similar structure such as if you use only one of these protocols.

Also, all your interaction will be wrapped into special classes which will ease network data management.

## Are there any dependencies in GDXNet?

Yes, GDXNet uses concrete open-source libraries to manage interaction with specific transport protocols.
- REST protocol transport layer uses [AFNetworking](https://github.com/AFNetworking/AFNetworking) library.

## What protocols are supported for now?

For now GDXNet supports only REST protocol.

## What are your nearest future plans?

- Automatic requests repeating options (common for all protocols).
- Supporting sockets.

## What's with the "GDX" prefix?

The "GDX" in GDXNet stands for "Gedonix", which is the domain name of [my site](http://gedonix.com).

Using GDX is also a nod to the "NS" prefix used in Apple's Foundation framework, which harkens back to its [NeXTSTEP](http://en.wikipedia.org/wiki/NeXTSTEP) roots.