# Amazon India app (amazon.in) on Android

Use this guide when the phone has the Indian Amazon app. It is a separate
package from the US app and several labels differ, so selectors from
`android-search-filters-cart.md` fail on it. Checked with phone-cli 0.7.7 on a
real Samsung Galaxy A14 5G (SM-A146B, Android 15, 1080x2408, gesture
navigation) against version 32.20.2.300, signed in.

Selector notes: flags are described in words. Where it says text, desc or res
selector, pass the label to the `phone tap` option of that name.

## What differs from the US app

- Package: `in.amazon.mShop.android.shopping`, not
  `com.amazon.mShop.android.shopping`.
- Search bar: there is no "Search Amazon" label in the tree. Use the res
  selector in Search below.
- Bottom tabs: 6 instead of 4. Wallet is tab 3 and Cart is tab 4.
- Filter chips: "Apply the filter Logitech to narrow results" instead of
  "Apply Logitech filter to narrow results".
- Price tab: "Price and Deals" instead of "Price & Deals".

Do not tap the third bottom tab expecting the cart. On this app it opens
Wallet.

## Launch

- Open with `phone open in.amazon.mShop.android.shopping`. The app resumes its
  last page instead of Home.
- It can resume on an Amazon Pay or Amazon Pay Later page, which is a credit
  application with buttons such as "Check your eligibility now". Leave with
  the desc selector on "Close". Never tap the eligibility, Apply now, PAN,
  Aadhaar or KYC controls.
- The Home button and tabs on a Pay page belong to Amazon Pay, not to the
  shop.

## Search

1. Tap the res selector `in.amazon.mShop.android.shopping:id/chrome_search_hint_view`.
2. The next screen lists the person's past searches, each beside a button
   labelled "delete". Do not copy those searches into notes or output, and do
   not tap "delete".
3. Run `phone type` with the query, then `phone press enter`.
4. Wait about 8 seconds, then snapshot. The first snapshot after a page
   change often holds only the header and tabs while the screen already shows
   content. If so, snapshot again. This also happens on product pages.

## Read results

- The tree includes cards far below the visible screen, so one snapshot after
  a 0.5 scroll covers several products.
- Each sponsored card's title starts with "Sponsored Ad". The first card
  without that prefix is the first organic result.
- A card's rating line and price line are single labels, for example "4.1 out
  of 5 stars 17,829 ratings" and "₹279 M.R.P: ₹599 (53% off)". The first
  amount is the price. M.R.P is the list price, and "Buy for" amounts need a
  specific bank card.
- Every card has its own "Add <title> to cart" button. Taps near the lower
  right of a card change the cart. Open a product by its title instead.
- The title label matches three elements. Use the desc selector with the full
  title and index 0. The text selector returned `not_found` for a long title.

## Filters

1. Tap the desc selector on "All Filters Icon".
2. Tap chips by desc, for example "Apply the filter Logitech to narrow
   results" and "Apply the filter 4 Stars and Up to narrow results". Both are
   on the first tab, Suggested Filters.
3. Tap the text selector on "Price and Deals", then a chip such as "Apply the
   filter ₹500 - ₹700 to narrow results". The ₹ ranges change with the
   query and with the other filters, so read them first.
4. The yellow "Show N results" button at the bottom is missing from the tree,
   and the text selector returns `not_found`. Take a screenshot and tap it by
   coordinates. On 1080x2408 it is near (855, 2280).
5. Confirm on the results page that the filter icon shows the right count.

Results can include an item outside the filters with no sponsored label. A
₹500 to ₹700 mouse search returned a ₹469 wired keyboard. Check each item's
title and price against the request before reporting it.

## Sort

- Sorting is inside the filter sheet. "Sort by" is the last entry in the left
  rail and is not in the tree until the rail is scrolled. Swipe inside the
  rail, for example from (160, 2000) to (160, 700), until it appears.
- Tap "Sort by", then the text selector on "Price: Low to High", then the
  button from step 4 above.
- Do not trust the order. With "Price: Low to High" selected, the results
  were ₹599, ₹545, ₹595, ₹679. Read every price and sort them yourself. The
  number of results can also change after sorting.

## Product page

- The main price, "In stock" and the delivery date were not in the tree.
  Scroll down by 0.6 two or three times and read them from screenshots. Say
  that the value came from a screenshot.
- The price block can include "You're pre-approved for Amazon Pay Later" with
  an "Apply now" link. Do not tap it.
- The delivery line shows the account holder's first name, city and PIN code.
  Remove it from any output or proof.
- For reviews, scroll down until "Buy Now" has left the screen. Only then do
  the "Details" and "Explore" tabs appear at the top. Tap the text selector
  on "Explore"; if it returns `not_found`, scroll by 0.6 and try again. It
  jumps to Customer reviews,
  with the "Customers say" summary when the product has one. This app has no
  "Reviews" tab.

## Permission gates

Ask the person before adding to the cart, buying, paying, changing the
address, or starting anything in Amazon Pay or Amazon Pay Later.
