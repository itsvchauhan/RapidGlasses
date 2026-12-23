<p align="center">
  <img src="docs/banner.svg" alt="Smart glasses track two eyes as they follow a moving dot" width="100%">
</p>

After a hit to the head, the first minutes usually go unrecorded. RapidGlasses is a prototype that runs a short set of neurological checks on the spot, using a camera and spoken instructions.

> [!IMPORTANT]
> This is a prototype, not a medical device. It does not diagnose concussions.

## The check

```mermaid
flowchart LR
  A[Hear 5 words] --> B[Balance<br/>20 s]
  B --> C[Follow the dot<br/>15 s]
  C --> D[Turn your head,<br/>eyes on the dot<br/>20 s]
  D --> E[Which words<br/>did you hear?]
```

The camera tracks head sway throughout, and a live heart rate shows in the corner.

## What works today

| Part | Status |
| --- | --- |
| Guided check with spoken instructions | Working |
| Live head-sway tracking with MediaPipe | Working |
| Live heart rate with Presage SmartSpectra | Working, shown but not saved |
| Pupil tracking with OpenCV | Working as a separate tool |
| Report for clinicians | Layout built |
| Scoring the tests and feeding the report | Next step |

## Run it

You need Python 3.9 to 3.12 and a webcam.

```bash
git clone https://github.com/itsvchauhan/RapidGlasses.git
cd RapidGlasses
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python secondcheck.py
```

Leave that running and open `index.html` in your browser. Spoken instructions need an ElevenLabs key and heart rate needs a Presage key. [SETUP.md](SETUP.md) covers both.

## Built with

Python, Flask, OpenCV, MediaPipe, Node.js, Presage SmartSpectra and ElevenLabs.

For every file, endpoint and known issue, see the [technical map](docs/TECHNICAL_MAP.md).

## Team

[VynavinV](https://github.com/VynavinV), [ccrazykingjosh](https://github.com/ccrazykingjosh) and [Vansh Chauhan](https://github.com/itsvchauhan)
