# mainsite-test

Test copy of [5kole/mainsite](https://github.com/5kole/mainsite), the
Cooper Electrical site (cooper-electrical-nc.com). All site work happens
here first. Cole copies it to mainsite and deploys it to Firebase
himself; nothing in this repo goes live on its own.

## Pages

- `/` home page
- Service pages: `/house-rewiring/` (also the Google Ads landing page,
  kept without the menu so it stays call-or-book only),
  `/knob-and-tube-replacement/`, `/fuse-box-replacement/`,
  `/ev-charger-installation/`
- Cost pages: `/house-rewiring-cost/`, `/knob-and-tube-replacement-cost/`,
  `/fuse-box-replacement-cost/`, `/ev-charger-installation-cost/`
- Town pages: `/concord-electrician/`, `/harrisburg-electrician/`,
  `/kannapolis-electrician/`, `/charlotte-electrician/`
- `/investors/` for landlords, flippers and investors; its quote button
  opens the Housecall Pro booking like the rest of the site
- `/booking-confirmed/` the page Housecall Pro sends people to after an
  online booking; Google Ads counts the booking there (not indexed)

## Things to know

- Booking buttons open the real Housecall Pro booking pop-up. A test
  booking is a real booking request in Housecall Pro.
- Phone tracking: Google Ads swaps (704) 609-0965 for a forwarding number
  for ad visitors, and taps on call buttons are sent to Google Analytics.
- Prices on the site are Cole's: rewire and knob-and-tube about $2 to $6
  per sq ft, fuse box about $2,000 to $6,000, EV charger about $1,200,
  permit fees included. Change them on every page and in the structured
  data (JSON-LD) together.
- Job photos are in `assets/jobs/`, with metadata removed and labels and
  meter numbers blurred.
- `css/styles.css` is shared by every page; `css/service.css` adds the
  service, cost, town and investor page styles.
