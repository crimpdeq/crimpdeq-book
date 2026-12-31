# Force Tests with Crimpdeq App

Crimpdeq app `v4.3.0` or newer has three force tests on the **Measure** page. You can save each result for one hand on one of your grips. The app then shows it next to your earlier results for the same hand and grip.

| Test                              | What it measures                          | Time               |
| --------------------------------- | ----------------------------------------- | ------------------ |
| [Critical Force](#critical-force) | The force you can sustain over many pulls | 4 minutes          |
| [Endurance](#endurance)           | How well you hold a pull                  | 10, 20, 30 or 60 s |
| [Rate of force](#rate-of-force)   | How fast you build force                  | One short pull     |

> ⚠️ **Warning**: These tests need all-out pulls. Warm up first, stop if something hurts, and ask a professional before testing with or after an injury.

## Before a Test

1. Hang the Crimpdeq as you use it for training, so that it hangs freely and always at the same height.
2. Connect it to the app, open **Measure**, and choose the test.
3. Choose the grip and the hand. If you have no grips yet, tap **New Grip** to create one.
4. Tap **Start Test** and let go of the Crimpdeq. The app sets its zero first, then waits for your pull.

A pull starts above the hold threshold, 2 kg unless you change it in **Settings**. If the result is outside the calibrated range, the app says so: [add a calibration point](./calibration/app.md) near that force.

## Critical Force

Your first pulls use a reserve that runs out. The force you still have once it is gone is your Critical Force: an estimate of what you can sustain over repeated pulls. Critical Force is about finger endurance, while your max is about strength, so one can improve without the other.

### Protocol

The test has 24 pulls of 7 s, with 3 s of rest between them, all with the same hand:

1. Pull as hard as you can. The first pull starts the clock.
2. Keep pulling as hard as you can until the 7 s are over, then let go.
3. Pull again as soon as the 3 s of rest are over. The clock does not wait for you, so a late start lowers the mean of that pull.
4. Repeat until the last pull. Do not save strength for later: a paced test gives a wrong result.

Your force drops during the first pulls and then levels off. A cue sounds at the end of each pull, and before the next one.

### Result

The app shows the mean force of each pull over its whole 7 s, and your Critical Force: the mean of the last 6 pulls.

If you stop early or miss a pull, you had more rest than the test allows. The app then shows the pulls you did, but no Critical Force, and does not compare that test with the others.

The app does not calculate W′, the reserve you use above your Critical Force.

### Compare Your Results

- Use the same grip, hand, and setup each time, at a similar time of day, and rest the day before.
- Rest well before you test the other hand.
- Do not read much into one test. In a [study of 13 trained climbers](https://pmc.ncbi.nlm.nih.gov/articles/PMC10449326), who did this protocol twice, the results of the same climber varied by 15 to 20% between tests. The trend over several tests tells you more.
- Compare with other apps only if they use the same protocol and also average the last 6 pulls.

The protocol comes from [An All-Out Test to Determine Finger Flexor Critical Force in Rock Climbers](https://eprints.glos.ac.uk/8771), and the [Frez app](https://www.frez.app/en/features/critical-force) uses the same pulls and rests. The study also leaves out pulls far from the average of the last 6, which the app does not.

## Endurance

Choose 10, 20, 30 or 60 s and pull as hard as you can hold for the whole time. The clock starts with your pull.

The app shows your mean and highest force, and how much it dropped from the first 2 s to the last 2 s. Letting go for half a second ends the test without a result. Only tests of the same time are compared.

## Rate of Force

This test measures your rate of force development (RFD), from a single pull:

1. Let go of the Crimpdeq and stay still for at least a second.
2. Pull as fast and as hard as you can.
3. Hold it for a second, then let go.

The app shows the peak and these mean rates, in kg/s:

- Over the first 100, 150 and 200 ms of the pull. A dash means that the pull was shorter.
- From 20% to 80% of the peak. This one depends less on finding the exact start of the pull.

The test needs at least 60 samples per second. The default [sample rate](./calibration/app.md#sample-rate) is enough, but the app only compares results with a similar rate, so keep the same one. Other apps find the start of the pull in another way, so their rates can differ.
