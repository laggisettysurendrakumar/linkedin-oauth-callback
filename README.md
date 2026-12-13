# LinkedIn OAuth callback

Static return page for AI Content Publisher. Register this exact HTTPS address, including the trailing slash, in the app's Auth settings and as LINKEDIN_REDIRECT_URI locally.

```text
https://laggisettysurendrakumar.github.io/linkedin-oauth-callback/
```

Start authorization in the local Python helper. After consent, paste the complete returned address only into the waiting local prompt. The helper validates the state and exchanges the code locally. Opening the bare page does not authorize an account.

## Privacy

This public repository contains instructions only. No scripts, forms, analytics or external resources are used. The hosting provider receives the initial URL including its query string. Treat the returned address as confidential. Never commit real callback URLs containing parameters, client secrets or tokens. Do not include them in issues or screenshots.

## Deployment

Serve index.html from the root of main using GitHub Pages. Verify the bare address without OAuth parameters before use. Remove the redirect from the developer app before transferring this repository or disabling the site.
