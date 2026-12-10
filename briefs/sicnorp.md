# Brief: Sicnorp Dialer (a phone app with meme incoming-call buttons)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply. Only the goal and the
budget change, because this app is a phone app and its main screen is the incoming call.

Sicnorp Dialer replaces the phone app. When a call rings it shows meme buttons instead of the
usual answer and decline controls. This build is a test build: purchases are fake and free
("Developer stub"), so you can unlock premium without paying.

- Ignore the account part of your persona's goal: the app has no account. Keep the rest of
  your persona (patience, language, text size, device).
- Budget: about 60 actions, then write the report.
- Never call a real number. Only use the fake calls below.

## Tools this brief adds (emulator only)

- Start a fake incoming call: `adb emu gsm call 5550101` (use a new number each time:
  5550102, 5550103...). Wait about 3 seconds, then take a screenshot.
- End it from the caller's side: `adb emu gsm cancel 5550101` (same number).
- If the app is open when the call arrives, Android shows a small banner at the top instead
  of the full call screen. Tap the banner to open the call screen. That is normal Android
  behaviour, not a bug.
- Ringing, answered, held and ended calls also show in the notification shade.

## Steps

1. First launch. The app asks to become the default phone app and to show full-screen calls.
   Go through this as a new user would, using the system dialogs. Report anything confusing.
   Only if you are stuck after 4 attempts, run
   `adb shell cmd role add-role-holder android.app.role.DIALER com.sicnorp.dialer`, then
   `adb shell appops set com.sicnorp.dialer USE_FULL_SCREEN_INTENT allow`, relaunch the app
   from the launcher and report the blocked step as a finding.
2. Free skin (Classic: Decline, Accept, Sicnorp). Make three fake calls and use a different
   button each time:
   - Decline: the call should end.
   - Accept: the call should be answered. Hang up with the red button.
   - Sicnorp: the call should be answered and then put on hold. A purple message appears only
     if Android really put the call on hold. Check that what the screen says matches the call
     state, then hang up.
3. Settings: open the menu on the home screen (three dots), then Settings, then
   "Sicnorp skins and premium". Look at the Chaos Skin preview and the "Button actions"
   section while premium is locked.
4. Unlock premium: tap "Unlock with premium" and buy with the free stub button. Go back,
   choose Chaos Skin, and make a fake call. Try each of the six buttons over several calls:
   Mlyylps (silences the ringtone, call keeps ringing), Decline, Ac (answers on speaker),
   Accept, Sicnorp (answer then hold) and Cline (declines and sends a text reply).
5. Button actions: give two buttons different actions, and set one to "Do nothing". Make a
   fake call and check that each button does what you set. Then use "Reset to defaults".
6. Settings that change looks or effects: switch Haptics and Animations off and on, switch
   back to Classic, and check the incoming-call screen again.
7. Around the call: Recents (the fake calls should be listed), opening a call's details,
   the dialpad, Contacts, and the About screen.

## What to look for

- Buttons, labels or the status message cut off, overlapping or hidden behind the navigation
  bar, especially at large text sizes and on small screens.
- A message that claims something the call screen or notification contradicts (for example
  "on hold" while the call is active).
- Buttons that do the wrong thing, need two taps, or move between your taps.
- Slow or glitchy screen changes, and menus or dialogs that stay open after navigating.
- Text left in English when the phone is in another language.
- Anything a first-time user would not understand (what Sicnorp, Mlyylps, Ac or Cline mean).
