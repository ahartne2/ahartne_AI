# Wardrobe | Final Product Requirements Document

Aoife Hartnett · Revised checkpoint prototype · `test-replit`

## Problem and primary user

Wardrobe is a mobile-friendly prototype for people who struggle to decide what to wear even when they already have clothes to choose from. A person getting dressed for work, the gym or a day off may remember their usual combinations but overlook what else they could put together. Wardrobe gives them a starting point using pieces in their digital wardrobe. The immediate goal is to make outfit ideas easier to explore and revisit. The checkpoint evaluation did not measure time saved or changes in clothing use.

## Central user journey

1. Open the [prototype](https://wardrobe-outfit-prototype.replit.app/). Start with the bundled garments, or use **Add a piece** to add a clothing photo and describe the item. Existing pieces can be edited.
2. Choose **Office / Work**, **Gym**, **Day Off**, or **Comfy**. Wardrobe displays up to three available outfit ideas with garment photos, names and a brief styling explanation.
3. Select **Yes, I’d wear this** to accept a look, or **No, try again** to request another available combination. Rejected combinations are excluded for that vibe during the current browsing session.
4. Save a selected look to **Dressed Wardrobe** for later use. The app prevents duplicate saves and lets users remove saved looks. If the alternatives run out, **Start this vibe over** clears the current vibe’s rejections while keeping accepted and saved looks.

A useful sample walkthrough is to start with the bundled wardrobe and choose Office / Work. The blue striped shirt, beige trousers and brown loafers illustrate the combination the work rules are designed to prioritise when those pieces are available.

## Features and status

| Area | Checkpoint status |
| --- | --- |
| Digital wardrobe | Functional. The app supports up to 100 items, with 21 bundled garments added by the startup code. Adding photos and entering garment details are manual. |
| Outfit suggestions | Functional rule-based simulation. The app ranks combinations for four vibes, using wardrobe pieces only. It can include shoes, layers or accessories when the wardrobe has them. Suitability and explanation quality are partial. |
| Feedback and saved looks | Functional in the submitted code. Users can accept, reject, restart a vibe, and save or remove looks. Rejection filters combinations for the current session. |
| Storage | The app uses browser IndexedDB for wardrobe data and saved looks. The data is tied to that browser. Cross-device sync and accounts are outside the checkpoint scope. |
| Future styling capabilities | Automated garment recognition and live generative styling were outside the submitted prototype. Shopping, weather integration and virtual try-on were also outside scope. |

## AI role and implementation

Wardrobe simulates a styling assistant at the point where the user chooses a vibe and needs ideas. The recommendation inputs are the selected vibe and the available wardrobe records. The rules use categories and words in garment names to infer cues such as colour, pattern and formality. Rejection controls which combinations remain available in that session. The output is a set of ranked outfit cards with existing garment photos and short explanations. The interface labels the suggestions as simulated. Replit Agent and ChatGPT assisted development. The submitted recommendation path has no live styling model, automated photo recognition or model training from feedback.

The React interface prepares and displays photos, then runs the outfit rules in the browser. It prepares combinations when the wardrobe or vibe changes and filters that list as the user responds. It stores wardrobe records, accepted looks and saved looks in IndexedDB. Users supply and can correct garment details. Browser data can be lost if local site storage is cleared. [App source](./artifacts/wardrobe-outfits/src/App.tsx) · [Repository README and run instructions](./README.md)

A fixed outfit template is easy to explain, but it may depend on pieces a person lacks. Search helps someone find an individual garment, while the rules assemble several available pieces into a look. A future model could help interpret less structured garment descriptions and explain combinations in more specific language. To justify that addition, I would compare its outputs with the existing rules for grounding in real wardrobe items, suitability for the chosen occasion and explanation quality.

## Checkpoint evidence and decisions

- **Make the first outfit accessible without uploads.** One reviewer could not find the demo and another found the photo requirement a barrier. I added the public demo link and bundled clothing. The before-and-after comparison produced zero suggestions from the original empty input and three from the revised starter wardrobe. That supports the decision to remove the initial upload dependency. The comparison itself did not verify the full signed-out browser journey. [Peer feedback response](./revision-and-ai-disclosure.md#1-priority-improvements-and-response-to-peer-feedback) · [Before-and-after comparison](./revision-and-ai-disclosure.md#3-before-and-after-comparison)
- **Make occasion matching specific and honest.** The typical Work case ranked the blue striped shirt, beige trousers and brown loafers first. The missing-workwear case returned a hoodie, sweatpants and trainers and called the pairing polished, even though the interface includes a missing-shirt warning. The Comfy case produced three distinct combinations but paired a leather belt with sweatpants. These results support basic ranking for the tested wardrobe and identify where the fallback and accessory rules need work. [Five functional checks](./revision-and-ai-disclosure.md#2-five-distinct-evaluation-cases)
- **Let rejection lead somewhere while keeping favourites.** In the state-logic check, rejecting a trainer alternative excluded it and preserved one accepted look and one saved look. Saving the favourite twice created one saved entry. This supports the intended behaviour in the tested handlers. Persistence after refresh, mobile usability and replacement speed still need browser verification. [Five functional checks](./revision-and-ai-disclosure.md#2-five-distinct-evaluation-cases) · [Risk response](./revision-and-ai-disclosure.md#5-concrete-risk-response)

## Limitations and next priority

Wardrobe supports everyday outfit exploration. Suitability depends on available items, their labels and the rules’ assumptions about each vibe. The prototype has limited information about fit, personal taste and actual dress codes. The checks evaluate the submitted rules and state logic. A future styling model would require its own evaluation.

My first priority would be to make insufficient workwear visible on the recommendation card itself. If the closet only contains casual pieces, the card should explain why it can offer only a casual alternative and give the user a choice to change vibe or add workwear. I would retest both the sparse and typical Work cases, then check whether a user can correctly explain the fallback after seeing it on mobile. [Remaining limitations](./revision-and-ai-disclosure.md#4-remaining-limitations-and-next-priorities)
