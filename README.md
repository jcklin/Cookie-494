# Cookie-494
## Description

We studied how users’ choices on cookie banners affect the number of cookies websites set. Our Python tool uses Selenium to visit 34 websites and record the cookies each site sets in three scenarios: leaving the banner untouched, clicking the accept button, and clicking the reject button.

[View our research poster (PDF)](./Do%20Website%20Respect%20User%20Choice.pdf)

## Install

This project uses [selenium](https://www.selenium.dev/).

```bash
pip install selenium
```

## Usage

Collect button text

```bash
py collect_button.py
```

Collect cookies for websites listed in 'button_text.csv'

```bash
py collect_cookie.py
```