<html><head></head><body><h1>Configuration Reference</h1>
<p>This page provides a complete reference for all configuration options available in the nx9-dns-server.</p>
<h2>Environment Variables</h2>
<p>Configuration of nx9-dns-server is primarily done through environment variables, making it flexible for different deployment scenarios including traditional server deployments, Docker containers, and orchestration platforms like Kubernetes.</p>
<h3>Core DNS Settings</h3>

Variable | Description | Default | Example
-- | -- | -- | --
DNS_BIND | IP address and port to bind DNS server | 0.0.0.0:53 | 192.168.1.10:53
DNS_DB_PATH | Path to SQLite database file | dns.db | /var/nx9-dns-server/dns.db
DNSSEC_KEY_FILE | Path to DNSSEC key file | (Required) | /var/nx9-dns-server/Kexample.com.+008+24550.key
DNS_FORWARDERS | Comma-separated list of upstream DNS resolvers | (None) | 8.8.8.8:53,1.1.1.1:53
DNS_NS_RECORDS | Comma-separated list of NS records | (Required) | ns1.example.com.,ns2.example.com.
DNS_CACHE_TTL | Cache TTL in seconds | 3600 | 7200


<h2>Systemd Service Configuration</h2>
<p>For traditional Linux deployments, a systemd service file is recommended. Create <code>/etc/systemd/system/dns-server.service</code>:</p>
<pre><code class="language-ini">[Unit]
Description=NX9 DNS Server
After=network.target

[Service]
Type=simple
User=dnsuser
Group=dns
WorkingDirectory=/var/nx9-dns-server
ExecStart=/usr/local/bin/dns_server
Restart=on-failure
RestartSec=5s
Environment="DNS_BIND=0.0.0.0:53"
Environment="DNS_DB_PATH=/var/nx9-dns-server/dns.db"
Environment="DNSSEC_KEY_FILE=/var/nx9-dns-server/Kexample.com.+008+24550.key"
Environment="DNS_FORWARDERS=8.8.8.8:53,1.1.1.1:53"
Environment="DNS_NS_RECORDS=ns1.example.com.,ns2.example.com."
Environment="LOG_FILE=/var/log/nx9-dns-server/server.log"
Environment="AUTH_SECRET=your-secure-random-string-here"

[Install]
WantedBy=multi-user.target
</code></pre>
<p>Enable and start the service:</p>
<pre><code class="language-bash">sudo systemctl daemon-reload
sudo systemctl enable dns-server.service
sudo systemctl start dns-server.service
</code></pre>
<h2>Docker Environment Configuration</h2>
<p>When running with Docker, environment variables can be passed directly to the container:</p>
<pre><code class="language-bash">docker run -d --name nx9-dns \
  -p 53:53/udp -p 53:53/tcp \
  -p 8080:8080 -p 8081:8081 \
  -v /path/to/dns.db:/var/nx9-dns-server/dns.db \
  -v /path/to/keys:/etc/nx9-dns-server/keys \
  -e DNS_BIND=0.0.0.0:53 \
  -e DNS_DB_PATH=/var/nx9-dns-server/dns.db \
  -e DNSSEC_KEY_FILE=/etc/nx9-dns-server/keys/Kexample.com.key \
  -e DNS_FORWARDERS=8.8.8.8:53,1.1.1.1:53 \
  -e DNS_NS_RECORDS=ns1.example.com.,ns2.example.com. \
  -e WEB_UI_BIND=0.0.0.0:8080 \
  -e API_BIND=0.0.0.0:8081 \
  -e AUTH_SECRET=your-secure-random-string-here \
  nx9-dns-server:latest
</code></pre>
<h2>Configuration Best Practices</h2>
<ol>
<li>
<p><strong>Security</strong>:</p>
<ul>
<li>Always bind web UI and API services to localhost (<code>127.0.0.1</code>) in production unless external access is required</li>
<li>Use strong, randomly generated values for <code>AUTH_SECRET</code></li>
<li>Set up SSL certificates for web UI and API services</li>
</ul>
</li>
<li>
<p><strong>Performance</strong>:</p>
<ul>
<li>Adjust <code>WORKER_THREADS</code> based on available CPU cores</li>
<li>Tune <code>DB_CACHE_SIZE</code> based on database size and available memory</li>
<li>Consider increasing <code>MAX_UDP_SIZE</code> for DNSSEC responses</li>
</ul>
</li>
<li>
<p><strong>Resilience</strong>:</p>
<ul>
<li>Always configure multiple DNS forwarders for redundancy</li>
<li>Set up log rotation to prevent disk space issues</li>
<li>Use the systemd <code>Restart=on-failure</code> option or Docker's <code>restart: unless-stopped</code> policy</li>
</ul>
</li>
</ol></body></html>