# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.2.0 - 2027-01-01

### Features

- Add the `ispproxy` check, for proxy servers in a datacenter on addresses an internet provider registers or announces. It alerts staff unless you set `block` or `allow`, and needs a paid plan that includes it ([`490f9b0`](https://github.com/internetdata/minecraft-plugin/commit/490f9b02cafdb2406e59f2d96d3aae8eff9d0400))

### Fixes

- Let in a public proxy on a mobile carrier's IP address by default, as a residential or mobile proxy there already was. Thousands of phones share the address, and one in nine public proxies is on one. `proxy` on `block` alerts staff instead. To keep blocking them, set `block-phone-proxies: true` ([`d0f0ee3`](https://github.com/internetdata/minecraft-plugin/commit/d0f0ee3487f63bcac916fc18506ca606c7ac4184))

## 1.1.3 - 2026-12-29

### Fixes

- Tell staff once of a player who joins, or comes back, while a flood of made-up names arrives from the same address ([`e43b451`](https://github.com/internetdata/minecraft-plugin/commit/e43b4518546a685b706a634feb307104a07fe9d3), [`3c5c8b3`](https://github.com/internetdata/minecraft-plugin/commit/3c5c8b3548ac6ca20aa9b329ca6e6ad68c607441))

## 1.1.2 - 2026-12-28

### Fixes

- Tell staff of a player from a busy address once in ten minutes. Past a hundred names from one address, each reconnect of the next player was told again, and somebody who joined late was told of twice within seconds ([`ed80916`](https://github.com/internetdata/minecraft-plugin/commit/ed809168b3c063b5851c66e1b739377a939f84b0), [`45c7e42`](https://github.com/internetdata/minecraft-plugin/commit/45c7e42aad2826b6da6dd239657c7b810ddab846))

## 1.1.1 - 2026-12-28

### Fixes

- Tell staff how many joined in a flood from one address, and that more are joining. The count left out every player past the first five, and that line could go missing for ten minutes ([`0df2673`](https://github.com/internetdata/minecraft-plugin/commit/0df26735ebf3c2407cd9518d7b33cb39afadcbe6), [`78a0331`](https://github.com/internetdata/minecraft-plugin/commit/78a0331dc115129b570cd0338c513e1f0b506c58))
- On Velocity and BungeeCord, never look up a player who is in `bypass.txt` by name. Their address was sent as they connected ([`0df2673`](https://github.com/internetdata/minecraft-plugin/commit/0df26735ebf3c2407cd9518d7b33cb39afadcbe6))
- Write commands without a slash in the console of Velocity and BungeeCord, which doesn't take one ([`0df2673`](https://github.com/internetdata/minecraft-plugin/commit/0df26735ebf3c2407cd9518d7b33cb39afadcbe6), [`78a0331`](https://github.com/internetdata/minecraft-plugin/commit/78a0331dc115129b570cd0338c513e1f0b506c58))

## 1.1.0 - 2026-12-26

### Features

- Let in a player whose carrier's address is marked as a residential or mobile proxy, which one phone running a proxy app does to everyone behind it, and alert staff. `block-phone-proxies: true` blocks them ([`66a29d1`](https://github.com/internetdata/minecraft-plugin/commit/66a29d1fea10ab76ce6582024e725eb92cfabaf6))

### Fixes

- Tell staff of each player let in from an address that several share, up to five in ten minutes: they heard of the first alone ([`66a29d1`](https://github.com/internetdata/minecraft-plugin/commit/66a29d1fea10ab76ce6582024e725eb92cfabaf6)), ([`4ade68e`](https://github.com/internetdata/minecraft-plugin/commit/4ade68e800808cec1fd16d49f7c5ee966ce6c624))

## 1.0.12 - 2026-12-24

### Fixes

- A player on iCloud Private Relay or WARP is no longer refused as a proxy: the `relay` check alone decides ([`f9d0861`](https://github.com/internetdata/minecraft-plugin/commit/f9d0861a39aa65c24400ef55533de256dffb5902))
- With your key in `INTERNETDATA_API_KEY`, the console no longer asks you to sign in for a check your plan lacks ([`f9d0861`](https://github.com/internetdata/minecraft-plugin/commit/f9d0861a39aa65c24400ef55533de256dffb5902))

## 1.0.11 - 2026-12-06

### Fixes

- README and config.yml: a server with no key checks the basics, with no quota ([`94cac94`](https://github.com/internetdata/minecraft-plugin/commit/94cac9477b2be702b06697e355c0214c7a8b64c7))

## 1.0.10 - 2026-12-03

### Fixes

- A free key checks the basics on its quota, and a paid plan the rest ([`a208e25`](https://github.com/internetdata/minecraft-plugin/commit/a208e258884b57cba62b727bea8fbb07241fc11e))
  - Signing in to a free account checks countries, routing, Tor, privacy relays and anycast on your organization's quota, as a server with no key does on its own. VPNs, proxies, hosting networks, mobile networks and satellites need a paid plan. `/inetd status` reads the free plan's quota as it reads a paid plan's.

## 1.0.9 - 2026-12-01

### Fixes

- Take SDK 4.0.0: a capped lookup lets players in and logs an error ([`c9670b3`](https://github.com/internetdata/minecraft-plugin/commit/c9670b3ed55c80c7ec7796847cb2b0b32b9630d1))
  - Once your organization's lookups with every field are used up, a free key's for the day or a paid plan's cap, a login is a failed lookup: the player is let in (refused under `fail-closed`), and the console logs it as an error, with staff told in chat, once an hour. `/inetd check` still shows the basics and says logins aren't checked until the lookups reset.
- Say a key's lookups with every field are used up, naming no plan ([`449c460`](https://github.com/internetdata/minecraft-plugin/commit/449c460bb8905c1f2ce6e42483563ce464858846))
  - A free server past its day of full answers was told it had reached an overage cap. It's now told its organization's lookups with every field are used up, until they reset or until the cap is raised in Billing on a paid plan.
- A spent day without a key tells staff to sign in for a free key ([`af535bf`](https://github.com/internetdata/minecraft-plugin/commit/af535bf0c312e64ccda2be6358b0f42906921eb4))
  - Without a key, staff are told lookups are used up until midnight UTC, and that `/inetd login` signs in to a free account to keep checking.
- Count a free key's day of full lookups in /inetd status ([`e943454`](https://github.com/internetdata/minecraft-plugin/commit/e94345492d7ac3e899678ab349e6824fc9359ac0))
  - `/inetd status` and the line printed once signed in count today's lookups with every field and say when they reset, rather than a trial that ends for good.

## 1.0.8 - 2026-11-28

### Fixes

- Check hosting on a paid plan or a free key's full answers ([`aacaea2`](https://github.com/internetdata/minecraft-plugin/commit/aacaea2f8cd55afd8df79f8a42d36aa6b81ae31a))
  - Hosting networks are checked on a paid plan or a free key's full answers, with a warning otherwise. With no key the plugin no longer guesses hosting from the type of network, and `/inetd check` says hosting isn't in the plan.

## 1.0.7 - 2026-11-27

### Fixes

- /inetd status words the trial as a window, not a month ([`000b1a2`](https://github.com/internetdata/minecraft-plugin/commit/000b1a26e023e1309f5977dc20d09f19b8cf41ad))
  - On the free plan, `/inetd status` and the line the plugin prints once signed in read "used this month, resetting" a date. They now say how many lookups with every field the trial has used, and the day it ends.

## 1.0.6 - 2026-11-27

### Fixes

- Take SDK 3.0.0, and check carriers and satellites on a paid plan ([`b2cd320`](https://github.com/internetdata/minecraft-plugin/commit/b2cd320d1322be5355010b6d5cde5ff613992b86))
  - Without a key, every lookup had failed since 2026-11-26, letting players in unchecked. Carriers and satellites now need a paid plan or a signed-in server's trial.

## 1.0.5 - 2026-11-22

### Fixes

- Count a free key's trial by the month, with the day it resets ([`aed2dd2`](https://github.com/internetdata/minecraft-plugin/commit/aed2dd2d1a432742d9936cd27a62a0efc7e4db8c))

## 1.0.4 - 2026-11-20

### Fixes

- Say when the overage cap holds checks back ([`755b5c5`](https://github.com/internetdata/minecraft-plugin/commit/755b5c5f6407bfec1f16789c82ed1d0ad6844c19))

## 1.0.3 - 2026-11-20

### Fixes

- Messages, config and store text: the free trial without a count ([`30f90d0`](https://github.com/internetdata/minecraft-plugin/commit/30f90d024d16ae9080bf4b7d9f545eeee3881cbf))

## 1.0.2 - 2026-11-17

### Fixes

- Show the plan's name as the account serves it ([`1f2ff79`](https://github.com/internetdata/minecraft-plugin/commit/1f2ff794814717d415155a36b088d7e9fbaf0f9f))

## 1.0.1 - 2026-11-14

### Fixes

- Judge a privacy relay by relay alone, even on a hosting network ([`b6cdcc5`](https://github.com/internetdata/minecraft-plugin/commit/b6cdcc57d04f59aa3d2b38bc632b45217a138472))

## 1.0.0 - 2026-11-14

### Features

- The InternetData plugin for Minecraft servers: Paper, Spigot, Folia, Velocity and BungeeCord ([`ff43f86`](https://github.com/internetdata/minecraft-plugin/commit/ff43f862f7c8ee8a1c5f68a6bedd86602b6d1582))
