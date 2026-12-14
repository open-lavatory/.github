<p align="center">
  <a href="https://openlv.sh">
    <picture>
      <source srcset="https://raw.githubusercontent.com/v3xlabs/open-lavatory/refs/heads/master/docs/public/openlv_logo_dark.svg" media="(prefers-color-scheme: dark)">
      <img src="https://raw.githubusercontent.com/v3xlabs/open-lavatory/refs/heads/master/docs/public/openlv_logo_light.svg" alt="Open Lavatory" width="auto" height="60">
    </picture>
  </a>
</p>

<p align="center">
  Secure peer-to-peer connectivity between dApps and wallets
</p>

<p align="center">
    <a href="https://openlv.sh"><img src="https://img.shields.io/badge/Documentation-openlv.sh-orange?style=flat" alt="Documentation: openlv.sh"></a>
    <a href="#"><img src="https://img.shields.io/badge/Status-In%20Development-blue?style=flat" alt="Status: In Development"></a>
    <a href="#"><img src="https://img.shields.io/badge/Translations-9-blue?style=flat&color=4bdbe3" alt="Translations: 9"></a>
    <a href="#"><img src="https://img.shields.io/badge/License-LGPL--3.0-hotpink?style=flat" alt="License: LGPL-3.0"></a>
</p>

---

## Features

- Privacy-first, end-to-end encrypted, no metrics, no tracking
- No central dependency, rather a variety of [signaling layers](https://openlv.sh/api/signaling)
- Peer-to-peer transport via WebRTC (or other [transport layers](https://openlv.sh/api/transport))
- Reuse of existing infrastructure and p2p standards
- User control over connection & configuration

## Documentation

Read [the documentation](https://openlv.sh) for how it works, how to use it, and more.
Or [read it directly on github](https://github.com/open-lavatory/open-lavatory/tree/master/docs).

## Implementations

### <img src="https://raw.githubusercontent.com/open-lavatory/.github/master/profile/assets/typescript.svg" width="24" height="24" alt="" > Typescript

<table>
<tr>
<th align="left" width="321px">Building blocks</th>
<th align="left" width="321px">
Wallet side
<a href="https://www.npmjs.com/package/@openlv/session">
<img src="https://img.shields.io/npm/v/@openlv/session.svg?color=green" align="right"/>
</a>
</th>
<th align="left" width="321px">
dApp side
<a href="https://www.npmjs.com/package/@openlv/connector">
<img src="https://img.shields.io/npm/v/@openlv/connector.svg?color=green" align="right"/>
</a>
</th>
</tr>
<tr>
<td>Used by both sides</td>
<td><code>pnpm add @openlv/session</code></td>
<td><code>pnpm add @openlv/connector</code></td>
</tr>
<tr>
<td valign="top">
  
[**@openlv/signaling**](https://github.com/open-lavatory/open-lavatory/tree/master/packages/signaling)<br>
<code>mqtt</code>, <code>ntfy</code>, <code>nostr</code>

[**@openlv/transport**](https://github.com/open-lavatory/open-lavatory/tree/master/packages/transport)<br>
<code>webrtc</code>

[**@openlv/core**](https://github.com/open-lavatory/open-lavatory/tree/master/packages/core)<br>
Shared protocol types and helpers
</td>
<td valign="top">

[**@openlv/session**](https://github.com/open-lavatory/open-lavatory/tree/master/packages/session)<br>
Low-level session API for wallets

[**@openlv/react-native**](https://github.com/open-lavatory/open-lavatory/tree/master/packages/react-native)<br>
Lightweight React Native <code>@openlv/session</code> wrapper
</td>
<td valign="top">

[**@openlv/connector**](https://github.com/open-lavatory/open-lavatory/tree/master/packages/connector)<br>
Wagmi connector for dApps

[**@openlv/provider**](https://github.com/open-lavatory/open-lavatory/tree/master/packages/provider)<br>
EIP-1193 injectable provider

[**@openlv/modal**](https://github.com/open-lavatory/open-lavatory/tree/master/packages/modal)<br>
UI, Components, the experience
</td>
</tr>
</table>

---

<table>
<tr>
<td width="321px" valign="top">
<br />
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/open-lavatory/.github/master/profile/assets/rust_dark.svg">
<img src="https://raw.githubusercontent.com/open-lavatory/.github/master/profile/assets/rust.svg" width="32" height="32" alt="">
</picture>

### Rust <a href="https://crates.io/crates/openlv"><img src="https://img.shields.io/crates/v/openlv?label=crates.io&color=000000" alt="crates.io" align="right"></a>

```sh
cargo add openlv
```

[`openlv`](https://crates.io/crates/openlv) & [`openlv-ffi`](https://crates.io/crates/openlv-ffi) bindings

<p align="right"><a href="https://github.com/open-lavatory/openlv-rs">source</a></p>
</td>
<td width="321px" valign="top">
<br />
<img src="https://raw.githubusercontent.com/open-lavatory/.github/master/profile/assets/dart.svg" width="32" height="32" alt="">

### Dart <a href="https://pub.dev/packages/openlv"><img src="https://img.shields.io/pub/v/openlv?label=pub.dev&color=0175C2" alt="pub.dev" align="right"></a>

```sh
dart pub add openlv
```

[`openlv`](https://pub.dev/packages/openlv) bindings for flutter & dart

<p align="right"><a href="https://github.com/open-lavatory/openlv-dart">source</a></p>
</td>
<td width="321px" valign="top">
<br />
<img src="https://raw.githubusercontent.com/open-lavatory/.github/master/profile/assets/react.svg" width="32" height="32" alt="">

### React-native <a href="https://www.npmjs.com/package/@openlv/react-native"><img src="https://img.shields.io/npm/v/@openlv/react-native.svg?color=green" alt="npmjs.org" align="right"></a>

```sh
pnpm add @openlv/react-native
```

[`@openlv/react-native`](https://www.npmjs.com/package/@openlv/react-native) for react-native

<p align="right"><a href="https://github.com/open-lavatory/open-lavatory">source</a></p>
</td>
</tr>
</table>
