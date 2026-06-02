If you're using a Cloudflare Access (Zero-Trust) application to authenticate users before loading your qBittorrent web UI **AND** using Proton VPN's port forwarding functionality, you will need to set up two environment variables in your container to provide the client ID and client secret values used to assemble a header included with API calls to configure qBittorrent's listening port.

**NOTE**: If you are using Proton VPN's port forwarding, but not Cloudflare Access, **OR** Cloudflare Access and not Proton VPN port forwarding, you do not need to set these environment variables. It's only for when you're using both at the same time.

### Setting Up Your Service Credentials
The first thing you have to do is set up your service credentials in Cloudflare's [dashboard](https://dash.cloudflare.com/login). After logging into the dashboard, you should be at the "Account Home" page. On the left, under "Protect & Connect", click "Zero Trust". You may be prompted to select your domain at that point--do so. After that, on the left, click the dropdown button beside "Access Controls", then "Service Credentials". Next, click "Add a Service Token". Fill out the fields and click "Generate Token". Once you do that, it will display your client ID header and your client secret header.

### Setting Your Environment Variables OR Secrets
Copy both headers temporarily into a text editor. Keep in mind that you will only ever get to see your secret once on Cloudflare's website. If you lose it, you'll have to rotate or create a new token. Using your Docker-Compose.yml or your `docker run` statement (whichever you're using), set two environment variables. Set `CF_ACCESS_CLIENT_ID` to the first line, but leave out the `CF-Access-Client-Id: ` part. Set `CF_ACCESS_CLIENT_SECRET`, but leave out the `CF-Access-Client-Secret: `. You can also use Docker secrets to set both in your Docker-Compose file. You can find an example [here](https://github.com/tenseiken/docker-qbittorrent-wireguard/blob/d4d8a1e0b1dc77e08553f7036dce9602862d6a0b/Docker-Compose_proton_cloudflare.yml).

### Setting Up Your Application Policy
Also within Cloudflare's dahsboard, you need to set a specific policy up to work with the service authentication. While still in the "Zero Trust" section for your domain, under the "Access Controls" dropdown, click "Policies". Click the blue "Add a Policy" button. 

In the new form, on the right side of the page give your policy a name (doesn't matter, just for your sake), then click the "Action" dropdown and select "Service Auth", then pick a policy session duration (same as application session duration is fine).

On the left side of the page, click the "Selector is..." dropdown and choose "Service Token" and then below, pick the token you just generated in the previous section.

With all of that done, scroll to the bottom and click "Save policy". After you've done all of that, the container's Proton VPN port forward script will be able to bypass the interactive login normally required for Cloudflare Access and make API calls as normal.
