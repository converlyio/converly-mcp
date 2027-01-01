---
name: setup-conversion-tracking
description: Set up Converly conversion tracking end to end, from the user's goal to a published flow, an installed snippet and a verified conversion. Use when the user wants to track form submissions or bookings as conversions, send leads to an ad platform like Google Ads, Meta or Google Analytics, or set up Converly for the first time.
---

# Set up conversion tracking with Converly

Aim for a published flow as quickly as possible, then get the snippet onto the website. Tracking only works when FOUR things are all true. A flow is published, the ad platform is ready (connected where it needs connecting, and its own tag on the website where that is required), the site has its website address set, and the Converly snippet is installed on the website. Never end this workflow without all four done or clearly handed to the user.

## Steps

1. **Understand the goal.** Ask which form or booking tool the site uses (Typeform, Webflow forms, Gravity Forms, Calendly and so on), which ad platform conversions should go to, and which page the form is on or which forms should count, unless the user already said. Most sites have more than one form. If the tool isn't in `list_trigger_types`, Converly doesn't support it yet. Say so plainly, tell the user Converly adds tools on request, and offer to send the request with `contact_converly_support`. Never improvise a workaround.

   While you ask, quietly call `get_setup_status` and `get_subscription`, so you can skip steps that are already done. If the account has no active trial or subscription, every change will be refused, so tell the user now to sort out their plan in Converly at app.converly.io, rather than halfway through.

2. **Create the draft flow.** Call `create_flow` straight away with the site's `site_id` and just a name that describes the goal (for example "Contact form to Google Ads"). A draft fires nothing until it is published, and it is saved in the user's Converly dashboard if they stop part way.

3. **Add the form tool.** If the tool's entry in `list_trigger_types` has `requires_connection` true (Typeform, Calendly and similar), connect it first. Call `connect_trigger_source`, share the link, explain the account owner must open it in their browser and sign in, and ask them to tell you when they've finished. Confirm with `check_handoff_status`, then pick the specific form or event type from `list_trigger_filter_options`, never invented values. Tools Converly detects on the page itself (Gravity Forms, Webflow forms and the rest) need no connection; narrow those to the page the form is on, using its exact path. Add the trigger to the flow with `update_flow`.

4. **Connect the ad platform.** Find the platform in `list_destination_types` and read its setup notes. They say in plain words whether it must be connected first, and whether the platform's own tag (the Meta Pixel, the Google tag, the Snap Pixel and so on) has to be on the website. If it must be connected and `list_destinations` shows it isn't, call `connect_destination` and share the link. Whoever has access to the ad account must open it, which may not be the person you are talking to, so say they can forward it and that it expires. When they say they've finished, confirm with `check_handoff_status`, then tell the user which ad account or pixel was connected so they can catch a wrong one. If a link expires, call `connect_destination` again for a new link and share that. If the user says it didn't work, call `check_handoff_status` and follow what it says. If the user wants more than one ad platform, do this for each. One flow can send to several.

   Then cover the platform's own tag. Where the notes say it is required, nothing is delivered without it, so ask whether it is already on the site and treat it as a job still to do if it isn't. If you can open web pages, check the website for the platform's tag yourself before asking. Where it is recommended, say tracking works without it but results are better with it.

5. **Choose the conversion and add the action.** Every platform needs to know which conversion to record. Where the platform's notes say a conversions list is available, call `list_conversions`. On most platforms it is a short menu of standard event names such as Lead, so suggest the one that fits the goal and confirm it. On platforms where conversions live inside the ad account it lists the real ones, so agree one with the user and never pick one the list marks as not usable. If nothing fits and the list says a new one can be created, offer `create_conversion`, but only after the user agrees, because it changes their real ad account. Where no list is available, the event name is typed in, so ask the user for the exact name set up on that platform. Then call `list_action_types` for the exact settings the action needs and add it to the flow with `update_flow`.

6. **Check the flow.** Run `validate_flow`. It returns problems and warnings, and both matter.
   - **Problems** block publishing (a missing form tool or action, a missing setting, an ad platform that isn't connected, a conversion that can't be used). Fix each one.
   - **Warnings** don't block publishing, but most mean conversions won't arrive, or will arrive without visitor details. A warning that a connection couldn't be checked just now is only a notice, so check again shortly. If the website address isn't set, ask for it and set it with `update_site` straight away. Converly rejects conversions from websites it doesn't recognise. If the form tool needs a step on its own side, pass the instructions on to the user. Keep anything that needs the user for the wrap-up list. A warning that the snippet hasn't been seen is expected at this point and is handled after publishing.

7. **Publish.** Read the summary from `validate_flow` back to the user and get a yes, then call `publish_flow`. Nothing fires until the flow is published.

