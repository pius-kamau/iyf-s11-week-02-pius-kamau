# Accessibility Audit Report

**Pius Kamau** · Backend Software Engineer

---

## Overview

This report documents the accessibility audit conducted on my portfolio website, issues found, and how they were fixed.

**Tools Used:**

- Chrome DevTools Lighthouse
- WAVE Web Accessibility Tool
- Manual inspection

---

## Issues Found

### 1. Missing Alt Text on Images

**Issue:** Several images had missing or empty `alt` attributes.

**Location:**

- Hero image on index.html
- About page profile image
- Project screenshots

**Impact:** Screen readers cannot describe images to visually impaired users.

**Fix:** Added descriptive `alt` text to all images.

**Example:**

```html
<!-- Before -->
<img src="image.jpg" />

<!-- After -->
<img src="image.jpg" alt="Pius Kamau - Backend Software Engineer banner" />
```
