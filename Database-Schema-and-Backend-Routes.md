## Database Schema

### Updated Schema:
(Set bids to "int", foreign key)
![image](https://github.com/j1jlee/fbm-live-auction/assets/42744694/59c0e442-d886-47d2-8257-52166f795760)


### Outdated Schema 4:
(Under Auctions, set "bids" as relationship between Auctions and Bids; querying for Auctions.bids will give a list of _all_ related Bids) 
(Also, set all monetary values (Users.cashCents, Bids.BidAmountCents, Auctions.startingBidCents, Auction.finalBidCents to int, to avoid floating point issues)
![image](https://github.com/j1jlee/fbm-live-auction/assets/42744694/b3084678-f0dc-4351-821c-31d6f2ef66a5)


### Outdated Schema 3:
![image](https://github.com/j1jlee/fbm-live-auction/assets/42744694/a0d691ba-1787-4faa-85fa-3e45622ef96d)

### Outdated Schema 2:
![image](https://github.com/j1jlee/fbm-live-auction/assets/42744694/1aca22d3-db1c-42e8-a607-893652300ef6)

### Outdated Schema 1:
![image](https://github.com/j1jlee/fbm-live-auction/assets/42744694/0217013c-fa10-4ac8-8d8e-c2bb3d2c2340)

## Backend Routes