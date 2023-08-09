# Users

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * At the signup page:
        * I would like to enter a Username, Password, First name and Last name in a clearly laid out form.
        * I should also have the option to upload a profile picture to represent myself.
        * Once entered, I would like for the account to be automatically created, and myself automatically logged in.
    * If entering invalid data, I would like error messages to clearly show the validations I've failed, and allow me to attempt to re-enter any invalid inputs.

## Login
* I would like to be able to log into the website via a log-in form.
* The log-in form should take my username and password, and redirect me to the main marketplace page if I supplied the correct credentials.
* If I give invalid credentials, I should see error messages that prompt me to try again, however the error messages should not specify whether it was the username or password that was invalid (for the sake of security/safety)
* Once logged in, there should be a icon on the top right of the navbar, which, when clicked, show my profile picture, username, firstname, and a logout button.

## Demo User
* There should be a button on the Signup and Login pages which allow me to visit the site without having to sign up or log in.

## Log Out
* There should be a clearly visible and easily accessible log out button located on the header.
* Once clicked, I should be logged out of the account, no longer able to access user-only functions (such as the ability to create new auctions, view inventory), and should be redirected to the main page marketplace.

# Wallet
* As an authorized user, I should be able to click an "Add Funds to Wallet" button on the navbar, which should open up a Modal prompting me to enter my credit card information, and amount of money to add to my account.
* The credit card form should not check for an actual card, but should only show validation errors if there are also issues with the amount of money that is attempted to be added.
* Upon entering a valid amount into the 'Amount to Add' field, the modal should close and the specified amount should be added to my account, with the total 'cash' applied to the account visible on the top right of the navbar.

# Auctions
* As an authorized user, I should be able to click a "Create New Auction" button, which should open up a Modal prompting me to enter the requisite information.
    * An auction Name,
    * A Description,
    * A Starting Price for the item,
    * A Starting Time for the auction,
    * An Ending Time
* When I click on the "Create Auction" button in the /create form, I should be redirected back to the main marketplace, and the "Auctions" tab on the left-hand navbar should show an increase in the denoted number of active auctions.
* The auction's first bid will automatically be made by the auction creator; if the auction time runs out before any valid bid is made by any other user, the auction is closed and the item is returned to the auction creator's Item inventory.
* In an active auction page, users can enter an amount to bid.
    * If the attempted bid is lesser than the current bid amount, I should be shown an error message in red stating so, and prevented from submitting my bid.
    * If the attempted bid is larger than the current bid amount, an anonymous version of my username should show on the auction page, with my current bid displayed.
    * If the attempted bid amount exceeds the amount that the user has in their wallet, I should be shown an error message in red saying so.
    * Once the auction timer reaches zero, the auction page should display a congratulatory message to the highest bidder, and the auctioned Item should be added to the winning user's inventory. The auctioned item's "last known price" will also be updated to the "final bid" amount of the auction.
* Users in an auction can also participate in a live chat, where they type in a message into the field below the bid log. Other users can see all previous bids made on the auction, as well as any chat message that has been sent since they joined the auction.

# Items
* Items should either be created by clicking on the "Items" tab on the navbar, then on "Create new item" on the Item list page, or created alongside a new auction.
* If creating a new item through the "Create new item" page, clicking the "Create new item" button will open up a form in a Modal, where I can specify the Name, Description, and Last Known Price of the item.
* I can also specify whether I want to enter an image URL, or update an image file from my computer for the site to use.
* If creating a new item while in the process of creating a new auction, I can click on the "Create/add new item" button on the auction form, and enter the same information as above.
    * (From the auction page, I should also be able to select pre-existing items from my inventory, and select them from a list of item names to add onto the auction)
* From the "Items" page, I should be able to click on "Edit Item" and "Remove Item" buttons to open Modals which would allow me to either edit item attributes, or remove them from my inventory entirely.

# Miscellaneous User Functionality
* The navbar should also have a link to "Auctions", which should show both 1) current auctions of which I am the host/creator, and 2) auctions in which I am currently bidding/bid in the past.
