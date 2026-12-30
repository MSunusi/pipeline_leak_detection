# Measuring pipeline leaks and oil spills from a phone photo

This is the website and demo app of our research group on pipeline integrity and AI in Nigeria.

- **Website:** https://msunusi.github.io/pipeline_leak_detection/
- **Demo app (SpillMark):** https://msunusi.github.io/pipeline_leak_detection/demo/

![SpillMark on a phone, with a simulated spill outlined beside an A4 sheet](img/app-measure.jpg)

## What the demo does

An inspector lays an A4 sheet beside a spill and takes one photo. The app then:

1. measures the area of the spill in square metres, with an error range
2. lists the evidence that is still missing
3. drafts the incident record and shows it on a map

It runs in the phone's browser. Photos stay on the device, and it works without a network after the first visit.

**This is a research prototype. Do not use it for real incident decisions.**

## Where it stands

| Part | State |
| --- | --- |
| Area measurement | 3% to 7% too high on three computer-made scenes of known size. Not yet tested on a real spill |
| Evidence checklist, report and map | Working |
| Automatic leak detector | Experimental. It covers gas and water leaks, not crude oil, and needs retraining. The app treats it as a hint only |

The app does not estimate spilled volume, find buried leaks or state the cause of a spill. More detail is in [demo/README.md](demo/README.md).

## Run it on your computer

```
git clone https://github.com/MSunusi/pipeline_leak_detection.git
cd pipeline_leak_detection
python -m http.server 8000
```

Then open `http://localhost:8000` for the website, or `http://localhost:8000/demo/` for the app. Opening the HTML files directly from a folder does not work for the app.

## Team

| Name | Role | Affiliation |
| --- | --- | --- |
| Engr. Nura Makwashi, PhD | Principal Investigator | Bayero University, Kano |
| Sunusi Muhammad | AI Research Lead | African Institute for Mathematical Sciences |
| Ismail Tijjani | Research and Strategic AI Lead | Chulalongkorn University, Bangkok |
| Muhammad Musa Muhammad | Operations and Industry Partnerships | CypherCrescent |

Affiliations show where members work or study. They do not mean that an institution endorses this work.

## Earlier work

This project follows our 2026 SPE paper, [Real-Time Pipeline Leak Detection Using YOLO Model with Generative AI for Intelligent Response Automation](https://doi.org/10.2118/234818-MS) (SPE-234818-MS). The earlier research code is in [pipeline-leak-detection](https://github.com/MSunusi/pipeline-leak-detection).

## Update the website

People, partners and the contact email are in `js/content.js`. Photos are in `img/`. After changing anything in `demo/`, also change `VERSION` in `demo/sw.js`, or phones keep the old copy.

## Licence

The `demo/` folder is under [AGPL-3.0](demo/LICENSE). Team photos belong to the people shown and may not be reused.
