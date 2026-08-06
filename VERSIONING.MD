# Versioning Convention

## Semantic Versioning Rules

The project follows:

vMAJOR.MINOR.PATCH


## MAJOR

Used for breaking changes.

Example:

v1.4.2 -> v2.0.0


## MINOR

Used for new backward-compatible features.

Example:

v1.4.2 -> v1.5.0


## PATCH

Used for bug fixes.

Example:

v1.4.2 -> v1.4.3



# Tag Naming Format

All releases use:

vMAJOR.MINOR.PATCH

Example:

v1.2.0



# Annotated Tags

The team uses annotated tags because they store metadata like:

- author
- date
- message

Command:

git tag -a v1.0.0 -m "Release 1.0.0"



# Pre-release Rules

Release candidates:

v1.5.0-rc.1


Beta releases:

v1.5.0-beta.1


Pre-release versions come before final releases:

v1.5.0-rc.1 < v1.5.0