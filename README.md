# rivet-amf

AMD's video circuits, through the AMF runtime, for
**[rivet](https://github.com/safewords/rivet-transcoder)**. Imported as `amf`.

- **`amf::AmfEncoder`**: H.264 and H.265 on every card that AMF drives, AV1 on
  RDNA 3 and newer.
- **`amf::AmfDecoder`**: H.264, HEVC, VP9 and AV1, 8 and 10 bits. What a card
  has is asked of the runtime (`amf::decode::probe_decode_caps`).

On Linux an old card needs the right version. An RX 550 (Polaris 12) decodes H.264
and H.265 with AMF 26.20 over Mesa's Vulkan driver, and encodes H.264 with AMF
1.4.29 or 1.4.32 over AMD's own. Those two decode wrongly without an error, so a
runtime older than 1.4.34 is not decoded with there.

They are an `Encoder` and a `Decoder` of `rivet-backend`. The runtime is loaded
at run time (`libamfrt64.so.1`, `amfrt64.dll`): there is no SDK to install, and
it builds on Linux, Windows and macOS. On a host with several AMD cards, the
one asked for is opened by its PCI slot.

What a card's circuits refuse is not handled here. `rivet-codec` tries the next
way, and rivet's codecs on the card's compute units are not part of this crate.

The feature `stand-in` is for tests: libraries that take the place of AMF and
of Vulkan, so that all but the chip is tested without a card.

[How the crates fit together](https://github.com/safewords/rivet-transcoder/blob/develop/docs/crates.md)

## Committing

Formatting, clippy (with its pedantic lints) and the tests are checked before
a commit, so that what is pushed has passed them. Turn the hook on once in
each clone:

```sh
git config core.hooksPath .githooks
```

It runs the commands in [`.githooks/checks`](.githooks/checks) when a commit
stages something they could judge, and refuses the commit at the first that
fails.
