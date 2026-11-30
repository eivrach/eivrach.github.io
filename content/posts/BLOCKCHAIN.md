+++
title = 'BLOCKCHAIN'
date = '2026-11-27T14:00:00+05:00'
draft = false
+++

![Alt text for the image](/images/block1.png)

# BLOCKCHAIN

Blockchain is a decentralized distributive database , immutable (unchangeable) digital ledger enabling the recording of transactions and tracking of assets within a business network and providing a single source of truth.

## HISTORY

A blockchain was created by a person **Satoshi Nakamoto** in 2008 to serve as the public distributed ledger for bitcoin cryptocurrency transactions.

Blockchain was created to solve three major connected problems:

#### 1- Proving When Digital Records Were Created:

Digital files can be changed r edited easily. Therefore, Researchers needed such a medium in which a
file will be created at a certain time and changes in that file cannot be made.

#### 2- Preventing Digital Money From Being Used Twice:

Digital money is just information that is stored digitally which can be copied. Blockchain makes sure that the same digital money cannot be used for two different payments.

#### 3- Removing The Need For A Middle Man:

Traditionally, Banks and other trusted organizations manage transactions and records. Blockchain was designed so that many computers could work together to verify transactions instead of depending on one single authority.

## WORKING

Like Spreadsheets and Databases, A Blockchain is similar because it's also a database where information is entered and stored.
The main difference between Spreadsheets and Blockchain is how the data is structured and accessed

##### SCRIPTS

Blockchain consists of programs called scripts that conducts the task that you would usually do in a
database i-e entering and accessing information and saving and storing it somewhere.

##### BLOCK

The Bitcoin (Decentralized digital currency that is used for encrypted, peer to peer transactions
without needing a central Bank) blockchain collects transactions information and enters it into a 4MB file called Block (Different blockchains have different sized blocks)

##### HASH

One the Block is full, the block's data is run through **CRYPTOGRAPHIC HASH FUNCTION** and this Hash function creates a hexadecimal number called the **BLOCK HEADER HASH** (This is used to identify a particular block on an entire blockchain).

##### TRANSACTION PROCESS

![Alt text for the image](/images/block2.png)

##### 1- INITIATION OF A TRANSACTION (STARTING A TRANSACTION)

This is the first and the sole step where a person decides to send cryptocurrency to another person.

###### a- CREATION :

 The sender enters the amount and the receiver's address.

###### b- SIGNING : 

The sender uses their private key to digitally sign the transaction. This proves that the transaction is authorized by the sender.

###### c- BROADCASTING : 

The signed transaction is then sent to the blockchain network so the other computers or nodes can receive it.


##### 2- TRANSACTION PROPAGATION (SHARING A TRANSACTION)

In this step, the transaction is shared with the computers (nodes) in the blockchain network.

###### a- NODE COMMUNICATION : 

Computers in the network receives the transaction and check it.

###### b- TRANSACTION POOL (MEMPOOL) : 

Valid transactions are temporarily stored in a waiting area called **MEMPOOL**.

###### c- VALIDATION BY NODES : 

Nodes check whether the transaction follow the rules such as whether the seder has enough funds.


##### 3- MINING AND CONFIRMATION (APPROVING THE TRANSACTIONS)

###### a- MINING PROCESS : 

Miner(Participants who create blocks in Proof of Work) collects transactions from the **MEMPOOL** and attempt to include them in a new block by cryptographic puzzles.

###### b- CONSENSUS MECHANISM : 

Computers in the network agree that the new block follows the blockchain rules. This agreement is called **CONSENSUS**.

###### c- ADDING TO BLOCKCHAIN : 

Once the block is accepted, it is then added to the blockchain and the transaction get it's first confirmation.


##### 4- TRANSACTION PROCESS (COMPLETING THE TRANSACTIONS)

###### a- RECORDING ON BLOCKCHAIN : 

The transaction is then permanently recorded in the blockchain.

###### b- IMMUTABILITY :

 Once recorded and confirmed, the transaction cannot be normally changed or deleted.

###### c- TRANSACTION FEE :

 Miners receive transaction fees as a reward of processing transactions in the Proof of Work systems (A consensus mechanism used in blockchain to verify transactions and add new blocks to the blockchain).

## ADVANTAGES OF BLOCKCHAIN

#### 1- IMMUTABILITY

Once a data is recorded in a blockchain, it cannot be easily changed, deleted or replaced.

In case of Traditional Database, data can be created, updated and deleted using **CRUD OPERATIONS**.
CRUD stands for :
C - Create
R - Read
U - Update
D - Delete

But Blockchain data cannot be easily changed.

#### 2- TRANSPARENCY

Information recorded on a blockchain can be viewed and verified by an authorized network participants.
Members can check whether the information is correct.
It builds trust because records can be independently verified.

In case of Traditional Database, information is usually controlled by a central authority and users cannot freely access or verify all of the stored information.

But Blockchain, information can be checked and verified.

#### 3- CENSORSHIP RESISTANCE

Not a single person or authority can easily control or stop the entire blockchain network.
Blockchain is decentralized. Multiple computers (nodes) participates in maintaining the network.
This makes it difficult for one authority to block the transactions or control the whole network.

In case of Traditional Database, A single authority controls the database and can restrict access or suspend accounts.

But Blockchain, no single authority has a complete control.

#### 4- TRACEABILITY

Blockchain keeps a permanent record of transactions, making it easier to track information anad its history.
You can track previous transactions and can see how information is moved or changed.

In case of Traditional Database, It doesn't always maintains a permanent history of changes. Old records may be updated or deleted.

But in Blockchain, a person can track the history of information.

## DISADVANTAGES OF BLOCKCHAIN

#### 1- SCALABILITY

Blockchain can sometimes handle only limited number of transactions at a time. As each block has a limited storage capacity and because of this only limited numbers of transactions can be stored in a block.

#### 2- IMMATURITY

Blockchain is a developing technology and it has not fully adopted yet. People are still learning about blockchain and it needs to gain more trust.

#### 3- ENERGY CONSUMING

Some Blockchain systems require a large amount of electricity to verify transactions. As computers perform complex calculations to verify transactions and these transactions consume electricity. As a result, this increases energy consumption and can affect the environment.

#### 4- TIME CONSUMING 

Adding a new block to blockchain requires time. Miners perform many calculations to find the correct nonance value (a number that miners try repeatedly to find a valid hash). This process takes time and computing power. As a result may take longer time to confirm

## Conclusion

Blockchain is an innovative technology that makes digital transactions more secure, transparent, and reliable. Although it has some disadvantages, such as high energy consumption, scalability issues, and slow processing, it has great potential to transform different industries in the future. As technology continues to improve, blockchain may become an important part of our digital world.

