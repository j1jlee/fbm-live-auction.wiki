## Database Schema

### Schema:
(Set bids to "int", foreign key)
![image](https://github.com/j1jlee/fbm-live-auction/assets/42744694/59c0e442-d886-47d2-8257-52166f795760)


## Backend Routes

### Users ('api/users')
- GET all users (GET '/')
- GET user by Id (GET '/:userId')
- Add to user wallet (PUT '/<int:id>/wallet')

### Auctions ('api/auctions')
- GET all auctions (GET '/')
- GET single auction (GET '/:auctionId')
- Create new auction (POST '/new')
        - Takes user input and creates new Auction item
- DELETE auction (DELETE '/:auctionId')
- Close auction (PUT '/"auctionId/close")
        - Closes out current auction, sets auctionOpen attribute to False.
- PUT auction (PUT '/auctionId')
        - Updates name, description, starting Bid amount, and start/end times, depending on user input.

### Items ('api/items')
- GET all items (GET '/')
- GET single item (GET '/:itemId')
- Create new item (POST '/new')
        - Takes user input and creates new Item entry
- DELETE item (DELETE '/:itemId')
- PUT item (PUT '/:itemId')
        - Updates name, description, imageUrl, depending on user input.
- Trade item (PUT '/:itemId/trade')
        - Updates ownerId and lastKnownPriceCents based on Auction results.

### Bids ('api/bids')
- GET all bids (GET '/')
- GET single bid (GET '/:bidId')
- Create new bid (POST '/new')
- DELETE bid (DELETE '/:bidId')
- DELETE auction bids (DELETE '/auctions/:auctionId')
        - Deletes all bids associated with an Auction
