# MVP Feature List

***
FBM Live Auction is a live-auction Marketplace app that allows users to bid on items posted by other users, with auctions presented and carried out in real time.

## 1. New account creation, log in, log out, and guest/demo login

* Users can sign up, log in, and log out.
* Users can use a demo login to try the site.
* Users can't use certain features without logging in (participating in auctions)
* Logged in users are directed to the main marketplace page, where they have access to live auctions.
* Logged out users are (re)directed to the main marketplace page, but with a login prompt in the top right corner.

## 2. Items

* Users can create Items, with a name, associated image, and recommended price.
* Users can specify an image URL, or upload an image to AWS to represent said item.
* Users can edit and delete their own items.
* On the items page, users can see items they've uploaded/won, or a preview of other users' items.

## 3. Auctions

* Auctions are listed on the main page, with auctions listed by nearest date. (Past auctions will be listed at the bottom)
* As a seller, users can create auctions, with an associated Item, item price, and end of auction datetime.
* Before the auction begins, sellers can edit the auction item, price, and start and end times (or delete the auction altogether)
* Once the auction begins, users can bid on the item with higher and higher amounts until the auction concludes.
* During the auction, the user with the highest bid will have a pseudonym and their bid amount displayed.

## 4. Live Chat

* Within each auction, users can chat with one another to discuss the proceeding auction.
* Under an auction log, users can see all previous auction bids, and any chat message that is transmitted after joining said auction.

