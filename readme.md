# ShiverMine Global Resources Website

A responsive corporate website for **ShiverMine Global Resources**, a
diversified company with business interests in mining, construction,
trading, exchange, and oil and gas.

**Tagline:** Building Value. Powering Progress.

## Overview

The website introduces the company, presents its service areas and
industries, highlights example projects, provides a media gallery, and
gives prospective clients and partners a way to make enquiries.

The supplied homepage is an HTML page styled with embedded CSS and
enhanced with vanilla JavaScript.

## Key Features

-   Corporate homepage with a hero banner and company introduction
-   Navigation links for Home, About Us, Services, Industries, Projects,
    Media, and Contact Us
-   Service highlights covering:
    -   Mining and minerals
    -   Construction and engineering
    -   Trading and importation
    -   Exchange and investments
    -   Oil and gas
    -   Business development
-   Industries overview
-   Reasons to work with ShiverMine Global Resources
-   Project highlights and media gallery
-   Contact enquiry form that prepares an email in the visitor's default
    email application
-   Responsive layouts for desktop, tablet, and mobile screens
-   Mobile navigation menu
-   Automatically updated copyright year
-   Basic SEO metadata and Open Graph information

## Technologies Used

-   **HTML5** --- page structure and content
-   **CSS3** --- layout, styling, responsive breakpoints, and visual
    effects
-   **Vanilla JavaScript** --- mobile navigation, copyright year, and
    contact form behaviour
-   **Unsplash** --- externally hosted industrial, construction, and
    mining photographs

No front-end framework or package installation is required for the
supplied homepage.

## Getting Started

1.  Download or clone the website project.
2.  Keep the homepage HTML file and its referenced assets in the
    appropriate project directory.
3.  Ensure the corporate logo image is available at the path referenced
    by the HTML: `./ShiverMine Global Resources Corporate Logo.png`
4.  Open the homepage HTML file in a modern web browser.

For local development, you can also serve the project directory using
any basic static web server.

## Pages and Navigation

The homepage contains links to the following pages:

  Page         Expected file
  ------------ -------------------
  Home         `index.html`
  About Us     `about.html`
  Services     `services.html`
  Industries   `industries.html`
  Projects     `projects.html`
  Media        `media.html`
  Contact Us   `contact.html`
  Gallery      `gallery.html`

These links are present in the supplied homepage. The corresponding page
files were not included in the supplied source, so they must be created
separately if they do not already exist.

## Contact Form Configuration

The contact form currently uses a `mailto:` link to open the visitor's
default email application. Before publishing the website:

1.  Open the homepage JavaScript.
2.  Find the `mailto:` destination in the contact form submit handler.
3.  Replace `info@yourdomain.com` with the company's correct enquiry
    email address.
4.  Confirm that the displayed contact email and the form recipient are
    correct and consistent.

The form does not currently submit enquiries to a server or database. A
backend or form-processing service is needed if enquiries should be
delivered without relying on the visitor's email application.

## Before Publishing

Review and update the following placeholders and configuration:

-   Replace `https://www.shivermine.online/` in the canonical URL and
    structured data with the real website address.
-   Update the logo filename or image paths if the asset name or
    location changes.
-   Replace placeholder social media links (`#`) with the company's
    official profile URLs.
-   Check that all linked pages exist.
-   Confirm the contact email and contact details.
-   Review image usage and replace stock images with approved company
    project photographs where available.
-   Test the navigation, contact form, and responsive layout on common
    screen sizes.
-   Ensure all activities and service descriptions reflect the company's
    actual operations and applicable approvals.

## SEO and Sharing Metadata

The homepage includes:

-   A page title and meta description
-   Meta keywords and author information
-   Search engine indexing directives
-   A theme colour
-   Open Graph title, description, and image metadata
-   Organization structured data using Schema.org JSON-LD

Update the domain, logo URL, and social-sharing image references before
the site goes live.

## Project Assets

The supplied homepage references the following local logo asset:

``` text
ShiverMine Global Resources Corporate Logo.png
```

It also loads selected background and gallery photographs from Unsplash
URLs. An internet connection is required for those externally hosted
images to load.

## Notes

This README describes the homepage source supplied for the project. It
does not imply that the additional pages, a backend, a database, or a
production hosting environment have already been implemented.
