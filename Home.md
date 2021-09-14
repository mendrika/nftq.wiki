# Welcome to the nftq wiki!
There are two ways of using nftq:
1. using **handle** selector
2. using **comment** selector

# examples:
`nftq ip filter INPUT comment "total_download" packets`
=> that will select the first rule of the chain INPUT of the table filter containing the comment "total_download" and print out the number of packets that matched that rule up to the moment the command was launched.

To get the value of bytes:

`nftq ip filter INPUT comment "total_download" packets`

One can also use handle as selector:

`nftq ip filter INPUT handle 4 packets`

# Whar for?
Once you get the numbers, you can use it for graphs, accounting, monitoring ...

