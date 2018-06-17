## June 16, 2017

So a brief summary of the initial database discussion (or at least what I was able to take notes on) is below. At first there was debate over the use of nonrelational and relational or just a relational db structure. Then we moved on to just using a relational db structure. We decided that we would at least need a user table and a trades table. Some columns discussed in the trade table include company name, price at purchase or sell, stock symbol, buy or sell, and userID. The trades table would be used to track user history. The user table would keep track of each users  balance.

Other relavent information discussed includes:
Stock trading happens during the day between the opening and closing times.
Using a leaderboard to rank users progress
Having a way to invite other users into a "competition" spanning a certain time to compete against those users. 
Do we need a message board/ messaging capability?
Ham mentioned the market watch simulator

Also worth mentioning is after the database discussion broke, Chris mentioned that his research suggested the use of a non-relational database for this type of application. Probably a good idea for all of us on the db team to read through his research before we reconvene on Monday.