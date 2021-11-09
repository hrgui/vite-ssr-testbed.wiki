# Harman Learning how to do SSR in Cloudflare, ins and outs

# Learned how to SSR render for cloudflare workers:

```jsx
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

// https://vitejs.dev/config/
export default defineConfig({
   ssr: {
     noExternal: true,
     target: "webworker",
  },
  plugins: [react()],
});
```

Note: this doesn't work in Node context ^. It breaks server.js.

# TODO
- [x] learned how to cloudflare worker render simple app in miniflare
- [ ] how to get JS client to interact with this in miniflare