# Overview
Mobile Decentralized Exchange App based on 0x Protocol written on native platform language (Kotlin/Swift).

## Context
Wallet to wallet token trading is the most secure way to trade ERC20 tokens directly from your Ethereum wallet.

Trading cryptocurrencies doesn't have to mean losing custody. 
Use DEX to maintain control of your ERC20 tokens while trading directly from your wallet via our app without any additional software. Trade when you want, where you want, without a middleman. 

There is no need to open your notebook or PC to send, receive, or exchange tokens. You only need a phone with DEX installed on it, that's it :)

## Goals
* <b>Improve adoption</b> - Our biggest goal is to improve global cryptocurrencies and promote blockchain technology adoption in the mobile industry.

* <b>Lower entry barrier</b> - Currently there is a high entry threshold for regular users to enter the crypto world, and exchange for some of them is very Hard. We lower this barrier and give them a simple and fast introduction to the crypto world.

## Milestones
First, we would like to introduce version 1.0 of the mobile app and next, we will implement the web application.

#### 0.1 version - estimated to 25.09.19 - Done
* Decentralized
* Secure
* UI & UX
* Open - Source
* Ethereum & ERC20 tokens wallet
* ERC20 Tokens Decentralized Exchange (0x Protocol implementation)
* Wrap/Unwrap ETH
* Restore/Backup/Create wallet via 12 words mnemonic phrase
* Exchange Rates

#### 0.2 version - estimated to 27.09.19 - Done
* UI & UX improvements and optimizations
* Coin Manager
* Add new exchangeable coins pairs

#### 0.3 version - estimated to 2.10.19 - Done
* Dark/Light mode

#### 0.4 version - estimated to 11.10.19 - Done
* UI & UX polishing

#### 0.5 version - estimated to 15.10.19 - Done
* Improve usability of core features
* Refactoring and codebase optimization

#### 0.6 version - estimated to 21.10.19 - Done
* Market prices historical charts

#### 0.7 version - estimated to 25.10.19 - Done
* Animations and microinteractions

#### 0.8 version - estimated to 29.10.19 - Done
* Major features tests

#### 0.9 version - estimated to 15.11.19 - In Progress
* 'Buy crypto'

#### 1.0 version - official production - estimated to 17.11.19
* Fully functional ERC20 Tokens exchange

#### 1.1 version - estimated to 15.11.19
* Hide/show balance info
* Address book

#### 1.2 version - estimated to 29.11.19
* Exchange transactions history

#### 1.3 version - estimated to 13.12.19
* Restore/Backup wallet via Private key

#### 2.+ version - estimated 1 quarter of 2020
* Simple and advanced exchange modes
* Atomic Swaps
* ERC721 Tokens support
* Wrap/Unwrap Bitcoin
* BTC/ETH Exchange
* EOS/ETH Exchange

## Current Solution
Our current solution is based on 0x Protocol off-chain orderbooks and on-chain transactions settlement.

Create own 0x relayer that will be added to the upcoming 0x Mesh Network.

We are developing open-source native 0x kits to interact with relayers and directly send transactions to 0x exchange smart contracts written in Kotlin and Swift:
* [Android 0x Kit](https://github.com/blocksdecoded/zrx-kit-android.git)
* iOS 0x Kit - Upcoming

As a base for wallet and transaction records we use well-polished kits developed by Horizontal Systems team:
* [Android Ethereum Kit](https://github.com/horizontalsystems/ethereum-kit-android)
* [Android HDWallet Kit](https://github.com/horizontalsystems/hd-wallet-kit-android)
* [iOS Ethereum Kit](https://github.com/horizontalsystems/ethereum-kit-ios)
* [iOS HDWallet Kit](https://github.com/horizontalsystems/hd-wallet-kit-ios)

0x Kit:
![0x Kit](https://github.com/blocksdecoded/zrx-kit-android/blob/master/images/mindmap.jpg)

DEX App Core:
![DEX](https://github.com/blocksdecoded/dex-app-android/blob/master/images/mindmap.jpg)

Simple Base Components Interaction:
![Interaction](https://github.com/blocksdecoded/dex-app-android/blob/master/images/exchange_components_interaction.jpg)