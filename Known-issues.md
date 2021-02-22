* GXL-2: gromox-zcore is confused when gromox-http has restarted and rejects requests.
* GXL-44: The gromox-smtp LDA blocks on "RCPT" command for 60s if midb is not running. No log messages are emitted.
* GXL-45: When the outgoing SMTP is unreachable, the gromox-http and gromox-zcore daemons show no useful log message, and the error printed by Outlook is useless.
* GXL-46: When port 5000 (exmdb_provider) is unreachable, gromox-midb shows no useful log message.
* GXL-47: When exmdb_provider cannot bind to 5000, it does not print a useful log message, does not abort the init phase, just disables itself.