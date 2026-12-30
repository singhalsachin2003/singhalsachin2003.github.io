---
title: Privacy Policy
permalink: /OTC_Learn/privacy/
---

# Privacy Policy for OTC Learn

**Last updated: 30 December 2026**

OTC Learn is an educational app about over-the-counter derivatives. This policy
describes what the app does and does not do with your information.

## Accounts are optional, and the app works without one

OTC Learn works with no account at all, which is how it has always worked and
how it still works if you never sign in. Everything below about what stays on
your device applies in full to an app you never sign into.

If you _choose_ to create an account, we ask for an email address and a password
and nothing else — no phone number, location, contacts or photos. The account
exists for one purpose: so your progress survives reinstalling the app or
changing phone. You can sign out at any time, which leaves everything on your
device untouched, and there is still no way to contact other users.

The app asks for one permission, and only when you turn the feature on:
permission to show notifications, used for the optional daily study reminder.
That reminder is scheduled by your phone and shown by your phone — nothing is
sent to us, and there is no push service involved. Decline it, or turn it off in
the app or in system settings, and the app carries on working.

## What is stored on your device

The app saves the following locally, on your device only:

- **Your mastery score for each product**, along with how many attempts you have
  made and your best result, so your progress survives a restart.
- **Which questions you have answered right and wrong**, so quizzes can bring
  back what you have missed.
- **Your review queue** — the questions due to be resurfaced, and when.
- **Your daily streak**, as a count and the days you were active.
- **Your saved products and unlocked achievements.**
- **Your settings**, and **the name you type into your profile**, if you type one.
  You are not asked for it, it is not verified, and it is only used to say hello
  on the home screen.

**Without an account, this data never leaves your device.** It is not synced,
backed up to our servers, or shared with anyone, and uninstalling the app
deletes it.

**With an account, the same list is copied to our sync service** so it can be
restored on another device. Nothing extra is collected to do it — it is the
list above and your email address, and no more. It is stored with Supabase,
which processes it on our behalf; their privacy policy is at
<https://supabase.com/privacy>. Access is restricted so that only your own
account can read or write your rows.

You can delete the account and everything synced with it in the app, from
Profile → Account → Delete account, or by emailing the address at the bottom of
this policy. Signing out alone does not delete it —
that is the point of it.

## Crash reporting

**Crash reporting is switched off.** The app does not send us error reports, and
we have no visibility into problems you encounter.

The app contains the Sentry crash-reporting library, but it is inert without a
configuration key and no released version ships one. On Android the library's
own `io.sentry.auto-init` flag is set to `false` in the app you install, so it
does not start itself either; on iPhone the library only starts when the app
starts it, which it does not do without the key.

If a future version turns it on, this policy and the app's store privacy
disclosures (Google Play's Data safety section and the App Store's App Privacy
details) will be updated **before** that version is released, and both will
declare crash data. Such a report would contain
technical information only — the error and where in the code it happened, the
app version, the device model and OS version — and never your progress, your
streak, your notes, or your email address. Performance tracing is disabled
separately and would stay off.

## Purchases

The app offers a one-time unlock that opens the whole catalogue and removes
advertising, through the store you installed it from — Google Play on Android,
the App Store on iPhone — and RevenueCat. A free sample is open to everyone, so
the app remains useful without buying anything.

If you do buy, the purchase is made by Google Play or by Apple, and they — not
us — handle your payment details. Offer codes on iPhone are redeemed with Apple
in the same way. We never see or store a card number. RevenueCat
records that a purchase happened, against an identifier of its own that is not
your name or email, so the app can tell whether this device has paid access.
Their privacy policy is at <https://www.revenuecat.com/privacy>.

**A purchase is not tied to an account.** The app deliberately does not tell
RevenueCat who you are, even when you are signed in. Google Play restores a
purchase through the Google account that made it, and the App Store through the
Apple Account that made it. Buying therefore requires no
account with us, and signing in reveals nothing about what you have bought.

## Checking for updates

The app contacts Expo's update service (`u.expo.dev`) when it starts, to see
whether a corrected version of the app's code is available. That request
contains a random identifier generated when you install the app, the platform
name, and the app's version. It contains no personal information, is not linked
to you or to any account, and is not used for advertising, profiling or
analytics. The identifier changes if you reinstall the app.

Expo processes this on our behalf; their privacy policy is at
<https://expo.dev/privacy>.

Apart from this update check, an app you never sign into makes one other kind
of request: it asks RevenueCat whether this device has paid access, so that a
purchase is honoured on a device you have not signed into. That request carries
the anonymous identifier described under Purchases, and nothing about you or
how you use the app. Until you buy the unlock, it also checks whether it is
online, as described below, and on Android it sends the usage statistics
described below, unless you switch them off. Signing in adds requests to the
sync service described above, and only while you are signed in.

