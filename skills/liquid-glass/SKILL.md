---
name: liquid-glass
description: Design or implement Apple Liquid Glass interfaces and web glass effects. Use for رابط شیشه‌ای or translucent navigation.
---

Identify platform, deployment target and existing component library. Check current Apple documentation for native API availability. Prefer system bars and controls that adopt the platform material. Use custom glass sparingly for grouped interactive controls above content. Keep reading surfaces stable. Provide an older OS fallback.

For web, build a solid readable baseline. Progressively enhance with a translucent tint and backdrop-filter via feature detection. Control stacking and clipping, limit blur area and avoid nested filters. Keep hit regions and focus indicators independent of highlights.

Test over bright, dark, detailed and moving backgrounds. Strengthen the backing surface if contrast drops. Respect reduced transparency, forced colors and reduced motion where supported. Check scrolling performance and the fallback with blur disabled. Describe web rendering as an approximation.
