Since version 2.2 we set the unattended flag which should prevent dialogs from appearing and blocking the execution of our VIs.

However there are still two instances (at least) that I see.

## 1. Activation Dialog

I don't know there is anything that can be done for this.

## 2. Recovery Dialog

If LabVIEW crashes with unsaved changes the recovery dialog may show still. This has been reported as a bug.

You can disable this in the options of the LabVIEW install though. See https://knowledge.ni.com/KnowledgeArticleDetails?id=kA03q000000x1g6CAA&l=en-GB