Welcome to the MadeIt wiki!

## Objective
MadeIt is an app that automatically texts parents or friends when you have made it to your destination safely.

## Audience
15-25 year olds  
Teenagers who often forget to tell their parents when they have reached a friend’s house, school, movie theater, etc  
Young adults who forget to tell their friends when they are home safe after a night out

## Experience
Example Use:  
When you leave home to go to your friend's house, your parents may ask you to text them when you get there. However, you often forget and this makes your parents very mad. Using MadeIt, you can schedule an alert for your parents before you even leave your home. Once you reach your friend's house, MadeIt automatically texts your parents to tell them that you made it to your friend's house safely!  
Similar look: Phone Alarm

## Technical
### External Services
MapKit  
Region monitoring  
Text-messaging API

### Screens
Login/Authorize app  
Destination and recipient  
Table view of scheduled alerts and their status

### Views/View Controllers/Classes
- Authorize App View
- Destination & Recipient View
- Contact List View
- Alerts Table View
- User Class
- Destination Class
- Location tracking Class
- Message Class
- Recipient Class

### Data Models
- Alert
- Destination
- Recipient

## MVP Milestones
- Week 1 (13 July - 17 July)  
-- Set up data models --> Done (how do I use checkboxes on this??)
-- Set up storyboard views --> Done  
- Week 2 (20 July - 24 July)  
-- Set up data models in xcode --> Done  
-- Access contact list --> Done  
-- Continue adding background region mapping --> Read api on doing this  
-- Add background location pinpointing --> Read api on doing this
- Week 3 (27 July - 31 July)  
-- Write functions to send trigger when arriving at destination  
-- Authorize app to send texts  
- Week 4 (3 August - 7 August)  
-- Add functionality for sending texts  
-- Add cancel alert option  
- Week 5 (10 August - 14 August)  
-- Add status of alert/messaging system (table view)  
-- Test on users