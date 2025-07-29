## Using Cloudflare Workers to Bypass Telegram API Restrictions

> [!IMPORTANT]
> In countries where access to `api.telegram.org` is restricted (e.g. Iran), this guide helps you bypass censorship using **Cloudflare Workers** and integrate your Telegram bot seamlessly with our plugin.



### What We'll Do

1. Create a Cloudflare Worker to proxy Telegram Bot API requests.
2. Deploy the Worker with a public URL.
3. Configure your Worker URL in the **Ultimate Telegram Integration** plugin.



### Step 1 – Create a Free Cloudflare Worker

1. Sign in to your Cloudflare account or [create one](https://dash.cloudflare.com/sign-up).
2. Go to the [Workers Dashboard](https://dash.cloudflare.com/?to=/:account/workers).
3. Click **"Create a Service"** → Choose **"HTTP Handler"** → Give it a name (e.g. `telegram-proxy`) → Click **"Create service"**.



### Step 2 – Replace the Worker Code

1. In the editor, click on the `index.js` file.
2. Replace the code with the following:

```js
// Cloudflare Worker to proxy Telegram Bot API and bypass censorship
export default {
  async fetch(request) {
    // Parse the incoming request URL
    const url = new URL(request.url);

    // Replace the hostname with Telegram's official API
    url.hostname = "api.telegram.org";

    // Create a new request object with the original method, headers, and body
    const modifiedRequest = new Request(url, {
      method: request.method,
      headers: request.headers,
      body: request.method === "GET" ? null : request.body
    });

    // Forward the modified request to Telegram's API and return the response
    return fetch(modifiedRequest);
  }
};
```

> [!WARNING]
> This Worker **does not log or store any data** — it simply forwards your bot’s requests to Telegram securely.


### Step 3 – Deploy Your Worker

1. Click **"Save and Deploy"**.
2. You will now receive a public URL like:  
   `https://telegram-proxy.<your-subdomain>.workers.dev`

Keep this URL handy — you'll need it in the plugin.



### Step 4 – Configure Your Plugin

1. Go to your WordPress Dashboard → **Ultimate Telegram Integration** settings.
2. Under the **General** tab find **Custom API Base URI**
3. Paste your Cloudflare Worker URL in this field:
   ```
   https://telegram-proxy.<your-subdomain>.workers.dev
   ```
4. Save changes.

> [!NOTE]
> From now on, all API calls from your site to Telegram will go through the Cloudflare Worker, bypassing any ISP-level blocks.


### 🛡️ Privacy & Security

- You own the Worker.
- No token is stored in the Worker.
- All requests are encrypted via HTTPS.



### 🧠 Why This Works

Cloudflare Workers act as a globally distributed proxy. Since they are not subject to local ISP filtering, you can access `api.telegram.org` without using a VPN or Tor.