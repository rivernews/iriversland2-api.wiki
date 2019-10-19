## Items

Mainly see [progress](https://github.com/rivernews/terraform-provisioning/blob/master/docs/progress.md) for the rest of the TODOs and visions, but we also summarized here:

- 🔥 Documentation publishment and technical write up | [edit](https://medium.com/p/d8b9d869ad3d/edit)
- DevOps: migration from AWS to DigitalOcean
  - At least maintain the features we had on AWS?
    - ✅ https (look at cert management)
    - ♻️ https auto redirection --> seems like browsers are automatically doing this? Or is the ingress resources doing this? Not sure, but seems like it is redirecting now.
    - (gzip compression)
  - Enable Django production
    - ✅ Disable DEBUG
    - ✅ limit ALLOWED_HOST
    - ✅ Other stuff in Django code settings, see TODO
  - ➡️ (optional) Minor tf k8 improvement (modularize microservice deployment)
    - ✅ When sending cred env var to k8 deployment, use k8 secret instead of env var
  - (optional) ✅  Write our own `nginx.conf`. See [Stackoverflow](https://stackoverflow.com/a/12801120/9814131).
  - ✅ Improve the way tls cert related resources is provisioned in tf to tolerate creation / destroy sync state.
- ♻️ Frontend issues - setup CI/CD, but not urgent.
- Start working on user-facing apps
  - Can be iriversland
    - 🔥 Polish & update info. Can be switching back home highlight animation to fade in/out.
  - Or can be appl-tracky (✅ which has another DevOps stack migration need to work on, but easier now, but may have to optimize iriverland's workflow first, especially terraform var management)
    - ✅ Add fields for custom input. Easiest - status update as text, complicate - com/application "note".
    - 🔥 Add tabbed UI 
    - ➡️ Polish the frontned
  - ➡️ Initiate new projects, react native multiple destinations searcher, see details in blog post: project incubator.
- Contribute to open-sourced projects
  - Vscode TF extension
  - TF (golang)
    - k8 CRD provider, Helm chart for cert issuer
- Next
  - ➡️ Learn a new backend language
  - ➡️ Try out the cloud compute power and insights from big data. Start by cloud crawler, elasticsearch, and much more.

## Related repos, look at their issues page
- 🕑 `iriversland-api`: [opened issues](https://github.com/rivernews/iriversland2-api/issues)
- 🕑 `iriversland-kubernetes`: [opened issues](https://github.com/rivernews/iriversland2-kubernetes/issues)
- 🕑 `iriversland-spa`: [opened issues](https://github.com/rivernews/iriversland2-spa/issues)
- `secret-management`: [opened issues](https://github.com/rivernews/secret-management/issues)
- Projects
  - `appl-tracky-spa`: [open issues](https://github.com/rivernews/appl-tracky-spa/issues)
  - `appl-tracky-api`: [open issues](https://github.com/rivernews/appl-tracky-api/issues)