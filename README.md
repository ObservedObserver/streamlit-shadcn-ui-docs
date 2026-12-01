# Streamlit Shadcn UI documentation

[![PyPI - Version](https://img.shields.io/pypi/v/streamlit-shadcn-ui)](https://pypi.org/project/streamlit-shadcn-ui/)
[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://shadcn.streamlit.app/)

Deployment mirror for the documentation app maintained in the
[Streamlit Shadcn UI repository](https://github.com/ObservedObserver/streamlit-shadcn-ui).
The main repository is the source of truth for `Home.py`, `site_pages/`,
`pages/`, `docs/components/`, and the published migration guide.

The app uses Streamlit Components V2 with checked-in shadcn source backed
by Base UI. It requires Python 3.10 or newer and Streamlit 1.60 or newer.

Version 1.6.0 includes three examples. A Data Table row action opens a Sheet
editor, the Charts page pairs a summary chart with a detail table, and the
Report setup form preserves a draft across two steps.
See the [1.6.0 release notes](docs/releases/1.6.0.md).

The examples use the published `streamlit-shadcn-ui==1.6.0` package with
Streamlit 1.60.0 and Starlette 1.3.1.

## Installation

```bash
pip install streamlit-shadcn-ui
```

## Run locally

```bash
pip install -r requirements.txt
streamlit run Home.py
```
