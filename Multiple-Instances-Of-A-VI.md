Running multiple instances of a VI introduces a few challenges, however with v2.4.0 this can be supported.

If you enable AllowMultipleInstances in the LabVIEW.ini file then each call to G CLI will launch a new LabVIEW window. G CLI will detect this setting and use the command line parameters instead of the service discovery which avoids the name conflicts.