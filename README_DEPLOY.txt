Cloudflare deploy fix:

1. Do not add node_modules to the project.
2. Deploy command:
   npx wrangler@latest deploy

This version does not include package.json, so Cloudflare should not run npm install and should not create node_modules in the repo.
.assetsignore is also added to prevent uploading node_modules if it appears.
