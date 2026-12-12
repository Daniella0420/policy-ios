# A iOS take on policy signup check

Verifies the applicant during an insurance signup. Built for iOS in Swift.

The applicant records a selfie that is matched to their ID before the policy is bound.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## A few caveats

The engine calls are slow enough that they should never run on the main queue.

## See also

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

This is example code, not production. Tune the thresholds before shipping.
