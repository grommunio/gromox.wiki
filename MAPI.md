MAPI (Messaging API) can have different meanings:

1. The abstract concept of hierarchial organization at a basic level (containers, tables (listings), properties)
1. That plus the general structure of objects used in practice (stores, folders, messages, attachments, and associable properties)
1. Optionally, the profile configuration structure (profiles, providers, services, profile sections, sessions, and associable proprties)
1. That plus the programming API as exposed in C, VB, etc.
1. “MAPI Extensions for HTTP” / “MAPI over HTTP”

Profiles are a client-side organizational concept and generally unknown to the server side.

One core idea of MAPI is that MAPI providers abstract the wire format. As a result, network transmissions normally are not regarded as "MAPI".

Gromox does not offer or use any MAPI implementation in the sense of the programming API. There are no classes like "IMsgStore" and the [function interface documentation](https://docs.microsoft.com/en-us/office/client-developer/outlook/mapi/mapi-interfaces) generally does not apply. Gromox's designated interface is the wire format. This relieves client programs from having to use the bulky Messaging API (and its 30-year old design choices).

MAPI-over-HTTP (aka MAPIHTTP) is a wire format, but it is not in any way "more MAPI" than RPC-over-HTTP (aka RPCH) already was: both MAPIHTTP and RPCH convey OXCROPS, a set of 130 invokable operations that resemble some of the programming API functions.