# BABANE Support

BABANE is a macOS app that runs translation models locally on Apple Neural
Engine and exposes an OpenAI-compatible API for clients such as Immersive
Translate.

## Get Help

Please [open an issue](../../issues) in this repository to report a bug,
ask a question, or request a feature. Search existing issues first in case
your question has already been answered.

Read the [privacy policy](https://fqx.github.io/BABANE-support/privacy/).

## FAQ

**Where do the translation models come from?**
BABANE downloads models on demand via Apple's Background Assets framework;
they are not bundled with the app.

**Does BABANE send my text anywhere?**
No. Inference runs entirely on-device using the Apple Neural Engine.

**What port does the local server use?**
The local API listens on `http://127.0.0.1:22263` by default.
