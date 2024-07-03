# TODOs:
I figure we can strike out ones we've come to an agreement on and/or completed and add new ones to the top of the page. Or separate things out accordingly.

### Create consistent language to make crypto-vote specific to our needs. 
Proposing some below:

- Transaction -> Vote
    - Item -> Candidates / Rankings (unsure on this one) (separate object that will have its contents determined later)
    - Payer -> PreviousVoter
    - Payee -> CurrentVoter
- Wallet -> Ballot
- Block -> Block
- Chain -> Chain

### Separate classes into different files and folders (decide on project structure)
Have an example 'flow' for the chain to represent how we'd actually want to represent our vote system instead of passing 'money' back and forth

### Design API spec for blockchain commands
- GET getChain(page, limit, asc/desc)
- GET originBlock()
- GET lastBlock()
- GET countBlocks()
- POST addBlock(vote, previous, current)
- POST createBallot(voterCreds)

### Figure out how we want to store blockchain state
Decide on hosting and set up service (and add to readme how to set that up wherever)
Non relational makes sense due to votes cast for candidates potentially changing structure/requirements. Doesn't even have to be used for gov't elections necessarily!