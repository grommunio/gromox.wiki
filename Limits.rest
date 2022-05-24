Accounts / Address book:

* 2.1 billion users (2^31-16), ab_tree minid limit
* 536 million domains (2^29-16), ab_tree minid limit
* 536 million groups (2^29-16), ab_tree minid limit
* 536 million AB classes (2^29-16-1), ab_tree minid limit

Mailbox:

* size: 16 exabytes (``PR_MESSAGESIZE_EXTENDED`` range is 2^64, the unit in bytes)
* quota: 4 terabytes (``PR_SENDQUOTA_LIMIT`` range is 2^32, the unit is kilobytes)
* 281 trillion objects (Global Counter range is 2^48)
* 140 trillion changes (2^47-1, due to ``CHANGE_NUMBER_BEGIN``. ~ The CNSET numbers don't share a space with GLOBCNT, so perhaps CHANGE_NUMBER_BEGIN=0 like EXC can be used, raising the limit to 2^48-1.)
* 2000 receive folders, ``MAXIMUM_RECEIVE_FOLDERS``
* 28 billion folders (2^48 possible objects, divided by the typical GLOBCNT number allocation strategy, ``SYSTEM_ALLOCATED_EID_RANGE``)
* 28672 named properties, ``MAXIMUM_PROPNAME_NUMBER`` (MAPI technically could do 32767.)

Outlook limits:

* PFF files are said to have a technical limit of 4096 TB, but Outlook has imposed `extra arbitary limits <https://support.microsoft.com/en-gb/topic/how-to-configure-the-size-limit-for-both-pst-and-ost-files-in-outlook-2f13f558-d40e-9c2a-e3b6-02806fa535f4>`_.