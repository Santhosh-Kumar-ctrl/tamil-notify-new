# Tamil notification templates

Translate English notification templates to Tamil without breaking placeholders.

## Problem

Product notifications are usually only in English. Translating them by hand is slow and often breaks placeholders such as {user_name}.

## How it works

A developer submits an English template. Placeholders are masked, the text is translated with IndicTrans2, then placeholders are restored and validated. A changed English template marks the Tamil one as out of date. Available through an API, a command line tool and a preview page.

Planned stack: Python, FastAPI, IndicTrans2.

## Expected deliverables

- Translation library
- API and command line tool
- Sample English and Tamil templates
- Preview page
- Integration guide

Problem statement: https://github.com/tossconf/TossHack26-ProblemStatements/issues/2

Part of the GoDisai and Kaniyam Foundation open source internship.

See the Issues tab for the work items and [CONTRIBUTING.md](CONTRIBUTING.md) before you start.
