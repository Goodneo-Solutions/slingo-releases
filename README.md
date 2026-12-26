# sLingo SDKs

sLingo is Superroute's SDK for translation of work instructions: codes, numbers, units, negation and glossary terms are compared with the source. PDF and Office files can be translated through a sLingo server.

[Download the current release](https://github.com/Goodneo-Solutions/slingo-releases/releases/latest). Check the archives against its SHA256SUMS.

- **Web**: `npm install https://github.com/Goodneo-Solutions/slingo-releases/releases/download/0.1.1/superrouteca-slingo-0.1.1.tgz`
- **Flutter**: extract `slingo_flutter-0.1.1.zip` beside your app's `pubspec.yaml` and run `flutter pub add slingo_flutter --path ./slingo_flutter`.
- **Languages**: English, Chinese (simplified and traditional), French, German, Spanish, Italian, Dutch, Portuguese, Serbian, Hungarian, Polish, Slovak and Czech.
- **Contents**: A small phrasebook in the 14 languages is included, no translation model and no server. Use the translation of the browser or phone, an engine of your own, or a sLingo server.
- **Privacy**: Text leaves the device only when your policy sets `allowTransfer`. The SDK stores nothing.
- **State of 0.1.1**: The checks find changed fields. They do not prove that a translation is right. Always show the original. Not verified on a phone.

Guide: https://open.superroute.ca/developer/slingo

The [Superroute SDK License](LICENSE) applies. GitHub's automatic source archives contain only this information.
