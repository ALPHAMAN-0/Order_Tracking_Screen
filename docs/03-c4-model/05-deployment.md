# C4 Deployment: where the app runs

This supplementary diagram shows where the app runs. It is built only from the README, `ARCHITECTURE.md` and the CI workflow, because the repository has no Dockerfile, compose file or Vercel configuration file. The hosting platform's settings are not in the repository, so the hosted node is unverified.

```mermaid
flowchart TB
    subgraph phone ["Customer's phone [Deployment node: mobile browser]"]
        browserStore[("<b>Browser Local Storage</b><br/>[Container: Web Storage API]")]
    end
    subgraph vercel ["Hosting platform [Deployment node: Vercel, stated in README (unverified)]"]
        webI["<b>Web App</b><br/>[Container: Next.js 16 build output]"]
    end
    subgraph dev ["Developer machine [Deployment node: npm run dev or npm start]"]
        devWeb["<b>Web App</b><br/>[Container: Next.js 16 build output]"]
    end

    webI -->|"Serves prerendered pages over<br/>[HTTPS]"| phone
    devWeb -->|"Serves pages on port 3000 by default<br/>[HTTP]"| dev

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class browserStore,webI,devWeb c4container
    style phone fill:none,stroke:#444444
    style vercel fill:none,stroke:#444444
    style dev fill:none,stroke:#444444
```

## Deployment nodes

| Node                                        | Runs                                                                                | Evidence                                                                                                     |
| ------------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Customer's phone                            | The browser, which runs the client code and stores customer actions in localStorage | `src/lib/storage.ts`, `README.md`                                                                            |
| Hosting platform (Vercel, unverified)       | The production build of the Web App                                                 | README and `ARCHITECTURE.md` say the demo is hosted on Vercel. No Vercel configuration is in the repository. |
| Developer machine                           | `npm run dev` on port 3000, or `npm run build` and `npm start`                      | `package.json`, README                                                                                       |
| CI runner (GitHub Actions, `ubuntu-latest`) | Lint, typecheck, unit tests and the E2E build. It deploys nothing.                  | `.github/workflows/ci.yml`                                                                                   |

For the build and run commands and the environment variables, see [arc42 section 7](../02-arc42/07-deployment-view.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `package.json`, `.github/workflows/ci.yml`, `src/lib/storage.ts`
