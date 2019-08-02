# Project - TrackDaNutzz

## Type - Basic Web Application For Tracking Poker Hands

## Description

This is a simple Web Application for tracking poker hands
(for now only PokerStars HoldEm Cash Games)
something like PokerTracker and HoldEm Manager.
Guest Users can register(Register View) and login (Login View)
to their accounts.
Regular Users can view(Home View) their overall earnings and
overall big blinds won splited by average (yearly, monthly, weekly, daily).
Regular Users can import hand history files(Import View).
Regular Users can export excel files(Export View) by selecting
fields for export (player name, hands played, VPIP, PFR, 3B etc.)
and range (from-to date, by stake, by hand, by client, by player, by table).
Regular Users can search and view statistics of the other players and
statistics against himself(Players View).
Regular Users can view their winnings and statistics by stake(Stakes View).
Regular Users can view their hand details(Hand Details View).
Regular Users can add, edit and delete notes about their hands(Hand Notes View).
Regular Users can add, edit and delete notes about other players(Player Notes View).
Regular Users can view statistics by all combinations
of hole cards(Hand Breakdown View).
Administrators can promote regular users to be administrators,
delete regular users(Users View).
Administrators can drop the database of a regular user(DatabaseView).
For little more information you can check the wiki page:
https://github.com/bobo4aces/TrackDaNutzz/wiki

## Entities

### BettingAction
  - Id (long)
  - Round (string) (Preflop, Flop, Turn, River)
  - Type (bool) (Passive (0) and Active (1))
  - Name (string) (Fold, Check, Bet, Raise)
  - Value (decimal?)
### Board
  - Id (long)
  - Flop (string) (2s 3d 4h)
  - Turn (string) (3c)
  - River (string) (Ad)
  - Hands (ICollection<Hand>)
### Client
  - Id (int)
  - Name (string) (PokerStars, Bet365, PartyPoker)
  - Tables (ICollection<Table>)
### Hand
  - Id (long)
  - Number (long)
  - Time (DateTime)
  - Button (int) (from 1 to 10)
  - Pot (decimal)
  - Rake (decimal)
  - Notes (string)
  - TableId (int)
  - Table (Table)
  - BoardId (long?)
  - Board (Board)
  - HandPlayers (ICollection<HandPlayer>)
### HandPlayer
  - HandId (long)
  - Hand (Hand)
  - PlayerId (int)
  - Player (Player)
  - StartingStack (decimal)
  - FinalStack (decimal)
  - SeatNumber (int)
  - HoleCards (string)
  - IsInPosition (bool)
  - IsMuckCards (bool)
  - IsAllIn (bool)
  - PositionId (int)
  - Position (Position)
  - StatisticId (long)
  - Statistic (Statistic)
  - BettingActions (ICollection<BettingAction>)
### Player
  - Id (int)
  - Name (string)
  - Notes (string)
  - IsActive (bool)
  - Player (Player)
  - HandPlayers (ICollection<HandPlayer>)
### Position
  - Id (int)
  - Name (string) (UTG +3, UTG +2, UTG +1, MP +3, MP +2, MP +1, CO, BU, SB, BB)
  - Type (string) (Early, Middle, Late)
  - HandPlayers (ICollection<HandPlayer>)
### Stake
  - Id (int)
  - SmallBlind (decimal)
  - BigBlind (decimal)
  - Currency (string)
  - Tables (ICollection<Table>)
### Statistic
  - Id (long)
  - VoluntaryPutMoneyInPot (bool)
  - PreFlopRaise (bool)
  - ThreeBet (bool)
  - FourBet (bool)
  - AggressionFactor (bool)
  - ContinuationBet (bool)
  - BigBlindsWon (double)
  - MoneyWon (decimal)
  - HandPlayers (ICollection<HandPlayer>)
### Table
  - Id (int)
  - Name (string)
  - ClientId (int)
  - Client (Client)
  - Size (int) (2, 4, 6, 8, 9, 10)
  - Currency (string)
  - VariantId (int)
  - Variant (Variant)
  - StakeId (int)
  - Stake (Stake)
  - Hands (ICollection<Hand>)
### User
  - Id (int)
  - Username (string)
  - FirstName (string)
  - LastName (string)
  - Birthday (DateTime)
  - PhoneNumber (string)
  - Email (string)
  - Password (string)
  - IsAdministrator (bool)
  - ConnectionString (string)
  - Players (ICollection<Player>)
### Variant
  - Id (int)
  - Name (string) (HoldEm, Omaha, 7 Stud, 5 Draw, HORSE)
  - Type (string) (Draw, Stud, Community Card, Mixed)
  - Limit (string) (No Limit, Pot Limit, Fixed Limit)
  - HasAnte (bool)
  - Tables (ICollection<Table>)