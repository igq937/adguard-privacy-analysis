# Is AdGuard Safe? What It Can See, What It Collects, and Which Version You Should Trust

Yes, AdGuard is safe to use for most people, provided you download it from AdGuard’s official store or official project repositories and set up HTTPS filtering, DNS logging, and telemetry thoughtfully. The important distinction is between the ad blocker and the rest of the AdGuard product family. AdGuard Ad Blocker, AdGuard DNS, AdGuard Home, and AdGuard VPN do not handle your data in the same way, so a “no logs” statement about one product should never be treated as a promise about another.

AdGuard Ad Blocker is the easiest product to recommend. Its main filtering happens locally, its legal company is identifiable, and its optional reporting is distinguishable from the core service. It is also more powerful than a browser extension, which means you are giving it more access to your device and network traffic.

One disclosure before the buying options: this article contains affiliate links. If you buy through one, I may receive a commission at no extra cost to you. That does not change my recommendation below—especially the parts where I suggest keeping AdGuard VPN separate or sticking with the free extension.

## AdGuard prices and plans

These are the AdGuard Ad Blocker options to compare before buying. Prices can change, and taxes or checkout promotions may alter the final amount, so confirm the total and renewal terms on the payment page before submitting it.

| Plan | Current price and billing | Devices and key differences | Where to get it |
| --- | --- | --- | --- |
| Browser Extension — Free | $0 | Blocks ads and trackers inside supported browsers. It does not protect other apps or provide the full system-wide feature set. | [ Get the free AdGuard Browser Extension](https://adguard.com?aid=138859) |
| Personal — Annual | About $29.88 per year, equivalent to $2.49/month billed annually | Up to 3 devices; system-wide blocking and premium features on supported Windows, macOS, Android, and iOS devices | [ Choose the Personal plan](https://adguard.com?aid=138859) |
| Personal — Lifetime | $79.99 one-time | Up to 3 devices, with no annual renewal for the lifetime licence | [ Buy a Personal lifetime licence](https://adguard.com?aid=138859) |
| Family — Annual | About $65.88 per year, equivalent to $5.49/month billed annually | Up to 9 devices; otherwise essentially the same premium feature set as Personal | [ Choose the Family plan](https://adguard.com?aid=138859) |
| Family — Lifetime | About $169.99 one-time | Up to 9 devices; the lifetime option for a larger household | [ Buy a Family lifetime licence](https://adguard.com?aid=138859) |

Premium features have also been offered with a **14-day trial**, which is the sensible route if you are unsure about app compatibility or HTTPS filtering on your setup.

Pay particular attention to the refund wording shown in **your** checkout. AdGuard’s promotional and sales materials have not always displayed identical refund windows, including 30-day and 60-day money-back language. The terms on your actual order page and receipt should be the ones you rely on—not a review’s summary. For an annual plan, check the renewal amount as well as the first-year price. A lifetime licence is the cleaner choice if you have already tested the app and want to avoid renewal billing altogether.

## Why AdGuard is generally safe

### There is an identifiable company behind it

The developer is **Adguard Software Limited**, registered in Limassol, Cyprus, with a published legal address, privacy contact, support channel, and security-reporting route. Cyprus is in the European Union, so the company operates within an EU data-protection environment.

The product history is long enough to be relevant. AdGuard has developed ad-blocking and privacy products since **2009**, and the company says its products are used by more than **160 million people**. Popularity is not proof of security, but this is not an anonymous extension uploaded by an unidentifiable account.

AdGuard also maintains public code repositories for important components, including browser extensions, filter lists, the iOS app, AdGuard Home, and desktop and Android app source code. Public code does not mean every release has been independently audited. It does make behaviour easier to inspect than it would be with closed, opaque software.

### Core filtering happens on your device

AdGuard states that its main ad-blocking apps filter supported traffic locally rather than sending your browsing through its servers. On Android, the full app creates a **local VPN interface** on the phone. That sounds like traffic is being sent to a VPN provider, but in this case the VPN tunnel terminates on your own device so AdGuard can inspect and filter traffic there. It is not the same arrangement as connecting to AdGuard VPN.

For phishing and malware warnings, AdGuard also describes using hash prefixes rather than receiving a readable list of every URL you visit. In its desktop applications, security checks can cover both pages and objects loaded on them; browser extensions use a narrower lookup approach for visited pages.

The practical result is that AdGuard can perform its core job without needing a copy of your complete browsing history. “Local” does not mean “never contacts a server,” though. It still needs to check licences, download app and filter updates, and send support information if you ask it to.

### The extension’s normal network activity is limited and explainable

The browser extension privacy notice provides a useful example of what “local filtering” looks like in practice. When checking for filter updates, it can send:

- browser language;
- application identifier;
- extension version.

AdGuard says this update-check data is not stored as such, but aggregated anonymously to count active users.

The option to send filter-usage statistics is **disabled by default**. If you deliberately enable it, the extension periodically sends the filter-list ID, rule text, and how often that rule was triggered. That information helps identify rules that are rarely used. It is not simply a complete log of websites you visited, but it is still optional reporting you should only turn on if you want to contribute.

Other collections have clear functions:

- Creating an account can involve an email address, authentication information, activated devices, and licence status.
- Sending a support report can share configuration and diagnostic details needed to investigate the problem.
- Optional technical or interaction reporting, where offered, is separate from core filtering.

That is why “AdGuard collects no data” would be inaccurate, while “AdGuard needs a narrow set of operational data and offers meaningful opt-outs” is closer to the truth. Review a diagnostic file before attaching it to a support ticket, and turn off reporting you do not use.

## The part that deserves real attention: HTTPS filtering

AdGuard’s ability to filter secure websites—and to remove ads inside some non-browser apps—depends on **HTTPS filtering**. To do this, it installs a local certificate authority on your device. The app can then act as an intermediary for supported encrypted connections: inspect the request, apply filtering rules, check the remote connection, and deliver the result to you.

This is not automatically dangerous. It is documented functionality, and AdGuard says inspected content is not collected or stored. You can also choose which apps and websites receive HTTPS filtering.

The risk comes from scope. A trusted local certificate authority is powerful. If you leave it enabled everywhere, you have given the filtering app a central position in connections you may prefer to leave untouched. A badly configured exclusion or a compromised installation source matters more than the theoretical risk of ordinary local ad blocking.

A sensible setup is simple:

1. Install the certificate only through the genuine AdGuard app.
2. Exclude sensitive categories such as banking, health services, and work systems that do not function cleanly.
3. When one site breaks, exclude that site or app instead of disabling all protection.
4. If you stop using HTTPS filtering, remove AdGuard’s certificate from the device’s trusted store.
5. Never ignore a browser certificate warning merely to keep ads blocked.

There was also a concrete maintenance lesson from the eMudhra certificate issue. Patched AdGuard versions skip HTTPS filtering on affected sites so the browser can validate the connection and display its own warning. AdGuard’s guidance for people still running the **Windows 7.x app** was to install **7.22.10 manually** from the official GitHub release, because its built-in updater did not deliver that version. For **8.x**, the guidance was **8.0.3 or newer**. If you maintain an older Windows installation, that version number is worth checking directly.

## Is AdGuard a security program? Only within narrow limits

AdGuard’s phishing and malware protection is useful. It maintains a database of fraudulent, phishing, and malicious domains, updates it as threats are identified, and can warn or block you before a dangerous page loads. Even a page with only some dangerous elements can trigger a check.

But AdGuard explicitly states that it is **not an antivirus**. It cannot be relied upon to stop every malware download, remove an infection already on your device, or protect you from a malicious file you deliberately open. Keep a reputable security tool and your operating system’s protections in place.

It also will not block everything. Default filters already remove a large proportion of banners, pop-ups, and tracking scripts, but some ads require additional filter lists. Results depend on the platform:

- The full Android app can filter other apps and can sometimes handle ads inside the YouTube app with HTTPS filtering enabled.
- On iOS, AdGuard primarily works as a Safari content blocker, with DNS-based protection available for broader coverage. It cannot provide the same deep app filtering as Android.
- Watching YouTube in Safari on iOS is a different situation from expecting the iOS app to filter every connection inside the official YouTube app.
- Browser extensions protect their browser, not unrelated desktop programs.

None of those limitations make AdGuard unsafe. They matter because an annoyed user who expects complete coverage may start adding random filters, disabling exclusions, or installing repackaged APKs from questionable sites. That is where avoidable risk enters.

## DNS, AdGuard Home, and VPN need separate answers

### AdGuard DNS

Personal AdGuard DNS is a cloud service, so it occupies a different trust position from on-device filtering. Its dashboard can store query records that include request details, device names, and dates. An anonymised part of the incoming IP address may also be included when that option is enabled.

You can turn query logging off in account settings. Do that if you are using Personal DNS and do not need the dashboard history. Also remember that any cloud DNS provider sees DNS queries sent to it; choosing a different DNS service changes which company occupies that position.

### AdGuard Home

AdGuard Home runs on hardware you control, such as a server, computer, or router. Its query logs are stored on that machine, and you control retention. This gives you more control over local records.

It does not eliminate every outside party. Home still sends DNS queries to the upstream resolver you configure. Privacy depends on that resolver, your network exposure, and your own log-retention settings. An open AdGuard Home administrative interface exposed carelessly to the internet is a very different thing from a private installation on a home network.

### AdGuard VPN

Do not judge AdGuard VPN by AdGuard Ad Blocker’s privacy design. VPN traffic is routed through a provider’s servers, so server-side logging, account data, software updates, and jurisdiction all become central.

AdGuard VPN’s TrustTunnel protocol uses TLS with HTTP/2 or HTTP/3. AdGuard published TrustTunnel reference client and server code in **January 2026**, which makes the protocol more inspectable. Open source is welcome, but it is not an independent audit of production servers.

Its Android app also passed an outside security assessment in **2025**. Again, that is positive evidence about that app assessment—not verification of the server-side no-logs promise. As reflected in recent independent VPN reviews, AdGuard VPN still lacked a published independent no-logs audit that would let reviewers verify what production VPN servers retain.

Ownership transparency also receives less praise than the ad blocker’s company identification. Independent reviews note that AdGuard originated in Russia and that the company says most staff left Russia in 2022; they also raise concerns about non-public shareholder information. Your current contracting entity and privacy policy remain important, but readers seeking exceptionally detailed corporate ownership disclosure may find other VPN providers easier to assess.

My conclusion is not that AdGuard VPN records your browsing. It is that “no logs” remains a vendor statement until independent controls testing supports it more broadly. If a no-logs VPN is the main reason you are paying, I would not treat AdGuard VPN as an automatic first choice. Use the ad blocker for ad blocking, and evaluate a VPN on its own evidence.

## The biggest real-world risk is where you download it

If someone installs a cracked licence, a repackaged APK, or a clone from a download portal, “Is AdGuard safe?” is no longer the right question. The installer may not be AdGuard at all.

Use the official AdGuard store for paid apps and the official extension store listing for the extension. For Android, the full AdGuard app has traditionally been distributed directly from AdGuard rather than as the full version on Google Play, because Google Play restrictions limit that type of filtering functionality. A direct APK download can be legitimate; a “modded premium” APK from a forum is a different proposition.

During installation, pay attention to three things:

- The developer or publisher name should match AdGuard’s genuine software.
- Avoid download portals that wrap an installer in their own launcher or offer unrelated bundled software.
- Update through AdGuard’s own update mechanism or its official release pages, not an unsolicited pop-up or a “driver updater” bundle.

When enabled, phishing and malware protection adds a worthwhile layer. On Mac, it is in the Security settings; on Windows and Android, look for Browsing Security; in the browser extension, enable Phishing and malware protection. On iOS, AdGuard points users to Safari security filters and DNS protection rather than a single equivalent module.

## Settings I would use on day one

You do not need to make AdGuard less effective to make it more private. I would start with these choices:

- **Keep core ad and tracker filtering on.** This is the product’s main job.
- **Turn on phishing and malware protection.** Remember that it is a warning layer, not antivirus coverage.
- **Leave optional filter-statistics reporting off** unless you specifically want to help improve filter rules.
- **Disable unnecessary technical or interaction telemetry** where the product exposes that choice.
- **Turn off DNS query logging** in Personal AdGuard DNS if you do not use its history dashboard.
- **Keep DNS retention short** in AdGuard Home unless you have a reason to retain more.
- **Use HTTPS filtering selectively.** Exclude sensitive sites and incompatible apps instead of forcing everything through inspection.
- **Create narrow exceptions.** Reproduce a broken page, inspect recent activity, and relax only the relevant rule or domain.
- **Keep AdGuard, filters, and your browser updated.** If you run an old Windows branch, check whether manual updating is required.
- **Keep VPN routing separate in your mental model.** If a site fails, decide whether filtering or VPN routing caused it instead of changing both at random.

Diagnostic reports deserve one extra habit: open them before sending when the format allows. They are most useful for troubleshooting precisely because they can contain more configuration detail than ordinary app operation needs.

## Which version is right for you?

Choose the **free Browser Extension** if you only care about ads and trackers in one browser, want the smallest trust footprint, and do not need app-wide blocking. It is a sensible permanent solution, not merely a trial. Its limitation is coverage, not that it is inherently the “unsafe” edition.

Choose **AdGuard for Windows or Mac** if you want system-wide filtering and more control over app and website rules. This is where HTTPS filtering and certificate management deserve the most deliberate setup.

Choose the **full Android app from AdGuard’s official source** if you want filtering beyond Safari-like browser restrictions and understand local VPN mode. It provides deeper app filtering than the iOS version, but gives the app a more privileged position on the phone.

Choose **AdGuard for iOS** primarily for Safari content blocking and DNS-based privacy. Do not buy it expecting complete filtering of every iOS app.

Choose **Personal** for up to three devices. A lifetime licence is good value for someone who has tested compatibility and plans to keep using it; annual billing is easier if you prefer a lower initial commitment and do not mind renewal terms.

Choose **Family** only when its nine-device allowance is actually useful. Paying for six unused device slots is not a safety feature.

## My verdict

AdGuard Ad Blocker earns a **yes on safety** with normal, careful configuration. The strongest evidence is local filtering, a named company and privacy controller, public repositories and filters, limited update-check data, optional reporting that is distinguishable from core service data, and selective control over HTTPS inspection.

The qualifications are just as clear: AdGuard is not an antivirus, does not block every ad on every platform, and does not hide your public IP address by itself. Its cloud DNS can log queries unless you change the settings. Its VPN should be assessed separately, especially because its no-logs assurance is not equivalent to an independently verified server-side audit.

If what you want is an ad blocker and tracker blocker, start with the free extension or test the full app before paying. Once you know it works well with your browsers, banking sites, and everyday apps, you can buy with much less chance of needing a refund.

[👉 Try AdGuard or choose your licence on the official site](https://adguard.com?aid=138859)
