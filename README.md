# Synthetic branch gate demonstration

This repository contains an invented JSON fixture and a GitHub Actions check for a branch-rules experiment. It is not application code and does not connect to other repositories or services beyond GitHub.

The demonstration uses a separate test base. The first candidate commit intentionally withholds the required check using GitHub's workflow-skip marker. A later fixture-only commit in the same pull request triggers the real check.
