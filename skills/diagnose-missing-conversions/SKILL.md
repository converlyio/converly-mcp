---
name: diagnose-missing-conversions
description: Find out why Converly conversions aren't showing up. Use when the user says tracking isn't working, conversions are missing, a form submission didn't appear, or an ad platform isn't receiving conversions.
---

# Diagnose missing conversions in Converly

Work through the funnel in order. Each step rules out one layer, so report what you confirmed at each one.

## Steps

1. **Is anything being captured at all?** Call `get_install_status` for the site. If detection is "never_seen", no signal has arrived yet. That usually means the snippet still needs to be installed, but it is not proof (an unpublished Tag Manager container or no published flow can delay the signals). Ask whether the snippet is installed. If the user has not confirmed it, give them the script tag from `get_install_snippet` and wait for them to confirm. Once they confirm it is installed, ask for a real form submission and keep working through the steps below rather than declaring the snippet missing. If detection is "confirmed", note `last_seen_at` and continue.

2. **Is a flow live?** Call `list_flows`. A flow only tracks while its status is "published". If the relevant flow is a draft, run `validate_flow`, fix any problems, and publish it with `publish_flow`.

3. **Is the destination healthy?** Call `list_destinations`. A destination with `connected` false, or a status like "connection_broken", means deliveries fail even though capture works. Reconnect it with `connect_destination`.

4. **Did the events arrive but fail to deliver?** Call `list_events`, filtering by site, flow, status or the person's email if the user mentioned a specific lead. For anything that looks wrong, call `get_event_detail` and read the per destination delivery result. No consent is not a failure and needs no repair. Read the consent note as written. The choice lives on the Consent tab in the website’s settings. Check each destination separately because one may be held while another was delivered or failed. Report a real platform error plainly. For a Google Ads delivery failing on the conversion action's type, check the flow's picked conversion against `list_conversions`. An entry marked `usable` false cannot receive conversions from Converly, so the fix is to repoint the flow at an entry marked `usable` true, or create one with `create_conversion` when nothing usable is listed.

5. **Nothing wrong anywhere?** Consider quieter causes. The form may not be one of the detected form tools (check `list_trigger_types`), or the flow's trigger may be limited to specific pages that don't include the one being tested.

6. **Prove the whole path with one real submission.** Ask the user to submit the form once, then find it with `list_events`. When contact details were not collected, search by time and flow without an email filter. A No consent conversion proves the script and flow work, but not delivery to an ad platform. If it never appears, the problem is on the capture side (script, website address or the flow's trigger). If it appears but a destination failed, read the reason with `get_event_detail`.

## Cautions

- Never tell the user to "submit a form and wait" unless step 1 confirmed data has been captured before or the user has confirmed the snippet is installed.
