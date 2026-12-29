# caddy-builds

[Caddy](https://github.com/caddyserver/caddy) binaries with the [Cloudflare](https://github.com/caddy-dns/cloudflare) and [Porkbun](https://github.com/caddy-dns/porkbun) DNS plugins, for Linux and macOS on amd64 and arm64.

A daily workflow checks for a new stable Caddy release and publishes a build under the same version number.

## Install

Replace `linux-amd64` with `linux-arm64`, `darwin-amd64` or `darwin-arm64` as needed.

```bash
curl -fLo caddy https://github.com/Tanq16/caddy-builds/releases/latest/download/caddy-linux-amd64
chmod +x caddy
```

## Usage

Set the DNS provider in the Caddyfile, and pass its keys as environment variables.

```
*.example.com {
	tls {
		dns cloudflare {env.CLOUDFLARE_API_TOKEN}
	}
}
```

```
*.example.com {
	tls {
		dns porkbun {
			api_key {env.PORKBUN_API_KEY}
			api_secret_key {env.PORKBUN_API_SECRET_KEY}
		}
	}
}
```
