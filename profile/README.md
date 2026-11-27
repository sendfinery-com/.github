**Check a domain's SPF, DKIM, DMARC and MX records, look up DNS and read email headers. Web, API, MCP.**

Sendfinery checks the DNS records behind a domain's email. The domain check reads SPF, DKIM, DMARC and MX at once, follows every SPF include and counts the 10 DNS lookups SPF allows. Six single checks cover SPF, DKIM, DMARC, MX lookup, DNS lookup and an email header analyzer. Each check is a web page, a REST API route and an MCP tool, and runs without an account. With an account, Sendfinery checks your domains again every week and reads the DMARC aggregate reports that arrive at your report address.

## Repositories

- [sendfinery](https://github.com/sendfinery-com/sendfinery): start here, for the MCP server, the Claude Code plugin and the API.
- [sendfinery-integrations](https://github.com/sendfinery-com/sendfinery-integrations): Dify, Python SDK and templates.
- [sendfinery-action](https://github.com/sendfinery-com/sendfinery-action): use Sendfinery in GitHub Actions.

## Links

- **Website:** https://sendfinery.com/go/github
- **API docs:** https://api.sendfinery.com/docs
- **Pricing:** https://sendfinery.com/pricing
- **Support:** https://sendfinery.com/support
