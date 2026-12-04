### Field notes: identity checks at work

I build KYC onboarding for a living, and FaceOnLive is the tool I have open most days. These are working notes, not documentation.

**What I use it for**
- A selfie plus an ID document, matched and checked in one flow
- Passports, national IDs, driver licences and residence permits
- Liveness checks that turn away a photo of a photo or a screen replay
- Face match between the selfie and the portrait on the document
- AML, PEP and sanctions screening during onboarding

**Things I have noticed**
- Glare and cropped document photos cause most of my retries. A short tip on screen before capture helps.
- Very old documents can fail, so I send them to a person.
- Poor lighting hurts liveness and face match alike.
- Identical twins are a known weak spot. Manual review stays in the loop.

**Habit**
I call it through the API on web and the SDK on mobile, and I keep a review queue for anything borderline.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=filipelindo2863-dot)