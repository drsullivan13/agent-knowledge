## Verify separate and corrected outreach commitments
**Date:** 2026-11-14
**Context:** Harbor browser voice rehearsals, attributed reports
**Tags:** harbor, voice, transcripts, audit

### Problem / Observation

Classifying a whole receptionist turn merged a booked tour with a promised email. Clearing every commitment after a negative response also erased tours when discussing unrelated openings.

### Resolution / Insight

Use independent receptionist statements as evidence. Keep the quoted terms and deadline. Scope corrections to the affected subject and test genuine plural retractions. Compare the saved report with the original utterance; an empty appointment list is legitimate for general visiting hours.

### Commands / Code

```sh
cd ~/workspace/harbor-voice-lab
node --test server/outreach-report.test.js server/outreach-evidence.test.js server/outreach.test.js
```

Exercise a single turn such as “I have booked your tour for Thursday at ten. I will email the floor plan tomorrow.” Then append “We have no rooms available” and verify both commitments survive. Append an explicit tour cancellation and verify the email promise survives.
