# The Day I Hope Never Comes

**Cover one future day of care for a shelter pet. Then hope that day is never needed.**

An entry for the PetFinder.my AI Fur Good hackathon on Kaggle.

[Try the live demo](https://karkurzehra-lang.github.io/the-day-i-hope-never-comes/) · [Watch the demo video](https://youtu.be/9YtsD22t2Ds)

## The idea

Each pet has a calendar of the next 100 days. Every day shows the chance that the pet is still waiting for a home. A supporter picks a day and covers it for RM 10. Then there are two endings:

- **The pet goes home early.** The day was never needed, and the gift moves to another pet who is still waiting.
- **The day arrives and the pet is still there.** That day's food and care are already covered.

## The demo

The demo is a single web page. Visitors can open the calendars of three sample pets, go through a simulated checkout, see both endings, and enter the details of any pet to get a new forecast. The forecast runs in the browser, and nothing visitors type is sent to a server.

The pets, sponsors, checkout and passing of time are simulated. No money is taken.

## The forecast

The model was trained on 14,993 listings from the PetFinder.my Adoption Prediction dataset. It uses three sets of 100 small decision trees, for 7, 30 and 90 days. It was tested with five folds grouped by rescuer, so it was always scored on rescuers it had never seen.

| | 7 days | 30 days | 90 days |
|---|---|---|---|
| Ranking quality (AUC) | 0.678 | 0.684 | 0.741 |
| Average gap between forecast and outcome | 1.0 point | 2.0 points | 1.7 points |

## Limitations

- Nobody has paid yet. Willingness to pay has not been tested with real supporters.
- The data is historical and records adoption in ranges, not exact dates. Days in between are estimates.
- The model shows patterns, not causes.

## Credits

Data: PetFinder.my Adoption Prediction dataset. The sample pets and their drawings are our own. Claude, an AI assistant, helped develop the idea, code, analysis, text and video. The video narration is a computer-generated voice.
