Zero Trust Portfolio & Live Uptime Monitoring Lab

Cloud-hosted portfolio and 24/7 service status platform built with Porkbun, Cloudflare Pages, Cloudflare Zero Trust Tunnel (cloudflared), Docker, Uptime Kuma, and Google Cloud Compute Engine.

Live Endpoints

• Portfolio: https://businesstechfiles.online
• Status Dashboard: https://status.businesstechfiles.online

Architecture

Show Code
Download diagram SVG

What Was Built

• Domain & Edge DNS: Registered businesstechfiles.online with Porkbun and delegated authoritative DNS and automatic HTTPS to Cloudflare.
• Static Portfolio Hosting: Deployed a responsive HTML/CSS portfolio from GitHub to Cloudflare Pages with automatic redeploys on commit.
• Cloud Migration: Tested Uptime Kuma and cloudflared locally inside an Ubuntu VM in UTM on Apple Silicon, then migrated both containers to an always-on Ubuntu e2-micro VM in Google Cloud (us-east1-c).
• Zero Trust Ingress: Configured an outbound-only cloudflared tunnel over QUIC routing status.businesstechfiles.online to the internal Docker bridge (http://172.17.0.1:3001) with no inbound web ports exposed on the VM.
• Monitoring & Credential Hygiene: Configured HTTPS uptime checks and a public status page set as the default entry page in Uptime Kuma, set container restart policies to --restart=always, and rotated the tunnel token after initial setup.

Core Commands Used

bash
# Install and enable Docker on Ubuntu
sudo apt update && sudo apt install -y docker.io && sudo systemctl enable --now docker

# Run Uptime Kuma with persistent storage
sudo docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:1

# Run Cloudflare Tunnel connector with a rotated token
sudo docker run -d --restart=always --name cloudflared cloudflare/cloudflared:latest tunnel --no-autoupdate run --token <TUNNEL_TOKEN>
Use code with caution.
