# Chat widget

Embeddable chat for any website. Written in **vanilla JavaScript with no dependencies**, so it loads fast and never conflicts with the host page.

## Usage

```html
<script src="https://<mello-host>/widget.js" data-company="<company-id>" defer></script>
```

## Design constraints

- Single small bundle, no frameworks.
- Styles isolated with Shadow DOM so the host page CSS cannot break it.
- Connects to the core API over WebSocket (STOMP) with a visitor token.
- Mobile-friendly.
