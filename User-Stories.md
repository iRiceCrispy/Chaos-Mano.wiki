## Users
* As a new user, I'd like to be able to sign up for an account so that I can start organizing drops for my party.
* As a registered user, I want to be able to log in with my credentials so that I can use the website.
* As a logged in user, I want to be able to edit my account information, i.e. username.
* As a logged in user, I want to be able to log out when I'm done using the website.

## Parties
As a logged in user,

* C: I want to be able to create a party so that I can invite other users (party members) into the party.
  * I should be able to create a party with a name that is at least 3 characters long.
* R: I want to be able to view the list of parties that I am in, as well as all party members within the party.
* U: I want to be able to edit the name of the party that I have created as well as add/remove other users to/from the party.
* D: I want to be able to delete a party when the party has been disbanded.

## Drops
As a party leader (a user who created the party),

* C: I want to be able to list a boss drop so that I can document it and easily manage splits between the party members.
  * I would like to input information into a form such as:
    * Boss name, Item name, list of other users who were a part of the drop, and the option to include a screenshot of the drop as an image.
* R: I want to be able to view all the drops that I have been listed so that I can see their status to see whether they have been sold, paid off, or still being sold (pending).
* U: I want to be able to edit information of drops in case of typos or misinformation as long as the drop is still pending.
* D: I want to be able to delete a drop listing and all of its children (Sales, and other features that may be added), if for whatever reason I've made a huge mistake.

As a party member (user in a party, but not the party leader),

* R: I want to be able to view all the drops that I am a part of so that I can see their status.


***
## Future Implantations:

### Sales
As a a party leader,

* C: I want to be able to mark a drop listing as sold and input the sale price of the drop so that calculations can be made for me.
  * I would like to input information into a form such as:
    * How much the item was sold for, the amount of tax that was deducted as a %, and the option to include a screenshot of the sale confirmation as an image.
* R: I want to be able to view sales of each individual drop that have been sold so that I can see how much each drop has been sold for and also how much I have to pay my party members.
* U: I want to be able to edit the price of the sale in case of typos or misinformation as long as the sale is still pending (no party members have been paid yet).
* D: I want to be able to delete a sale only if it is still pending, incase I clicked on the wrong drop and this current drop hasn't been sold yet.

As a party member,
* R: I want to be able to see all sales of drops that I am apart of so that I can see how much money I have made.


### Payments
As a party leader,

* C: For drops that have been successfully marked as sold, I want to be able to mark each party member as paid once I have paid them in-game.
* R: I want to be able to see which party member has been marked as paid and who is still waiting on their payments so that I won't pay the same person twice or forgot to pay someone.
* D: I want to be able to remove the payment mark from a party member in case I mess up.

As a party member,
* R: I want to be able to see which sales I have been marked as paid and which haven't so that I can see how much money I am owed and.