## Checking the connection

The free version is paid for by advertising, and adverts need the internet, so
without a connection it allows 10 minutes of study a day. To know whether it is
online, the app asks for a tiny file from groundlearn.com while it is open:
about once a minute when online, and more often while it is offline. If
groundlearn.com does not answer, it asks Google's connection check
(`www.gstatic.com`), the address Android itself uses for the same question.

That request carries nothing about you or how you use the app. It is the same
as opening a page of our website, and it is not used for advertising, profiling
or analytics. How much offline time you have used today is kept on your device
only. Once you have bought the unlock, or if you were using the app before it
existed, the app makes no connection checks and works offline without a limit.

## Usage statistics

On Android, the app sends anonymous usage statistics to Google Analytics for
Firebase, so we can see which parts of the app are used and where people stop,
and decide what to improve. They record which screens you open; which products,
lessons, quizzes and reviews you start and finish; your quiz scores and whether
each answer was right; and, if you chose one, the reason you gave on the welcome
screen. It sends none if the app store tells us you are under 13. Google's library adds the app version, your device model and
operating-system version, when the app was in use, in-app purchases (the product
and its price), and a coarse location, such as your country, worked out from
your IP address. Each installation is given a random identifier, which changes
if you reinstall the app.

**Usage statistics never include your name, your email address, your notes or
anything you type, and they are not linked to your account.** The app does not
give them a user ID, does not collect your advertising ID or device ID for them,
and does not use them for advertising.

Google processes this data on our behalf. Its privacy policy is at
<https://policies.google.com/privacy>, and how Firebase handles data is
described at <https://firebase.google.com/support/privacy>.

**You can switch usage statistics off** at any time in the app, under Profile →
Study → Share usage statistics. Once off, the app stops sending them, and the
choice is kept even if you reset your progress. The iPhone app does not send
usage statistics.

## Age range

Some places, including some US states, have laws that make app stores share a
user's age range with apps. Where such a law applies to you, the app asks
Apple or Google for your age range when it opens. Apple or Google may show you
a message about this first. We receive only a range, such as "under 13", never
your date of birth or an ID.

If the range is under 13, the app shows no adverts, sends no usage statistics,
and does not offer a new account. Signing in to an account you already have
still works. The range is used for nothing else. It is held only while the app
is open. It is not saved, not added to your account, not sent to us or anyone
else, and never used for advertising or recorded in usage statistics. If no
range is shared, the app works as usual. This applies from version 1.4.3 of
the app.

## Children

OTC Learn is intended for an adult, professional audience learning about
financial products. It is not directed at children, it does not knowingly
collect information from children, and its adverts are limited to a general
audience.

## Advertising

Until you buy the one-time unlock, the app shows advertising: a small banner on
the browsing screens and the quiz results, and an occasional full-screen advert
after you finish a quiz or a lesson. It never appears in the middle of a lesson
or a question. The adverts are
served by Google AdMob. **Buying the unlock removes them**, and anyone who was
using the app before advertising was introduced does not see any. It shows none if the app store tells us you are under 13.

To show an advert, Google's advertising library collects and uses information
from your device — your IP address, the type and operating-system version of your
device, the app and its version, and an advertising or device identifier — in
order to deliver and measure adverts, limit how often you see one, and prevent
fraud. The app requests **non-personalised adverts only**, on both Android and iPhone, so your adverts are not tailored to your interests. On iPhone it does not ask permission to track you. On Android you can reset or delete your advertising ID in your phone's settings.
Where the law requires it — in the European Economic Area, the United Kingdom and
some other regions — Google's consent form is shown before any advert. You can
decline and still use the whole app: Google may then show limited adverts, which are
chosen without using your personal data to target them. You can change your answer at any
time in **Profile → Privacy choices**, which appears wherever the form applies. Google's own description of what it collects is at
<https://policies.google.com/technologies/ads>, and its privacy policy is at
<https://policies.google.com/privacy>.

**Nothing about your studying is sent to the advertising service** — not your
progress, your answers, your notes or your email address. The app never asks the
advertising service to profile you. Apart from the usage statistics described
above, which you can switch off, no third-party analytics or tracking is used. Neither the sync service nor the purchase service is used to
profile you or to advertise to you, and neither receives anything about how you
use the app beyond what is described above. The update check described above is
not analytics: it asks one question — is there a newer version of the code — and
carries nothing about how you use the app.

## Changes to this policy

If this policy changes, the "last updated" date above will change with it. Any
change that affects what leaves your device will be reflected in Google Play's
Data safety section and the App Store's App Privacy details as well.

## Contact

Questions about this policy: email <support@groundlearn.com>.
