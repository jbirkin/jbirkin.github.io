---
layout: post
title: "A Review Tool for Multi-Wavelength Survey Images"
date: 2025-02-13
categories: data-science
author: Jack Birkin
---

## The problem

The SPT-3G survey detects distant, dusty galaxies at millimeter wavelengths, but a detection on its
own says little about what a source actually is. To decide which ones are worth following up with
other telescopes, we need to look at each source in several other datasets, such as radio and
far-infrared images. With more than a thousand sources in the SPT-3G catalog and several images per
source, inspecting all these images inevitably becomes very time-consuming without a structured
approach.

## Approach

I built a web app in Python, using Plotly Dash, that puts the catalog, the images and the team's
notes in one place, and deployed it on AWS so that the whole team could reach it.

### What the viewer does

The home page shows the catalog as a table next to a map of the survey field with every source
marked on it. This table can be searched by name, sorted, and filtered by redshift, brightness and
spectral index, and the map updates to match. The points on the map can be colored by any of those
properties.

  <figure class="figure figure-asis">
    <img src="/images/cutout_viewer_catalog.jpg" alt="Catalog page of the cutout viewer">
    <figcaption>The catalog page. The table can be searched and filtered, and each source is marked
    on the map of the survey field on the right.
    </figcaption>
  </figure>

Clicking a row in the table or a point on the map opens the page for that source. This shows the
cutout images from each telescope side-by-side, with the SPT detection drawn over each one as
contours, along with a model fit to the source's brightness at each wavelength. A switch changes
every image between its original resolution and a version convolved to match the SPT resolution,
making the images directly comparable. Any image can be clicked to enlarge it.

  <figure class="figure figure-asis">
    <img src="/images/cutout_viewer_source.jpg" alt="Source page of the cutout viewer">
    <figcaption>The page for a single source, showing images from each telescope with the SPT
    detection overlaid as contours, alongside the model fit.
    </figcaption>
  </figure>

Perhaps the most useful feature is that each source page has a notes box. Notes are saved per
source, and the table marks which sources already have one, so the team can see what has been
reviewed.

### How it is put together

The app is written entirely in Python. Dash provides the pages and the interactivity, pandas holds
the catalog, astropy converts each source's sky coordinates into a position on the map, and
Flask-Login handles the sign-in.

I converted the images from the telescopes' FITS files to PNG ahead of time, so the app only has to
serve static files. The catalog is read once and cached. Notes are stored in a single JSON file
keyed by source name.

The table and the map are driven by a single callback, so a filter applied to one is always
reflected in the other. Navigation works the same way from both. A simplified version of the
navigation callback:

    def go_to_viewer(active_cell, clickData, visible_table_data):
        if clickData:
            source_name = clickData["points"][0]["customdata"]
            return f"/viewer/{source_name}"
        if active_cell:
            source_name = visible_table_data[active_cell["row"]]["source_name"]
            return f"/viewer/{source_name}"
        return dash.no_update

I deployed the app on AWS. It ran on an EC2 instance, with the images and catalog stored on an
attached EBS volume, separate from the code. CloudFront sat in front of the instance to give the
team a stable address served over HTTPS, and I wrote a short Python script that restricted the
instance's firewall so that it only accepted traffic arriving through CloudFront. One setting
switches the app between running on my own machine and running on the server, so I could test
changes locally before copying them across. Every page also sits behind a login, because the data
belong to the collaboration.

## Outcome

The app went into use by a few dozen members of the collaboration, who could review sources in their
own time and leave notes for each other. When I left astronomy, my colleagues took over running it,
and as far as I know it is still in use. The data are private, but the code is
[public on GitHub](https://github.com/jbirkin/image-viewer-dash).
