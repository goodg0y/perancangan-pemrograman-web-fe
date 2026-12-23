https://perancangan-pemrograman-web-fe-sepia.vercel.app/
<img width="1919" height="864" alt="Screenshot 2026-12-23 115245" src="https://github.com/user-attachments/assets/7bae523e-5ab0-4840-9b68-e8afe8046133" />
<img width="1484" height="302" alt="Screenshot 2026-12-23 121943" src="https://github.com/user-attachments/assets/9527efe7-f923-4e51-b3ad-170642d991ae" />
<img width="686" height="157" alt="Screenshot 2026-12-23 120630" src="https://github.com/user-attachments/assets/5a474781-ef42-4ea7-ac4d-5c018fb03dd8" />
<img width="663" height="344" alt="Screenshot 2026-12-23 121739" src="https://github.com/user-attachments/assets/86ed0dad-7423-4da5-800e-03521a21098b" />
<img width="1646" height="459" alt="Screenshot 2026-12-23 121903" src="https://github.com/user-attachments/assets/10750fb7-25fa-4824-87e5-0f97657e405b" />





# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `oxlint-tsgolint` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.
