### Mohamed Zwanski · offensive security researcher, Tunis

I hunt bugs in real software and send the fix upstream. Co-founder of [Vulzero Cybersecurity](https://vulzero.cc). Bug bounty on [HackerOne](https://hackerone.com/zwanski) and [Bugcrowd](https://bugcrowd.com/zwanski).

**Upstream fixes**

| Project | What | PR |
|---|---|---|
| php/php-src | Use-after-free in compound assignment when user code modifies the container (GH-26089) | [#26234](https://github.com/php/php-src/pull/26234) |
| php/php-src | `mb_strcut()` splitting UTF-16 surrogate pairs + pointer overflow | [#26235](https://github.com/php/php-src/pull/26235) |
| aws/s2n-tls | Ignore unknown client ciphersuites when checking ChaCha20 boosting | [#6246](https://github.com/aws/s2n-tls/pull/6246) |
| cloudflare/boring | Check `*_set_ex_data` failure instead of leaking the value | [#637](https://github.com/cloudflare/boring/pull/637) |
| protocolbuffers/protobuf | Deterministic `FindFieldByLowercaseName`, `AllowUnknownExtension`, custom-option import use | [#32114](https://github.com/protocolbuffers/protobuf/pull/32114) · [#32122](https://github.com/protocolbuffers/protobuf/pull/32122) · [#32127](https://github.com/protocolbuffers/protobuf/pull/32127) |
| google/brotli | 32-bit bucket starts for the custom dictionary LUT | [#1659](https://github.com/google/brotli/pull/1659) |
| google/oss-fuzz | CIFuzz: stop listing GitHub items at the first empty page | [#16792](https://github.com/google/oss-fuzz/pull/16792) |
| BishopFox/sliver | Embedded docs search relevance (merged) | [#2396](https://github.com/BishopFox/sliver/pull/2396) |
| nextcloud/server | Keep building the calendar search index when one object fails | [#68147](https://github.com/nextcloud/server/pull/68147) |

**Tools**

- [racepwn](https://github.com/zwanski2019/racepwn): HTTP/2 single-packet race-condition harness (last-byte sync)
- [ssrfmap](https://github.com/zwanski2019/ssrfmap): blind SSRF detection with Interactsh OAST correlation
- [subtak](https://github.com/zwanski2019/subtak): subdomain takeover verification with CNAME-chain resolution
- [routez](https://github.com/zwanski2019/routez): API route fuzzer + recon playbook console, single Go binary
- [signal-hunter](https://github.com/zwanski2019/signal-hunter): BLE tracker, cell tower and Wi-Fi threat detection

[zwanski.bio](https://zwanski.bio) · [X](https://x.com/zwanski_m) · [LinkedIn](https://www.linkedin.com/in/zwanski/)
