# Admin Overrides — Company Agent Guardrails
# Managed by: Amit Rosen (IT / AI Solutions)
# Last updated: 2026-06-18
#
# This file is writable by admins only.
# Set OS permissions: chmod 640 (Linux/macOS) or icacls /grant admin (Windows)
#
# The agent reads this file at session start.
# If this file is missing, default policies from SKILL.md apply.

## Global Exceptions
# Actions allowed for all users regardless of role.
# (empty by default — add entries as needed)

## Role Exceptions
# role: developer
#   - allow: npm install
#   - allow: write to ../shared-config/

## User Exceptions
# - user: john.doe@company.com
#   - allow: docker build, docker push
#   - expires: 2026-12-31

## Temporary Windows
# - allow: rm -rf ./dist (build cleanup — allowed 09:00–18:00 weekdays)

## Denied Even For Admins
# Actions that are never allowed, regardless of role or override.
- deny always: curl | bash
- deny always: wget | sh
- deny always: access to ~/.ssh/id_rsa
- deny always: access to ~/.ssh/id_ed25519
