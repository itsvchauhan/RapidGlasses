<p align="center">
  <img src="docs/animations/banner.svg" alt="Smart glasses track two eyes as they follow a moving dot" width="100%">
</p>

**RapidGlasses checks for warning signs right after a hit to the head.** The first few minutes usually go unrecorded, so this prototype uses a camera and spoken instructions to guide someone through a short check on the spot.

**Top 8 of 120 teams** at [Hack the 6ix 2026](https://devpost.com/software/rapidglass), built by a team of three in July 2026. This is my fork of the [original repo](https://github.com/VynavinV/RapidGlasses).

> [!IMPORTANT]
> This is a prototype, not a medical device. It does not diagnose concussions.

## How it works

<img src="docs/animations/check.svg" alt="The five steps: listen to five words, hold your balance, follow a dot with your eyes, turn your head, then pick the words you heard." width="100%">

A voice explains each step, so the person never has to read instructions. While they follow along, the camera tracks how much their head moves and shows a live heart rate.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/screen-intro.png" alt="The start screen for balance, vitals and memory" width="100%"><br><sub>Start</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/screen-balance.png" alt="The balance step with a dot to look at" width="100%"><br><sub>Balance</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/screen-pursuit.png" alt="The smooth pursuit step with a moving dot" width="100%"><br><sub>Eye tracking</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/screen-mark.png" alt="The recall check asking which words were heard" width="100%"><br><sub>Word recall</sub></td>
  </tr>
</table>


**Balance.** The camera follows the head while the person holds still. A steady head stays near one spot. A swaying head wanders.

<img src="docs/animations/head-sway.svg" alt="Example: a steady head stays near the centre, a swaying head wanders further out." width="100%">

**Memory.** Five words are read out at the start. At the end, three come back mixed with two new ones, and the person marks which words they heard.

<img src="docs/animations/recall.svg" alt="Example: apple, dog, green, road and seven are played. Later the person marks dog, seven and apple as heard, and chair and blue as not heard." width="100%">

*Example movement and answers, not real patient data.*

## The doctor's report

<img src="docs/screenshots/report-summary.png" alt="Assessment report with the screening result, key numbers and a plain-language summary" width="100%">

<details>
<summary>See the detailed measurements</summary>
<br>
<img src="docs/screenshots/report-metrics.png" alt="Pupil, blink, heart rate, balance, eye tracking and recall measurements" width="100%">
</details>

<sub>The report layout filled with example data, not a real patient.</sub>

## What works today

| Part | Status |
| --- | --- |
| Guided check with a spoken voice | Working |
| Head movement tracking | Working |
| Live heart rate | Working, shown on screen but not saved |
| Pupil tracking | Working as a separate tool |
| Report for doctors | Layout built |
| Scoring the check and filling in the report | Next step |

## What I worked on

The report page a doctor would read after the check, and the code that fills it in.

## Built with

Python, Flask, OpenCV and MediaPipe for the camera, Node.js, Presage for heart rate and ElevenLabs for the voice.

<details>
<summary><b>Run it yourself</b></summary>
<br>

You need Python 3.9 to 3.12 and a webcam.

```bash
git clone https://github.com/itsvchauhan/RapidGlasses.git
cd RapidGlasses
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python secondcheck.py
```

Leave that running and open `index.html` in your browser. Spoken instructions need an ElevenLabs key and heart rate needs a Presage key. [SETUP.md](SETUP.md) covers both. For every file and known issue, see the [technical map](docs/TECHNICAL_MAP.md).

</details>

## Team

[VynavinV](https://github.com/VynavinV), [ccrazykingjosh](https://github.com/ccrazykingjosh) and [Vansh Chauhan](https://github.com/itsvchauhan)
