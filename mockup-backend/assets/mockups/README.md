# Mockup Templates

Place your transparent PNG mockup template files in this directory.

## Default Template

- Preferred: name your main template `default-mockup.png` (transparent PNG).
- **Fallback:** If `default-mockup.png` is missing, the API uses the first `.png` file in this folder (e.g. `a1.png`). So you can use `a1.png`, `a2.png`, etc. without renaming.

## Template Requirements

- Format: PNG with transparency (alpha channel)
- Recommended size: 2000x2000 pixels (or as needed)
- The transparent areas will show the user's design underneath
- The opaque areas will overlay on top of the user's design

## Usage

The mockup template path can be configured via:
- Environment variable: `MOCKUP_TEMPLATE_PATH`
- Query parameter: `templatePath` (when calling the API)

## Example

```
default-mockup.png - Main product mockup template
t-shirt-front.png - T-shirt front view template
hoodie-front.png - Hoodie front view template
```
