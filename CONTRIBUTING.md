# Adding a name system

1. Add one file, `names/<short-name>.json`, in this shape:

```json
{
  "name": "Example Name Service",
  "tlds": [".example"],
  "chain": "Ethereum",
  "website": "https://example.domains",
  "status": "requested",
  "how": "Where a name's website lives and how to read it: the contract or API, the record key, and whether the content is on IPFS, Arweave or a plain web address."
}
```

2. Add a row for it to the table in `README.md`, with `requested` in the last column.
3. Open a pull request. One name system per pull request.

`status` is one of:

- `opens`: Webboos opens the name's website.
- `info-page`: Webboos shows an info page about the name.
- `requested`: listed, resolver not built yet. Use this for a new entry.

The more exact `how` is, the sooner the resolver can be built: a public read-only API or a contract address with the method to call is ideal. Links to your documentation are welcome. Do not include API keys.

If you maintain a name system that is already listed and something about it is wrong or has changed, a pull request that fixes it is just as welcome.
