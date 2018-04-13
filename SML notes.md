# SML Notes

If the SML communication does not work, please check the following:
* Does the certificate match the SML? So is "pilot certificate" used for SMK and "production certificate" for SML?
* If creation fails, please ensure that nobody else already registered that participant from a different SMP (use e.g. https://peppol.helger.com/public/locale-en_US/menuitem-tools-participant to check)

## Known glitches
Sometimes the SML returns an HTTP 401 (Unauthorized) when deleting a ServiceGroup.
If you are sure that you own the Service Group, just try again.
Especially when a Service Group was just created, it may take some time until everything works.
