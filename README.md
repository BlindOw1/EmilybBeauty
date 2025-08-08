# EmilybBeauty
This is a scheduling application written in Swift.
# Emily Beauty (iOS, SwiftUI)

Black & white salon scheduler with:
- 2-hour bookings
- Weekly calendar view (List ↔ Week)
- SMS confirmation (MessageUI)
- Calendar event creation (EventKit)

## Requirements
- iOS 16+
- Xcode 15+
- SwiftUI

## Setup
1. Open the Xcode project.
2. Add to **Info.plist**:
   - `NSCalendarsUsageDescription` = "Emily Beauty needs calendar access to add your appointments."
3. Run on a physical device to test SMS composer.

## Features
- Add Appointment (pill button)
- Conflict detection (no overlaps)
- Weekly overview (7-day columns)
- EventKit integration (adds 2-hour event)
- SMS confirmation via Messages (if available)

## Notes
- SMS composer won’t send from the Simulator.
- Default booking window: 2 hours.


