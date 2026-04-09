# Blogs-Comment

This repository is the comment store for `Yang's Blogs`.

It is intended to be used by the blog frontend through `utterances`, with GitHub Issues acting as the backing store for article comments.

## Purpose

- Keep blog comments separate from the blog source repository
- Use one issue thread per article
- Let the static GitHub Pages blog support comments without running its own backend

## Required Repository Settings

To make comments work correctly:

1. Keep this repository public
2. Keep GitHub Issues enabled
3. Install the `utterances` GitHub app for this repository

## Thread Mapping

Each article uses a stable issue term based on the blog slug, for example:

- `blog-post:linux-basic`
- `blog-post:docker-basic`
- `blog-post:k8s`

This keeps comment threads stable even if the blog layout changes later.
