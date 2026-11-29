# drop
Script to upload files to a variety of filehostings using curl and netcat

## dependencies

* curl
* netcat (only for termbin)

## filehostings list

| service | size limit | expires |
|---|---|---|
| [temp.sh](https://temp.sh/) | 4 GiB | 3 days |
| [0x0.st](https://0x0.st/) | 512 MiB | 30 days – 1 year |
| [x0.at](https://x0.at/) | 1 GiB | 3 – 100 days |
| [uguu.se](https://uguu.se/) | 128 MiB | 3 hours |
| [catbox.moe](https://catbox.moe/) | 200 MiB | 2 years (without activity) |
| [file.io](https://file.io/) | 4 GiB | 14 days |
| [tmpfile.link](https://tmpfile.link/) | 100 MiB | 7 days |
| [tmpfiles.org](https://tmpfiles.org/) | 100 MiB | 24 hours |
| [onlyfiles.com](https://onlyfiles.com/) | 100 MiB | permanent |
| [gtrxac.fi](http://gtrxac.fi/) | 10 MiB | 1 hour |
| [qu.ax](https://qu.ax/) | 256 MiB | permanent (default) |
| [f.ohmu.pw](https://f.ohmu.pw/) | 512 MiB | unknown |
| [buzzheavier.com](https://buzzheavier.com/) | no limit | 30 downloads / 60 days |
| [vikingfile.com](https://vikingfile.com/) | no limit | unknown |
| [termbin](https://termbin.com/) | — | — |

## usage

```sh
$ drop --help
-> usage: drop <filehost> <file> [options]

-> filehost list:
->   temp.sh          limit: 4 GiB    expires: 3d
->   0x0.st           limit: 512 MiB  expires: 30d–1y
->   x0.at            limit: 1 GiB    expires: 3d–100d
->   uguu.se          limit: 128 MiB  expires: 3h
->   catbox.moe       limit: 200 MiB  expires: 2y (without activity)
->   file.io          limit: 4 GiB    expires: 14d
->   tmpfile.link     limit: 100 MiB  expires: 7d
->   tmpfiles.org     limit: 100 MiB  expires: 24h
->   onlyfiles.com    limit: 100 MiB  expires: permanent
->   gtrxac.fi        limit: 10 MiB   expires: 1h
->   qu.ax            limit: 256 MiB  expires: permanent (default)
->   f.ohmu.pw        limit: 512 MiB  expires: unknown
->   buzzheavier.com  limit: none     expires: 30 downloads / 60 days
->   vikingfile.com   limit: none     expires: unknown
->   termbin

-> run 'drop <filehost> --help' for service-specific options.

# Upload a file
$ drop catbox.moe photo.png
-> https://files.catbox.moe/abc123.png

$ drop vikingfile.com archive.zip
-> https://vikingfile.com/f/TPRSfLvcIu

# See per-service options
$ drop 0x0.st --help
-> $ drop 0x0.st <file>                                        upload file
-> $ drop 0x0.st <url>  --remote-url                           upload from URL
-> ...

# See version
$ drop --version
-> drop 0.2-rc3
```

## todo

- [ ] add more hostings
- [ ] further develop catbox.moe (albums, account uploads)

## license

MIT License
