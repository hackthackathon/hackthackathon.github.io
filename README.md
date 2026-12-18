# Hack the Hackathon (HtH)

[![Website](https://img.shields.io/badge/Website-hackthehackathon.org-blue)](https://hackthehackathon.org/)
[![Organization](https://img.shields.io/badge/Org-hackthackathon-green)](https://github.com/hackthackathon)
<!-- [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) -->

## What is Hack the Hackathon?

**Hack the Hackathon** is a community-driven initiative bringing together hackathon researchers and organizers to study and improve the hackathon ecosystem. While traditional hackathons focus on building products, our community "hacks" the event format itself to understand team dynamics, learning outcomes, social impact, and more.

This repository hosts the source code for our community hub: [hackthehackathon.org](https://hackthehackathon.org).

## Our Mission

1.  **Bridging Research & Practice:** Connecting academics studying CS education/social science with event organizers.
2.  **Open Data:** Creating standards for sharing anonymized hackathon datasets for longitudinal research.
3.  **Tooling:** Developing OSS tools to help organizers optimize hackathon organizing such as team formation, mentoring, and judging.
4.  **Meta-Research:** Analyzing the "Hack the Hackathon" events themselves to improve collaborative research workshops.

## Project Ecosystem

The HtH community maintains several repositories beyond this website:
*   [**Data Tools**](https://github.com/hackthackathon/hth-data-cleaner): Utilities for cleaning and anonymizing participant data.
*   [**Event Templates**](https://github.com/hackthackathon/templates): Resources for hosting your own HtH research workshop.
*   [**Analysis Notebooks**](https://github.com/hackthackathon/research-analysis): Jupyter notebooks from previous HtH workshops exploring participant behavior.

## Getting Started with the Site

The website is built using **Jekyll** and hosted via GitHub Pages.

### Local Development

1.  **Prerequisites:** Install Ruby and Bundler.
2.  **Clone the repo:**
    ```bash
    git clone https://github.com/hackthackathon/hackthackathon.github.io.git
    cd hackthackathon.github.io
    ```
3.  **Install dependencies:**
    ```bash
    bundle install
    ```
4.  **Run locally:**
    ```bash
    bundle exec jekyll serve
    ```
    View the site at `http://localhost:4000`.

## Join Us

We are always looking for contributors! Whether you are a researcher with a dataset, a developer interested in event tech, or a writer who wants to document hackathon best practices.

*   **Read our [CONTRIBUTING.md](./CONTRIBUTING.md) guide.**
*   **Join the mailing list:** [Sign up here](https://hackthehackathon.org/join-us/).

## License

Nikola uses the MIT License. Website text uses the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Images and other media may carry separate rights.

## Credits
```
Template: 

	Landed by HTML5 UP
	html5up.net | @ajlkn
	Free for personal and commercial use under the CCA 3.0 license (html5up.net/license)

Icons:
	Font Awesome (fontawesome.io)

Other:
	jQuery (jquery.com)
	Scrollex (github.com/ajlkn/jquery.scrollex)
	Responsive Tools (github.com/ajlkn/responsive-tools)
```