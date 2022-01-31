You can stop Outlook from checking Office 365 for settings by setting a registry key.

In ``HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\AutoDiscover``, add the key ``ExcludeExplicitO365Endpoint`` of type ``REG_DWORD``, with value ``1``.