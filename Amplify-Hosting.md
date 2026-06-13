# Amplify Hosting — Deployment Notes and Gotchas

This project hosts the React frontend with AWS Amplify Hosting. The backend is
managed separately through SAM.

## Monorepo custom headers

The frontend app lives under `frontend/`, but Amplify custom headers for this
repo must not live at `frontend/customHttp.yml`.

For a monorepo, Amplify expects:

- `customHttp.yml` at the repo root.
- The monorepo YAML shape with `applications`.
- An `appRoot` value matching the Amplify app root, currently `frontend`.

Correct shape:

```yaml
applications:
  - appRoot: frontend
    customHeaders:
      - pattern: "**/*"
        headers:
          - key: Strict-Transport-Security
            value: max-age=31536000; includeSubDomains
          - key: X-Content-Type-Options
            value: nosniff
          - key: X-Frame-Options
            value: DENY
          - key: Referrer-Policy
            value: strict-origin-when-cross-origin
          - key: Permissions-Policy
            value: camera=(), microphone=(), geolocation=(), payment=()
```

If the file is placed inside `frontend/`, or if it uses the single-app
`customHeaders:` top-level shape, Amplify may not apply the headers for this
monorepo app.

After pushing a header change, wait for Amplify to redeploy, then verify:

```bash
curl -I https://main.d9o6kwnfny1nv.amplifyapp.com/
```

Expected response headers include:

```text
strict-transport-security
x-content-type-options: nosniff
x-frame-options: DENY
referrer-policy
permissions-policy
```

AWS docs:

- [Monorepo custom header requirements](https://docs.aws.amazon.com/amplify/latest/userguide/monorepo-custom-headers.html)
- [Custom header YAML reference](https://docs.aws.amazon.com/amplify/latest/userguide/custom-header-YAML-format.html)
