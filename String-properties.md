Application interfaces
======================
The meaning of the narrow string characters is dependent on the current locale; this can be a single-byte encoding (e.g. cp1252), multi-byte fixed-width encoding, or a multi-byte variable-width encoding (e.g. UTF-8). The meaning of the wide string characters is platform-dependent.

In the Windows C libraries and interfaces, the ``wchar_t`` type represents UTF-16LE. Regarding ``struct SPropValue`` and functions like ``IMessage::GetProps``, ``IMessage::SetProps``, the ``PT_STRING8`` property type indicates a narrow string and ``PT_UNICODE`` indicates a wide string. Similar applies to multi-value properties (``PT_MV_STRING8``, ``PT_MV_UNICODE``).

In the KGWC C++ implementation (_mapi4linux_), ``struct SPropValue`` etc. behave similarly. On Linux-glibc, ``wchar_t`` represents UTF-32. This encoding difference compared to Windows has little consequence, if any. In both instances, a C statement such as ``someprop.Value.lpszW = L"foo";`` is valid.

In the Z-MAPI PHP environment, ``PT_UNICODE`` goes wholly unused. The PHP interpreter only knows narrow strings and they (for all I care to look) are encoded as UTF-8, so that's that. Property tags and property values on objects are converted by the php_mapi module so that they appear as PT_STRING8 and narrow multibyte UTF-8 strings, respectively, in PHP code (cf. function ``PropTagToPHPTag``, ...). There is no provision for reverse action; what PHP gives as PT_STRING8 to php_mapi is left as-is at the C++ level because, as mentioned above, PT_STRING8 can be a multi-byte encoding. In fact, php_mapi features inconsistent handling of PT_UNICODE; in e.g. ``PHPArraytoSRestriction``, PT_UNICODE properties are outright rejected, while ``PHPArraytoPropValueArray`` silently ignores PT_UNICODE and silently accepts PT_MV_UNICODE — complete with uncanny behavior.


Network protocols
=================
The Exchange protocols OXNSPI and OXCROPS transfer wide strings as UTF-16LE.

The KGWC SOAP protocol transfers all strings as UTF-8 (cf. ``CopyMAPIPropValToSOAPPropVal``). Property tags are not modified as they are sent to the KC server. I think this was done so that PT_STRING8 properties set on an object also read back as PT_STRING8-typed (e.g. ``IMessage::SetProps`` followed by ``IMessage::GetPropList``).
