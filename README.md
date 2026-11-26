# Open AML: emergency location for Google-free phones

**Status:** proposal. I have applied to the [Prototype Fund](https://prototypefund.de) (German Federal Ministry of Research funding for open source) in November 2026, to build this from June to November 2027. The design is done. no code is published yet. Feedback is welcome in the issues.

## The problem

When someone calls 112 from a normal Android phone or an iPhone, the phone quietly sends its position to the emergency centre. This is called Advanced Mobile Location (AML). Rescuers then know where the caller is, often to within a few metres. EU law asks for this location wherever it is available.

On Android, AML is part of Google Play Services. It is closed source and is not in the Android Open Source Project. Phones running Android without Google, such as LineageOS, /e/OS, iodéOS or CalyxOS, therefore send no location when their user calls 112. A person in an emergency on one of these phones is harder to find than anyone with a stock phone. That is about 40,000 LineageOS phones in Germany alone, and 1.8 million worldwide.

Users have asked for this on the [/e/OS](https://community.e.foundation/t/e-os-and-google-android-emergency-location-service-els/73024) and [iodé](https://community.iode.tech/t/safety-mobile-net-functions/7921) forums. The [GrapheneOS forum](https://discuss.grapheneos.org/d/22208-location-services-for-emergency-calls) confirms the feature is not in AOSP.

## Existing work

Open AML code already exists, but none of it is ready for real use yet. [CipherAML](https://github.com/CipherOS/CipherAML) is source-available (its licence does not let other systems ship it), covers seven countries and has not been tested with an emergency centre. microG is also working on AML. I want to take the open AML that exists and make it real: a version distributions may ship, Germany covered, good positions without Google, and tests with a real emergency centre. Where licences allow, I build on existing code and contribute back.

## What I will build

- **A system app for Google-free Android.** A privileged system app (Kotlin/Java, Android 14+) that LineageOS, /e/OS and iodéOS can add to their builds.
- **The standard message.** It implements ETSI TS 103 625: during an emergency call it sends the phone's position by SMS and HTTPS, in the format emergency centres already receive from other phones.
- **Only during an emergency call.** It runs for the call and for nothing else, and leaves no trace on the phone. At all other times the phone's privacy settings stay exactly as the user set them.
- **Only to authorised endpoints.** It sends only to endpoints authorised by each country's national AML operator.
- **Country rules.** Germany first (three messages at 0, 15 and 30 seconds, SMS and HTTPS), then each country that shares its endpoint. Dual SIM, foreign SIMs and roaming included.
- **Positions without Google.** Assisted GPS from the start of the call, the last known position, Wi-Fi positions learned on the phone and an emergency Wi-Fi scan.
- **An open test kit.** It checks messages against the standard and the country rules, so maintainers can test builds without dialling 112.

## Safety first

A bug here could matter in a real emergency. The app is never tested against a live 112 endpoint without the agreement of the emergency service concerned. Tests run in consultation with ILS Freiburg, which hosts Germany's national AML endpoint.

## Support

- **FVLST** (Fachverband Leitstellen, the association of German emergency control centres) and **EENA** (the European Emergency Number Association) support the project in signed letters to the Prototype Fund.
- **iodé** plans to review the code, test it on its devices and consider shipping it.
- The **Björn Steiger Stiftung** welcomes its aim.
- LineageOS developers invited me to submit the app for evaluation.

## Plan

June to November 2027: code base and first build on LineageOS test phones. Germany profile checked by the test kit; dual SIM, foreign SIMs and roaming; test calls in consultation with ILS Freiburg, packages for LineageOS, /e/OS and iodéOS, results report.

All code will be published under the Apache-2.0 licence, the same as AOSP and microG.

## Contact

Baptiste Bohelay, developer based in Berlin. contact@lebaptiste.com

English, Deutsch, français.