8. **Get the snippet installed.** Call `get_install_status`. Unless detection is "confirmed" with source "heartbeat" (Converly seen running on the site recently), call `get_install_snippet` for the script tag, then choose the easiest way to get it onto the site. This step needs someone to act, so never skip it.
   - **If you can add it yourself, offer to.** If this conversation has a connector for the user's website or Google Tag Manager (a Webflow or WordPress connector, for example), or you are working in the website's code, offer to add the snippet. Ask first, use only access you already have, and never ask for logins or passwords. Say clearly if the site or the Tag Manager container still needs publishing or deploying before the change is live, and leave that to the user unless they ask you to do it.
   - **Otherwise give the user the script tag and the steps for their platform.** Work out what the website is built on. The form tool often tells you, and ask if it doesn't. The snippet goes in the site's head section, through the website platform's custom code setting, or in Google Tag Manager as a Custom HTML tag that fires on all pages. Share the matching guide. `https://help.converly.io/installing-converly/install-on-<platform>` exists for `google-tag-manager`, `wordpress`, `webflow`, `framer`, `wix`, `squarespace` and `duda`, and `https://help.converly.io/installing-converly/install-converly` covers everything else. The guides start by copying the code from Converly, which the user can skip because you have just given it to them.
   - **If someone else runs the website,** offer to write a short message the user can forward, with the script tag, where it goes and the guide link.

9. **Verify with a real submission.** Once the snippet is in place, ask the user to submit the form on their website the way a visitor would. Then call `list_events`. Allow a minute, and a little longer for tools that were connected with a sign-in, such as Typeform or Calendly.
   - **The conversion is there.** Call `get_event_detail` to see what each ad platform did with it. If every platform accepted it, pass on the note that comes with it as written. No consent is not a failure. It proves the script and flow work, but not delivery to an ad platform. Read the consent note as written and do not offer a repair. If a destination failed, tell the user what they need to do, do your part as the reply says, and offer to make the fix. When contact details were not collected, find the test by time and flow without an email filter.
   - **The conversion isn't there.** Call `get_install_status` to find out why.
     - "confirmed" with source "heartbeat" means Converly is running on the site, so the snippet is fine and the form wasn't picked up. Check the flow uses the right form tool and the right page or form, and that the submission really went through.
     - `origin_authorized` false means the website address on the site is wrong. Fix it with `update_site` and ask for another submission.
     - "never_seen" means Converly hasn't seen the script yet, which doesn't mean it isn't installed. Work through the steps the tracking status reply gives.

10. **Offer cookie consent after the test.** Only after a conversion arrives, call `get_consent_settings`. If Converly found a banner and no integration is enabled, use the returned banner name and the words in the Consent tab in the website’s settings to explain what enabling changes. Ask once. A no is a full answer, so do not ask again in this setup. Do not mention cookies before this step unless the user asks or the returned installation instructions require it. Give no legal advice.

   If the user says yes, call `enable_consent_integration` with `confirmed_with_user` true and the current revision. If Converly has not seen the selected banner, first ask the user to confirm it is on this website, then pass `banner_confirmed` true. Follow any returned setup instructions. Disabling also requires the user’s yes and `confirmed_with_user` true. If their banner is not listed, offer `contact_converly_support` after asking, with a message starting “Cookie banner request” and including the banner name and website.

11. **Wrap up.** End with a short list of the four requirements, each marked done or still to do (including the ad platform's own tag where it is required or recommended), and who needs to do anything that is left (the user, their web developer, or whoever owns the ad account).

## When the signals don't show up

- **Look first, then ask.** If you can open web pages, look at the website yourself before asking the user. Check the page for the Converly script and its site key, Google Tag Manager and a caching plugin. Tell the user what you found. A script added through Tag Manager may not be visible in the page source, so do not conclude it is missing.
- **Tag managers and cookie banners.** Publish the Tag Manager container and follow any extra setup instructions returned for the website’s banner. A visitor who declines can still appear as No consent. Do not ask them to accept cookies just to prove capture. Wix app websites and the older Webflow app keep their own installation rules.
- **Caching and speed plugins (WP Rocket and similar).** Their JavaScript minify and combine settings can break the snippet. Ask the user to exclude the Converly script from those settings, then clear the site cache and test again.
- **Converly Webflow app.** Sites set up through the Webflow app don't report as "seen". A real form submission in `list_events` is the proof instead.

## Cautions

- If a change is refused for billing, the account has no active trial or subscription. Tell the user to sort out their plan in Converly, then continue.
- Never guess ids. Sites, flows, destinations and events all come from the list tools, with prefixed ids.
