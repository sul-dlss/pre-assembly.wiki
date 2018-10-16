## Overview

Welcome to the Preassembly Application!

For users of the application, please consult the user documentation listed in the sidebar.

Preassembly requires familiarity with SUL-DLSS accessioning practices, including preparation of content on one of the [mounted drives](https://consul.stanford.edu/pages/viewpage.action?title=Content+Mount+Paths&spaceKey=CollAcc) available to the system.  

The application allows users to enqueue two related but distinct pieces of functionality:
* Discovery Report Job
* Run Preassembly Job

Both types of job are run asynchronously to allow long-running and parallel jobs.  The user is emailed upon completion with a link to the results.  

If a Preassembly job partially executes and fails, it can be "restarted" (e.g. after correcting the data to be processed): the successfully processed objects will not be reprocessed.  

NOTE: A project's Discovery Report job is affected by the running of Preassembly.  I.E. the same objects that would be skipped to avoid reprocessing are also not "discovered".  This side-effect is intentional.  