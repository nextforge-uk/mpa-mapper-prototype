# UK MPA Mapper – clickable prototype

An independent prototype of a replacement Marine Protected Area mapper, built for a bid.
**This is not an official JNCC service.**

- **Live version** (`index.html`): reads JNCC's public OGC services directly in the browser.
  https://nextforge-uk.github.io/mpa-mapper-prototype/
- **Snapshot version** (`snapshot/`): the same app with a copy of the data taken on 4 December 2026,
  for hosts that block external requests. Boundaries are simplified; reef and sandbank extents are images.
  https://nextforge-uk.github.io/mpa-mapper-prototype/snapshot/

Services used:

- WMS: `https://mpa-ows.jncc.gov.uk/mpa_mapper/wms`
- WFS: `https://mpa-ows.jncc.gov.uk/geoserver/mpa_mapper/wfs`

MPA data © JNCC and partners, Open Government Licence v3.0. Basemap © Esri and contributors.

The staff admin view (draft, check and publish) is a demonstration only: nothing is saved.
