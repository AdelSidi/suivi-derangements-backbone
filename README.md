# Fault tracking

Web application to track faults on the fiber optic network: backbone links, FTTH customers, links under deployment and fiber cuts.

Developed by Adel Sidi M'Hamed for the Backbone service of the Fiber Optics Department of RIMATEL, Mauritania.

> **Internal tool: the source code is not published.** The screenshots were taken with fictitious data. The interface is in French.

## Overview

![Today's backbone faults](captures/01-backbone.png)
*Daily report: each link that is down, for how long, with its area, customer and cause.*

![FTTH faults for the month](captures/02-ftth.png)
*Monthly view of FTTH faults: new, restored and still open each day.*

![Links under deployment](captures/03-liaisons.png)
*Links under deployment, tracked from "Submitted" to "Completed".*

![Fiber cuts](captures/04-coupures.png)
*Fiber cut repairs: trenching, cable pulling, splices, measured losses and people in charge.*

![Statistics](captures/05-statistiques.png)
*Statistics: faults per week and per cabinet, average restoration time.*

## Features

- **Backbone and FTTH faults**: opening, change from DOWN to UP, outage duration. A fault that is not restored is carried over to the following days.
- **Daily and monthly views**, filters on every field and Excel export.
- **Report for the team's WhatsApp group**: ready-to-copy text or a generated image.
- **Links under deployment**: civil works, connection and commissioning stages.
- **Fiber cuts**: trenching and cable-pulling progress, manholes with photos, splices, losses in dB.
- **Analysis**: customers who went down several times, statistics per week and per cabinet.
- **Individual accounts** and a log of every change.
- Data backup and restore in JSON.

## Technologies

Python (Flask) and SQLite on the server; HTML, CSS and JavaScript without a framework for the interface. The application runs on a PC in the service or online on PythonAnywhere.
