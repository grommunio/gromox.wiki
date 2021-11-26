C Application interfaces
========================
The meaning of the narrow string characters is dependent on the current locale; this can be a single-byte encoding (e.g. cp1252), multi-byte fixed-width encoding, or a multi-byte variable-width encoding (e.g. UTF-8). The meaning of the wide string characters is platform-dependent.

In the Windows C libraries and interfaces, the ``wchar_t`` type represents UTF-16LE. Regarding ``struct SPropValue`` and functions like ``IMessage::GetProps``, ``IMessage::SetProps``, the ``PT_STRING8`` property type indicates a narrow string and ``PT_UNICODE`` indicates a wide string. Similar applies to multi-value properties (``PT_MV_STRING8``, ``PT_MV_UNICODE``).

In the KGWC C++ implementation (_mapi4linux_), ``struct SPropValue`` etc. behave similarly. On Linux-glibc, ``wchar_t`` represents UTF-32. This encoding difference compared to Windows has little consequence, if any. In both instances, a C statement such as ``someprop.Value.lpszW = L"foo";`` is valid.

Gromox has no MSMAPI/COM-like application interface. The application interface that it does have however, uses UTF-8 encoding throughout, for both PT_STRING8 and PT_UNICODE tags.


PHP application interfaces
==========================
In the KGWC Z-MAPI PHP environment, ``PT_UNICODE`` goes wholly unused. The PHP interpreter only knows narrow strings and they (for all I care to look) are encoded as UTF-8, so that's that. Property tags and property values on objects are converted by the php_mapi module so that they appear as PT_STRING8 and narrow multibyte UTF-8 strings, respectively, in PHP code (cf. function ``PropTagToPHPTag``, ...). There is no provision for reverse action; what PHP gives as PT_STRING8 to php_mapi is left as-is at the C++ level because, as mentioned above, PT_STRING8 can be a multi-byte encoding. In fact, php_mapi features inconsistent handling of PT_UNICODE; in e.g. ``PHPArraytoSRestriction``, PT_UNICODE properties are outright rejected, while ``PHPArraytoPropValueArray`` silently ignores PT_UNICODE and silently accepts PT_MV_UNICODE — complete with uncanny behavior.

In the Gromox Z-MAPI PHP environment, ``PT_UNICODE`` is equally unused for the same reason surrounding the PHP interpreter. Proptag conversion does happen _both_ ways in this implementation however, i.e. what PHP gives as PT_STRING8 to php_mapi is retyped to PT_UNICODE (cf. ``proptag_to_phptag`` and ``phptag_to_proptag``).


Network protocols
=================
The Exchange protocols OXNSPI and OXCROPS transfer wide strings as UTF-16LE. The protocols specify that both PT_STRING8 and PT_UNICODE can be transferred, however, in practice, the emsmdb.dll connector modifies proptags during upload (e.g. ``SetProps``) and transmits only PT_UNICODE-typed strings in modern systems.

The KGWC SOAP protocol transfers strings as UTF-8 (cf. ``CopyMAPIPropValToSOAPPropVal``), so character set conversion may happen on the client side in the connector (``zarafa6.dll``/``libkcclient.so``). Property tags are not modified when they are sent to the KC server. I think this was done so that PT_STRING8 properties set on an object also read back as PT_STRING8-typed (e.g. ``IMessage::SetProps`` followed by ``IMessage::GetPropList``).

The Gromox EXMDB and MIDB protocols transfer strings as UTF-8. (This follows from the absence of the ``EXT_FLAG_UTF16`` flag when EXT_PULL/EXT_PUSH classes are instantiated.)


Servers
=======
Exchange stores string properties presumably as they come from the network.

KGWC stores string properties as UTF-8 in SQL. Because the network protocol requirements already made the client send UTF-8, there is no conversion work for the server. Property tags are not modified. Overall, it is very common to see Unicode strings and a type of 0x1E (PT_STRING8) in the SQL database. 0x1F (PT_UNICODE) makes a rather seldom appeareance.

Gromox stores string properties as UTF-8 in SQL. Because the network protocol requirements already made the client send UTF-8, there is no conversion work for the server.