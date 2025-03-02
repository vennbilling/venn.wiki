> [!NOTE]
> Some of this architecture is inspired by Netlfix's Atlas. See: https://github.com/Netflix/atlas

# Overview

Shouting out to the [holy trinity from MMOs](https://kionay.medium.com/what-is-the-mmo-holy-trinity-85b800fabc3f), we have three primary roles for venn. We've also have embraced the [polylith](https://polylith.gitbook.io/polylith) architecture. That allows to control what [bases](https://polylith.gitbook.io/polylith/architecture/2.2.-base) we generate depending on what environment we are targeting and focus more on the functionality of venn and less on what "base" exposes the functionality. 

In production, venn generates three bases.

## The trinity

### com.vennbilling.agent

Ingress for all billing event data. Using SQLite as a buffer, it eventually flushes data to the server

### com.vennbilling.server

Backend to process data. The server is responsible for storing billing data, exposing APIs to query that data and handle billing operations such invoicing, proration, credits, etc.

### com.vennbilling.control

The control-plane service that drives the backend and APIs to power the UI through both its own database and the server. Consumes server APIs when billing data is incolved

## The monolith

In [development](https://polylith.gitbook.io/polylith/architecture/2.4.-development), where you need to focus on iterations and developer productivity, there is only one state: the venn monolith. It is a combination of all three services.

## The Fourth Leg: The UI
As of February 2025, we haven't settled on a UI architecture yet. More on this soon!